# LineItemType

The type of line item. New values may be added, so treat an unrecognised one as a line of an unknown kind rather than failing. 'credit_draw' records the credits a credit price drew from the customer's credit pool and bills no money. 'credit_overage' bills the credits of its credit_draw line that no pool grant could cover. 'discount' and 'adjustment' line items have negative subtotal/total amounts: 'discount' is a grant discount, 'adjustment' is a discount agreed on the subscription.

## Example Usage

```go
import (
	"github.com/paygentic/sdk-go/models/components"
)

value := components.LineItemTypeFee

// Open enum: custom values can be created with a direct type cast
custom := components.LineItemType("custom_value")
```


## Values

| Name                        | Value                       |
| --------------------------- | --------------------------- |
| `LineItemTypeFee`           | fee                         |
| `LineItemTypeMetered`       | metered                     |
| `LineItemTypeCreditDraw`    | credit_draw                 |
| `LineItemTypeCreditOverage` | credit_overage              |
| `LineItemTypeManual`        | manual                      |
| `LineItemTypeDiscount`      | discount                    |
| `LineItemTypeAdjustment`    | adjustment                  |