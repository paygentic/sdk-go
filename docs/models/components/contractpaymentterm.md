# ContractPaymentTerm

`in_advance` charges a period when it starts. `in_arrears` charges it when it ends.

## Example Usage

```go
import (
	"github.com/paygentic/sdk-go/models/components"
)

value := components.ContractPaymentTermInAdvance

// Open enum: custom values can be created with a direct type cast
custom := components.ContractPaymentTerm("custom_value")
```


## Values

| Name                           | Value                          |
| ------------------------------ | ------------------------------ |
| `ContractPaymentTermInAdvance` | in_advance                     |
| `ContractPaymentTermInArrears` | in_arrears                     |