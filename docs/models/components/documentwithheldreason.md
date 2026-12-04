# DocumentWithheldReason

Why no Paygentic-rendered document exists for this invoice, or null when none was withheld. A tax-registered merchant's document is a compliance artefact, so it is withheld unless the recorded tax reconciles with the provider exactly and the registered issuer identity is complete. Non-null therefore always accompanies pdfSource `null`, and never `paygentic`: an invoice whose document is withheld is not served the provider's in its place, because recording that link would mark the invoice as already served and stop a later repair rendering ours. Use it to tell a withheld invoice apart from one that simply has no document yet — both report pdfSource `null`, and only a withheld one names why. An invoice issued before Paygentic rendered every document can report pdfSource `tax_provider` with no reason, and needs no repair. Both an invoice with no document and a withheld one can be repaired by POST /v2/invoices/{id}/generate-pdf. `tax_unreconciled`: the provider's tax figure was never recorded against this invoice. `issuer_identity_incomplete`: the registered legal name, tax ID or address is missing from the tax registration. `issuer_lookup_failed`: the tax registration could not be read from the provider, and the read is retried automatically for up to 3 days; it needs no action from you in that time. `tax_component_unpriceable`: a recorded tax component carried no presentable amount. `ledger_mismatch`: the recorded tax figures and the invoice's own totals disagree. `tax_provider_disagrees`: the provider re-read its filing and reported a different tax to the one this invoice was charged — terminal, because correcting an issued invoice is a credit note's job, so retrying the repair cannot clear it. New values may be added, so treat an unrecognised one as withheld rather than failing.

## Example Usage

```go
import (
	"github.com/paygentic/sdk-go/models/components"
)

value := components.DocumentWithheldReasonTaxUnreconciled

// Open enum: custom values can be created with a direct type cast
custom := components.DocumentWithheldReason("custom_value")
```


## Values

| Name                                             | Value                                            |
| ------------------------------------------------ | ------------------------------------------------ |
| `DocumentWithheldReasonTaxUnreconciled`          | tax_unreconciled                                 |
| `DocumentWithheldReasonIssuerIdentityIncomplete` | issuer_identity_incomplete                       |
| `DocumentWithheldReasonIssuerLookupFailed`       | issuer_lookup_failed                             |
| `DocumentWithheldReasonTaxComponentUnpriceable`  | tax_component_unpriceable                        |
| `DocumentWithheldReasonLedgerMismatch`           | ledger_mismatch                                  |
| `DocumentWithheldReasonTaxProviderDisagrees`     | tax_provider_disagrees                           |