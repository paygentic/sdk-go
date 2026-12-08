# UpdateItemRenewal

Whether a contract line for this item renews with its contract when the line does not say. include renews it, exclude ends it with the contract. When null, a one-off line is excluded and any other line is included. Send null to clear it.

## Example Usage

```go
import (
	"github.com/paygentic/sdk-go/models/operations"
)

value := operations.UpdateItemRenewalInclude
```


## Values

| Name                       | Value                      |
| -------------------------- | -------------------------- |
| `UpdateItemRenewalInclude` | include                    |
| `UpdateItemRenewalExclude` | exclude                    |