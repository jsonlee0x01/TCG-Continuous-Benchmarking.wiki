build llvm
```
-DLLVM_ENABLE_FFI=true
```
time:

```
ps -eo cmd,etime | grep qemu-system-aarch64
```
llvm 9.0

```
 // NOTE: In LLVM 9.0.0 exported llvm-c APIs, `LLVMBuildLoad' and `LLVMBuildCall' is deprecated                          
 // in favor of `LLVMBuildLoad2' and `LLVMBuildCall2', in preparation for opaque pointer types!                          
 #if (defined(__clang__) && __clang_major__ == 9)                                                                        
 #define LLVM_BUILD_LOAD2(Builder, Ty, PointerVal, Name) LLVMBuildLoad2(Builder, Ty, PointerVal, Name)                   
 #define LLVM_BUILD_CALL2(Builder, Ty, Fn, Args, NumArgs, Name) LLVMBuildCall2(Builder, Ty, Fn, Args, NumArgs, Name)                  
 #else                                                                                                                   
 #define LLVM_BUILD_LOAD2(Builder, Ty, PointerVal, Name) LLVMBuildLoad(Builder, PointerVal, Name)                        
 #define LLVM_BUILD_CALL2(Builder, Ty, Fn, Args, NumArgs, Name) LLVMBuildCall(Builder, Fn, Args, NumArgs, Name)          
 #endif /* __clang__ && __clang_major__ == 9 */ 
```
rules.mak:
```
# NOTE: we can export these flags with `llvm-config --cflags --ldflags --system-libs --libs Core ExecutionEngine Interpreter MC MCJIT Support nativecodegen X86AsmParser'
LLVM_CFLAGS_COMPILE = $(shell llvm-config --cflags)                                                                     
LLVM_CFLAGS_LINK = $(shell llvm-config --cflags --ldflags --system-libs --libs Core ExecutionEngine Interpreter MC MCJIT Support nativecodegen X86AsmParser) -lffi
```
隔离开关示例：
```
diff --git a/qemu-6.2.0/configure b/qemu-6.2.0/configure
index 0f73836b0b..3be2cb72ed 100755
--- a/qemu-6.2.0/configure
+++ b/qemu-6.2.0/configure
@@ -323,6 +323,7 @@ profiler="no"
 new_flush="no"
 flush_debug="no"
 reduce_tcg_cache_size="no"
+tlb_opt="no"
 softmmu="yes"
 linux_user="no"
 bsd_user="no"
@@ -938,6 +939,8 @@ for opt do
   ;;
   --reduce-tcg-cache-size) reduce_tcg_cache_size="yes"
   ;;
+  --enable-tlb-optimizations) tlb_opt="yes"; meson_option_parse --enable-tlb-opt
+  ;;
   --disable-system) softmmu="no"
   ;;
   --enable-system) softmmu="yes"
diff --git a/qemu-6.2.0/include/hw/core/cpu.h b/qemu-6.2.0/include/hw/core/cpu.h
index 500d132826..c71c9a337a 100644
--- a/qemu-6.2.0/include/hw/core/cpu.h
+++ b/qemu-6.2.0/include/hw/core/cpu.h
@@ -46,7 +46,6 @@ typedef uint64_t vaddr;
 #define VADDR_PRIx PRIx64
 #define VADDR_PRIX PRIX64
 #define VADDR_MAX UINT64_MAX
-#define TLB_FLUSH_OPT
 /**
  * SECTION:cpu
  * @section_id: QEMU-cpu
diff --git a/qemu-6.2.0/meson.build b/qemu-6.2.0/meson.build
index d0bbceffe1..9f5cf4a182 100644
--- a/qemu-6.2.0/meson.build
+++ b/qemu-6.2.0/meson.build
@@ -199,7 +199,14 @@ if targetos == 'linux'
                         '-isystem', 'linux-headers',
                         language: ['c', 'cpp'])
 endif
-
+tlb_opt = not_found
+has_tlb_opt = get_option('tlb_opt')
+if has_tlb_opt
+  add_global_arguments(['-DTLB_FLUSH_OPT'],
+                       native: false, language: ['c', 'objc'])
+  add_global_arguments(['-DTLB_FLUSH_OPT'],
+                     native: false, language: 'cpp')
+endif
 add_project_arguments('-iquote', '.',
                       '-iquote', meson.current_source_dir(),
                       '-iquote', meson.current_source_dir() / 'include',
diff --git a/qemu-6.2.0/meson_options.txt b/qemu-6.2.0/meson_options.txt
index e392323732..483d4f6630 100644
--- a/qemu-6.2.0/meson_options.txt
+++ b/qemu-6.2.0/meson_options.txt
@@ -201,6 +201,7 @@ option('slirp', type: 'combo', value: 'auto',
 option('fdt', type: 'combo', value: 'auto',
        choices: ['disabled', 'enabled', 'auto', 'system', 'internal'],
        description: 'Whether and how to find the libfdt library')
-
+option('tlb_opt', type : 'boolean', value : 'false',
+       description: 'enable TLB optimization')
 option('selinux', type: 'feature', value: 'auto',
        description: 'SELinux support in qemu-nbd')
diff --git a/qemu-6.2.0/scripts/meson-buildoptions.sh b/qemu-6.2.0/scripts/meson-buildoptions.sh
index 7a17ff4218..8dffdf5070 100644
--- a/qemu-6.2.0/scripts/meson-buildoptions.sh
+++ b/qemu-6.2.0/scripts/meson-buildoptions.sh
@@ -14,6 +14,7 @@ meson_options_help() {
   printf "%s\n" '  --enable-slirp[=CHOICE]  Whether and how to find the slirp library'
   printf "%s\n" '                           (choices: auto/disabled/enabled/internal/system)'
   printf "%s\n" '  --enable-tcg-interpreter TCG with bytecode interpreter (slow)'
+  printf "%s\n" '  --enable-tlb-opt         enable TLB optimization'
   printf "%s\n" '  --enable-trace-backends=CHOICE'
   printf "%s\n" '                           Set available tracing backends [log] (choices:'
   printf "%s\n" '                           dtrace/ftrace/log/nop/simple/syslog/ust)'
@@ -235,6 +236,8 @@ _meson_option_parse() {
     --disable-tcg) printf "%s" -Dtcg=disabled ;;
     --enable-tcg-interpreter) printf "%s" -Dtcg_interpreter=true ;;
     --disable-tcg-interpreter) printf "%s" -Dtcg_interpreter=false ;;
+    --enable-tlb-opt) printf "%s" -Dtlb_opt=true ;;
+    --disable-tlb-opt) printf "%s" -Dtlb_opt=false ;;
     --enable-trace-backends=*) quote_sh "-Dtrace_backends=$2" ;;
     --enable-u2f) printf "%s" -Du2f=enabled ;;
     --disable-u2f) printf "%s" -Du2f=disabled ;;
```