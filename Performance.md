## Benchmarks

All tests run on a 1.8 GHz quad-core processor. Times given are the arithmetic mean of the results of 10 trials. View the source of the full [benchmark suite](https://github.com/lavelle/BrowserFS/tree/benchmark/test/benchmark).

### Appending data

[Benchmark code](https://github.com/lavelle/BrowserFS/blob/benchmark/test/benchmark/bench-fs-append-file.js)

#### Appending 100 random 100-character strings

 Backend      | Time (ms)
--------------|-----------
 localStorage | 237
 In-memory    | 106
 Mountable    | 104
 HTML5 FS API | 290

### Truncating data

[Benchmark code](https://github.com/lavelle/BrowserFS/blob/benchmark/test/benchmark/bench-fs-truncate.js)

#### Truncating a file 100 times

 Backend      | Time (ms)
--------------|-----------
 localStorage | 237
 In-memory    | 106
 Mountable    | 104
 HTML5 FS API | 290