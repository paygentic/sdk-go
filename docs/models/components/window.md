# Window

The span over which usage is rounded up to whole blocks. Only 'billing_period' is supported: usage is totalled over each billed period of the price and rounded up once. A package price must set pricingUnitId, and cannot set grantDiscountEnabled or invoiceDisplayGroup.

## Example Usage

```go
import (
	"github.com/paygentic/sdk-go/models/components"
)

value := components.WindowBillingPeriod

// Open enum: custom values can be created with a direct type cast
custom := components.Window("custom_value")
```


## Values

| Name                  | Value                 |
| --------------------- | --------------------- |
| `WindowBillingPeriod` | billing_period        |