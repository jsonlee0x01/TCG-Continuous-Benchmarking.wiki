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