Perf QEMU system mode TCG instructions:

```
perf record -e instructions --output=record.data qemu-system-aarch64 ...
perf report --input=record.data --stdio
perf list 
```

QEMU system boot time:

```
ps -eo cmd,etime | grep qemu
```

调整指令翻译时的TB-size（默认1024M）:
```
-accel tcg,tb-size=2048 \
```

查看qemu进程host内存和cpu占用，`top -p`即可（`RES`和`%CPU`）:
```
 PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND                                                              
 526637 root      20   0 6824020 915808  20636 S 154.5   5.6   5:44.02 qemu-system-aar
```

调整tlb entry size:
```
static void tlb_mmu_init(CPUTLBDesc *desc, CPUTLBDescFast *fast, int64_t now)
```
