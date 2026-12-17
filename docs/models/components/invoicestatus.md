# InvoiceStatus

The current status of the invoice. APPROVED: the invoice was approved and Paygentic is issuing it; it moves to ISSUED on its own, usually within seconds, unless it is cancelled first. PROJECTED is returned only by GET /v2/invoices/projected and is never the status of a stored invoice.

## Example Usage

```go
import (
	"github.com/paygentic/sdk-go/models/components"
)

value := components.InvoiceStatusActive

// Open enum: custom values can be created with a direct type cast
custom := components.InvoiceStatus("custom_value")
```


## Values

| Name                         | Value                        |
| ---------------------------- | ---------------------------- |
| `InvoiceStatusActive`        | ACTIVE                       |
| `InvoiceStatusClosing`       | CLOSING                      |
| `InvoiceStatusClosed`        | CLOSED                       |
| `InvoiceStatusCalculating`   | CALCULATING                  |
| `InvoiceStatusDraft`         | DRAFT                        |
| `InvoiceStatusApproved`      | APPROVED                     |
| `InvoiceStatusIssued`        | ISSUED                       |
| `InvoiceStatusPaymentFailed` | PAYMENT_FAILED               |
| `InvoiceStatusPaid`          | PAID                         |
| `InvoiceStatusCancelled`     | CANCELLED                    |
| `InvoiceStatusWrittenOff`    | WRITTEN_OFF                  |
| `InvoiceStatusFailed`        | FAILED                       |
| `InvoiceStatusProjected`     | PROJECTED                    |