
+ <https://stackoverflow.com/questions/68985364/how-to-use-qemu-to-do-profiling-on-a-algorithm>
+ Instruction Tracing and Application Profiling with QEMU: <https://journal.mta.ro/articole/40/Instruction%20Tracing%20and%20Application%20Profiling%20with%20QEMU.pdf>

-------------

## AArch64

@file qemu/target/arm/translate-a64.c

```
static void aarch64_tr_translate_insn(DisasContextBase *dcbase, CPUState *cpu)
```
在函数`aarch64_tr_translate_insn(...)`加counter即可统计各个指令分布。
调用链：`cpu_exec -> tb_gen_code -> setjmp_gen_code -> gen_intermediate_code -> translator_loop -> aarch64_tr_translate_insn`
该函数为arm64架构系统模式/用户模式下TCG翻译的入口，该函数的参数可以获取`DisasContextBase *dcbase`，进而获取反汇编上下文`DisasContext`，同时还有`CPUState* cpu`信息，包含`cpu->env_ptr`获取更详细的各项寄存器，cpu线程等信息。
```
static void aarch64_tr_translate_insn(DisasContextBase *dcbase, CPUState *cpu)
{
    DisasContext *s = container_of(dcbase, DisasContext, base);
    CPUARMState *env = cpu->env_ptr;
    uint64_t pc = s->base.pc_next;
    uint32_t insn;
    ...
    insn = arm_ldl_code(env, &s->base, pc, s->sctlr_b);
    ...
}
```
紧接着可以获取32位汇编机器码，pc地址，cpu线程等信息。
根据arm64手册对32位汇编机器码进行解析：
```
switch (extract32(insn, 25, 4)) {
    case 0x0:
        if (!extract32(insn, 31, 1) || !disas_sme(s, insn)) {
            unallocated_encoding(s);
        }
        break;
    case 0x1: case 0x3: /* UNALLOCATED */
        unallocated_encoding(s);
        break;
    case 0x2:
        if (!disas_sve(s, insn)) {
            unallocated_encoding(s);
        }
        break;
    case 0x8: case 0x9: /* Data processing - immediate */
        disas_data_proc_imm(s, insn);
        break;
    case 0xa: case 0xb: /* Branch, exception generation and system insns */
        disas_b_exc_sys(s, insn);
        break;
    case 0x4:
    case 0x6:
    case 0xc:
    case 0xe:      /* Loads and stores */
        disas_ldst(s, insn);
        break;
    case 0x5:
    case 0xd:      /* Data processing - register */
        disas_data_proc_reg(s, insn);
        break;
    case 0x7:
    case 0xf:      /* Data processing - SIMD and floating point */
        disas_data_proc_simd_fp(s, insn);
        break;
    default:
        assert(FALSE); /* all 15 cases should be handled above */
        break;
    }
```
`extract32(insn, 25, 4)`会解析指令的opcode（25-28这4位），分类如下：
+ Data Processing - immediate
+ Data Processing - register
+ Data Processing - SIMD and floating point
+ Branch, exception generation and system insns
+ Loads and stores
+ UNALLOCATED

其中，loads and stores类型的指令会进入`static void disas_ldst(DisasContext *s, uint32_t insn)`函数，进一步进入`static void disas_ldst_pair(DisasContext *s, uint32_t insn)`，参考该函数可以拿到自己想要的指令信息。

ARM64指令手册简易版：<https://tenloy.github.io/2021/04/17/Arm64-Handbook.html> & <https://armv8-doc.readthedocs.io/en/latest/06.html>
ARM64指令cheatsheet: <https://courses.cs.washington.edu/courses/cse469/18wi/Materials/arm64.pdf>

## X86

类似入口：

@file qemu/target/i386/tcg/translate.c

入口：

```
static void i386_tr_translate_insn(DisasContextBase *dcbase, CPUState *cpu)
  ==> static bool disas_insn(DisasContext *s, CPUState *cpu)
```