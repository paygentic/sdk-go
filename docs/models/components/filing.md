# Filing

Whether the tax records of the discount are filed with Quaderno: `pending` until filed, `filed` when done, `needs_manual_filing` when Quaderno refused and you file it by hand.

## Example Usage

```go
import (
	"github.com/paygentic/sdk-go/models/components"
)

value := components.FilingPending

// Open enum: custom values can be created with a direct type cast
custom := components.Filing("custom_value")
```


## Values

| Name                      | Value                     |
| ------------------------- | ------------------------- |
| `FilingPending`           | pending                   |
| `FilingFiled`             | filed                     |
| `FilingNeedsManualFiling` | needs_manual_filing       |