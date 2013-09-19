## Benchmarks

*What kind of machine, with which benchmark code? How many trials? Best-of-n or average times?*

### Appending data

#### Appending 100 random 100-character strings

 Backend      | Time (ms)
--------------|-----------
 localStorage | 237
 In-memory    | 106
 Mountable    | 104
 HTML5 FS API | 290