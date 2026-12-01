# GroupBy

Group invoice data by dimension. Allowed values: 'plan' (max 5 groups, top 4 + 'other' when exceeding; invoices with no subscription form one 'none' group labelled 'No plan'), 'customer' (max 25 groups, top 24 + 'other' when exceeding, sorted by revenue descending), both in one currency like an ungrouped read, 'currency' (one entry per currency, primary currency first then alphabetical). Note: groupBy values are mutually exclusive — combining them returns a 400 error. When groupBy=currency is active, top-level netRevenue, invoices, and payments fields are omitted; currencyBreakdown is the sole data source.

## Example Usage

```go
import (
	"github.com/paygentic/sdk-go/models/operations"
)

value := operations.GroupByPlan
```


## Values

| Name              | Value             |
| ----------------- | ----------------- |
| `GroupByPlan`     | plan              |
| `GroupByCustomer` | customer          |
| `GroupByCurrency` | currency          |