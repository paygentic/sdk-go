# LineItemSourceType

`subscription` for a line of a subscription, `contract` for a line generated from a contract, `manual` for a manual line on a contract line or on a customer alone. More values may be added.

## Example Usage

```go
import (
	"github.com/paygentic/sdk-go/models/components"
)

value := components.LineItemSourceTypeSubscription

// Open enum: custom values can be created with a direct type cast
custom := components.LineItemSourceType("custom_value")
```


## Values

| Name                             | Value                            |
| -------------------------------- | -------------------------------- |
| `LineItemSourceTypeSubscription` | subscription                     |
| `LineItemSourceTypeContract`     | contract                         |
| `LineItemSourceTypeManual`       | manual                           |