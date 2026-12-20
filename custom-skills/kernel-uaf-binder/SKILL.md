---
name: kernel-uaf-binder
description: Reference for the Android Binder use-after-free exploit chain — CVE-2023-20938 trigger, reference-count mechanics, heap reuse, and time-travel debugging with Epoch. Part 1 of eShard's "Kernel UaF to Root" series.
---

# Kernel UaF to Root #1 — Freeing an Object Still in Use (eShard)

Source: https://www.eshard.com/blog/kernel-uaf-1-trigger (published 26 Nov 2026). Part 1 of a series; **Part 2 is already live** (leak a live kernel heap address past KASLR). Target: Pixel 6, Android 12, kernel 5.10, arm64. Nothing here is a zero-day — CVE-2023-20938 is patched and publicly disclosed. Hosted time-travel trace free at https://ttd.eshard.com ("Binder UAF (CVE-2023-20938) - minimal UAF demo").

## The bug — CVE-2023-20938, Android Binder driver

In `binder_transaction()`, a transaction whose `offsets_size` is not a multiple of 8 jumps to `err_bad_offset` **before** the object-translation loop runs. The rollback `binder_transaction_buffer_release()` then walks the buffer and calls `binder_dec_node()` on `BINDER_TYPE_BINDER` objects — **a decrement with no matching increment**. The rollback decides how far to walk with `failed_at ? failed_at : off_start_offset + offsets_size`; since the alignment check failed before the loop, `failed_at` is still 0 (falsy), so it cleans up the **whole** buffer. It also resolves objects in the **target** process's node table, not the sender's — which is why the malformed transaction must be addressed to the process that owns the node.

## The trigger

Send a one-way transaction to the Server's node with `offsets_size = 15` (8 bytes real offset `0` + 7 poison bytes `0xFF`): the rollback loop runs exactly twice — first iteration performs the `binder_dec_node`, second reads the poison as an absurd offset and finds nothing. The poison pins the decrement to exactly one.

## Full sequence (two cooperating processes, both ours)

1. Server shares a node (binder id `0xBEEF0000`, cookie `0x42424242`); Client receives a handle to it.
2. Client `BC_ACQUIRE` (keeps the ref alive) then `BC_FREE_BUFFER` (reclaims mmap space; the acquire is what lets the ref survive the free).
3. Client queues an ordinary one-way transaction **at** the node → `local_strong_refs` 1, transaction sits unread in the Server's todo list, still pointing at the node.
4. Client sends the malformed transaction (misaligned offsets) → the bug zeroes `local_strong_refs` (1 → 0) with no increment behind it.
5. Client `BC_RELEASE` → drops the last reference → node freed **synchronously**, while the queued transaction still points at it.

## Reading the freed object

The Server reads its queue; delivering the pending transaction copies the node's `ptr` (+0x58) and `cookie` (+0x60) into `tr->target.ptr` / `tr->cookie` — straight out of freed memory. First read returns the stamped values; the slot is a **kmalloc-128** chunk back on the free list, so a later heap spray can land attacker-chosen bytes there. Do NOT `BC_FREE_BUFFER` that delivery — freeing it walks back into the freed node and panics the kernel (a later post turns that buffer-release into the write primitive, safely).

## Why the free must be synchronous

A `binder_node` carries `has_strong_ref`; once set (by the owner reading its queue and processing the `BINDER_WORK_NODE` job), the last-reference drop **defers** the free instead of freeing immediately. The Server therefore never reads its queue while nodes are alive (writes issued with `read_size = 0` never drain the todo list) — this keeps the pending transaction queued AND keeps `has_strong_ref` at 0. In a deferred-free world the Server would have consumed the pending transaction while the node was still alive: no dangling pointer, no UAF.

## Reference counts (the real model)

`binder_node` has `local_strong_refs` (raised when a transaction targets the node) and `internal_strong_refs` (raised when a remote `binder_ref` acquires it — it counts refs with strong > 0, not the strong tally). The `binder_ref` has its own `ref.strong`. The node frees only when both node counts are 0, the `refs` hlist is empty, and no weak/temporary references remain. The bug row: error txn → `binder_transaction_buffer_release` → `binder_dec_node(1,0)` → `local_strong_refs` 1 → 0. The free row: `BC_RELEASE` → `binder_dec_ref_olocked` → `binder_dec_node(1,1)` → cleanup → `binder_free_node` → `kfree`.

## Heap reuse and hardening

SLUB defenses on the target (`CONFIG_SLAB_FREELIST_HARDENED`, `CONFIG_SLAB_FREELIST_RANDOM`) do not stop this — the attack never reads, forges, or corrupts a freelist pointer; it reclaims freed slots through ordinary `kmalloc` calls whose LIFO order is exactly what the exploit relies on. Struct offsets (cookie +0x60, ptr +0x58) are build-specific and must be re-derived per kernel.

## Time-travel debugging (Epoch)

Record the whole machine once, replay forwards and backwards, query any point: rewind to the `kfree` (slot `0xffffff80f0188a80`), open the 128-byte object, check its access history (no write after the free, only a later read), time-travel to the load `ldr x9, [x26, #0x58]` that reads `0xBEEF0000` back out of the freed slot. A crash stops destroying evidence — the instant before it is still in the recording.

## Series roadmap

1. **Trigger** the UAF (this post). 2. Reliably leak a live kernel heap address (KASLR bypass). 3. Constrained "unlink" write. 4. Arbitrary read. 5. Walk kernel structures to zero credentials → root shell.

## Rules — hard limits

- **Kernel/Android exploitation research, NOT web bounty.** Only reproduce on devices you own (e.g., your own Pixel with a vulnerable kernel build) or in an explicitly authorized lab. Never target other people's phones or production Android devices.
- This CVE is patched — the value is the technique (refcount bugs, synchronous-free conditions, heap reclaim, time-travel debugging), not the specific target.
- Further reading: Google's Android Offensive Security Binder internals deep-dive at androidoffsec.withgoogle.com/posts/binder-internals.
