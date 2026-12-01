# ContractStatus

`draft` and `rejected` hold while the contract was never approved. After approval the status follows the dates, on the customer's clock: `scheduled` before `contractStart`, `active` from it, and `ended` once `contractEnd` or `terminatedAt` has passed.

## Example Usage

```go
import (
	"github.com/paygentic/sdk-go/models/components"
)

value := components.ContractStatusDraft

// Open enum: custom values can be created with a direct type cast
custom := components.ContractStatus("custom_value")
```


## Values

| Name                      | Value                     |
| ------------------------- | ------------------------- |
| `ContractStatusDraft`     | draft                     |
| `ContractStatusRejected`  | rejected                  |
| `ContractStatusScheduled` | scheduled                 |
| `ContractStatusActive`    | active                    |
| `ContractStatusEnded`     | ended                     |