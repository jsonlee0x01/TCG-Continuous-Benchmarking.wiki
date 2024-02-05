
+ <https://stackoverflow.com/questions/68985364/how-to-use-qemu-to-do-profiling-on-a-algorithm>
+ Instruction Tracing and Application Profiling with QEMU: <https://journal.mta.ro/articole/40/Instruction%20Tracing%20and%20Application%20Profiling%20with%20QEMU.pdf>

-------------

@file qemu/target/arm/translate-a64.c

```
static void aarch64_tr_translate_insn(DisasContextBase *dcbase, CPUState *cpu)
```
在函数`aarch64_tr_translate_insn(...)`加counter即可统计各个指令分布。