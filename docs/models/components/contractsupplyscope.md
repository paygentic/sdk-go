# ContractSupplyScope

Whether the supply is in the scope of tax.

## Example Usage

```go
import (
	"github.com/paygentic/sdk-go/models/components"
)

value := components.ContractSupplyScopeInScope

// Open enum: custom values can be created with a direct type cast
custom := components.ContractSupplyScope("custom_value")
```


## Values

| Name                              | Value                             |
| --------------------------------- | --------------------------------- |
| `ContractSupplyScopeInScope`      | IN_SCOPE                          |
| `ContractSupplyScopeOutsideScope` | OUTSIDE_SCOPE                     |