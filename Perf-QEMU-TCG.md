```
perf record -e instructions --output=record.data qemu-system-aarch64 ...
perf report --input=record.data --stdio
perf list 
```