# ContractLineRenewal

Whether the line is copied into the contract's renewal: `include` copies it, `exclude` ends it with the contract.

## Example Usage

```go
import (
	"github.com/paygentic/sdk-go/models/components"
)

value := components.ContractLineRenewalInclude

// Open enum: custom values can be created with a direct type cast
custom := components.ContractLineRenewal("custom_value")
```


## Values

| Name                         | Value                        |
| ---------------------------- | ---------------------------- |
| `ContractLineRenewalInclude` | include                      |
| `ContractLineRenewalExclude` | exclude                      |