Integers are represented by the major types 0 (unsigned, $0-2^{64}..1$) and 1 (negative, $-2^{64}..-1$). The `.int` field of the tagged union `DataItem` represents both major types using `i128` as a type.

The following code defines a new int `DataItem` with the value `12345`:
```zig
const di = DataItem{ .int = 12345 };

// or just use a helper function
const di2 = DataItem.int(12345);
```
Note that because no extra memory is allocated, you're not required to call `deinit()` on `di`.