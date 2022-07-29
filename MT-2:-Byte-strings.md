The `.bytes` field of a `DataItem` is a `u8` slice, similar to an array of bytes.

The following code defines a new bytes `DataItem`:
```zig
var gpa = std.heap.GeneralPurposeAllocator(.{}){};

const di = DataItem.bytes(gpa, &.{0x1, 0x2, 0x3, 0x4, 0x5});
// The DataItem doesn't store the used allocator so one must
// provide it to deinit().
defer di.deinit(gpa);
```