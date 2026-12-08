# CreateItemRenewal

Whether a contract line for this item renews with its contract when the line does not say. include renews it, exclude ends it with the contract. When null, a one-off line is excluded and any other line is included.

## Example Usage

```go
import (
	"github.com/paygentic/sdk-go/models/operations"
)

value := operations.CreateItemRenewalInclude
```


## Values

| Name                       | Value                      |
| -------------------------- | -------------------------- |
| `CreateItemRenewalInclude` | include                    |
| `CreateItemRenewalExclude` | exclude                    |