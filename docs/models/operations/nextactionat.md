# NextActionAt

Filter for invoices ready for processing (platform only). Lists subscription invoices only: invoices that belong to a customer are not processed this way yet.

## Example Usage

```go
import (
	"github.com/paygentic/sdk-go/models/operations"
)

value := operations.NextActionAtReady
```


## Values

| Name                | Value               |
| ------------------- | ------------------- |
| `NextActionAtReady` | ready               |