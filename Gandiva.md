### gandiva::Engine

LLVM execution engine wrapper
core member:

* std::unique_ptr<LLVMTypes> types_

  manages the arrow ,llvm data type mappings

* std::unique_ptr<llvm::IRBuilder> ir_builder_
* std::unique_ptr<llvm::LLVMContext> context_
* llvm::Module* module_
* std::unique_ptr<llvm::ExecutionEngine> execution_engine_

### gdv_function_stubs.h 

defintion stub functions which can be accessed from LLVM. The stub functions will be registered in the llvm::ExecutionEngine.






