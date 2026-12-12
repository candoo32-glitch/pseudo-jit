# PJIT C 1.2 FastRAM overlap fixes

This note accompanies the C implementation based on upstream PJIT 1.2 (`ce4bc401`). It records the overlap fixes in this branch and the FastRAM behavior they protect.

## Fixes in this branch

- The bootloader parses region lists into a temporary array and only commits a complete, valid list. Invalid or overlapping entries no longer leave a partially updated configuration behind.
- Region validation rejects address overflow, ranges outside the 32-bit guest space, invalid alignment/size, and any intersection with an earlier configured region. The overlap check is independent of `B`, `I`, and `F` flags.
- The payload keeps a dedicated occupancy map for configured regions. Address occupancy no longer depends on `smc_xlat`: an interpret-only (`I`) range still reserves every megabyte and cannot be silently overlapped by a later region.
- The payload retains its own reserved-address, translation-pool, and tracking-memory checks before accepting a range.
- A zero/`none` region setting explicitly clears the table; rejected input leaves the prior table intact.

## FastRAM interaction

When an Autoconfig FastRAM board occupies the same guest address as a configured Buffee DDR region, the payload maps that guest address to Buffee DDR. The resident tag asks Exec `TypeOfMem` before adding each megabyte and leaves already-known memory in Exec's existing memory list, avoiding a second overlapping `AddMemList` entry. This makes Buffee DDR the backing memory for that configured address while retaining the existing Exec memory header.

The existing tag does **not** remove FastRAM boards at other, non-overlapping addresses. Removing those memory headers after Exec startup is unsafe without migrating their live allocations and checking whether ExecBase resides there. This branch therefore prevents duplicate/overlapping Buffee regions and preserves the existing header at a shared address; it does not claim to disable every separate FastRAM board in the machine. A global “ignore all external FastRAM” switch needs an earlier, allocation-aware takeover design.

## Files changed

- `bootloader/src/settings_set.c`
- `platform/buffee/buffee.c`
