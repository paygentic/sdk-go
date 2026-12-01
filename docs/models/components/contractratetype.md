# ContractRateType

`amount` is a rate in currency. `proportion` is a share of another amount.

## Example Usage

```go
import (
	"github.com/paygentic/sdk-go/models/components"
)

value := components.ContractRateTypeAmount

// Open enum: custom values can be created with a direct type cast
custom := components.ContractRateType("custom_value")
```


## Values

| Name                         | Value                        |
| ---------------------------- | ---------------------------- |
| `ContractRateTypeAmount`     | amount                       |
| `ContractRateTypeProportion` | proportion                   |