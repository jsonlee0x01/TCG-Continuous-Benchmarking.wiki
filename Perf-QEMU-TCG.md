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
调整指令翻译时的TB-size（默认1024M）
```
-accel tcg,tb-size=2048 \
```