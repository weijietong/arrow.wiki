### inner class: Visitor
implementation of DexVisitor





###  expression compilation process
see Add function
* use ExprDecomposer to decompose the expression to get ValueValidityPairPtr which composed by Dex
* call LLVMGenerator::CodeGenExprValue to generate corresponding llvm::Function, The CodeGenExprValue function call LLVMGenerator::Visitor to visit various Dex object to generate corresponding LValuePtr to construct llvm::Function
* save the CompiledExpr in the vector
 