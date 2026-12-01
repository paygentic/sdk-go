# InvoiceLineItemType

The kind of the stored line. New values may be added, so treat an unrecognised one as a line of an unknown kind rather than failing. A `credit_draw` line records the credits a credit price drew from the customer's credit pool and bills no money; a `credit_overage` line bills the credits no pool grant could cover.

## Example Usage

```go
import (
	"github.com/paygentic/sdk-go/models/components"
)

value := components.InvoiceLineItemTypeFee

// Open enum: custom values can be created with a direct type cast
custom := components.InvoiceLineItemType("custom_value")
```


## Values

| Name                               | Value                              |
| ---------------------------------- | ---------------------------------- |
| `InvoiceLineItemTypeFee`           | fee                                |
| `InvoiceLineItemTypeMetered`       | metered                            |
| `InvoiceLineItemTypeCreditDraw`    | credit_draw                        |
| `InvoiceLineItemTypeCreditOverage` | credit_overage                     |
| `InvoiceLineItemTypeManual`        | manual                             |
| `InvoiceLineItemTypeDiscount`      | discount                           |
| `InvoiceLineItemTypeAdjustment`    | adjustment                         |