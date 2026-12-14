## System Architecture

```text
+----------------+                         +----------------+
|                |                         |                |
|                |------ icache_req ------>|                |
|                |------ icache_addr ----->|                |
|                |------ icache_flush ---->|    L1 I-Cache  |
|                |<----- icache_rdata -----|                |
|                |<----- icache_ready -----|                |
|                |                         |                |
|                |                         +----------------+
|                |
|     RISC-V     |
|    CPU Core    |
|                |                         +----------------+
|                |                         |                |
|                |------ dcache_req ------>|                |
|                |------ dcache_we ------->|                |
|                |------ dcache_wmask ---->|                |
|                |------ dcache_addr ----->|    L1 D-Cache  |
|                |------ dcache_wdata ---->|                |
|                |<----- dcache_rdata -----|                |
|                |<----- dcache_ready -----|                |
|                |                         |                |
+----------------+                         +----------------+
```
For L1 I-Cache, icache_flush is used for potential wrong branch prediction.
