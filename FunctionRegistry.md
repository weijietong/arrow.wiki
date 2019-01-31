### static member
>
  static SignatureMap InitPCMap();
  static std::vector<NativeFunction> pc_registry_;
  static SignatureMap pc_registry_map_;

### header files registered function definition
>
#include "gandiva/function_registry.h"
#include "gandiva/function_registry_arithmetic.h"
#include "gandiva/function_registry_datetime.h"
#include "gandiva/function_registry_hash.h"
#include "gandiva/function_registry_math_ops.h"
#include "gandiva/function_registry_string.h"
#include "gandiva/function_registry_timestamp_arithmetic.h"