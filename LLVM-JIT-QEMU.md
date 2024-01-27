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
# NOTE: we can export these flags with `llvm-config --cflags --ldflags --system-libs --libs Core ExecutionEngine Interpreter MC MCJIT        Support nativecodegen X86AsmParser'
LLVM_CFLAGS_COMPILE = $(shell llvm-config --cflags)                                                                     
LLVM_CFLAGS_LINK = $(shell llvm-config --cflags --ldflags --system-libs --libs Core ExecutionEngine Interpreter MC MCJIT Support             nativecodegen X86AsmParser) -lffi
```