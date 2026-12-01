# CreditPoolLedgerGrant


## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `ID`                                                                         | `string`                                                                     | :heavy_check_mark:                                                           | N/A                                                                          |
| `ExpiresAt`                                                                  | [*time.Time](https://pkg.go.dev/time#Time)                                   | :heavy_check_mark:                                                           | The grant's own expiry, or null if it never expires.                         |
| `ConversionRate`                                                             | `string`                                                                     | :heavy_check_mark:                                                           | The pool's pricing-unit conversion rate ($ per credit), as a decimal string. |