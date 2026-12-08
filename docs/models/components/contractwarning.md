# ContractWarning

A note on the pending change that never stops an approval. `CONTRACT_HAS_RENEWAL`: the contract has a renewal, which copied its lines when it was created and does not take this change; make the change on the renewal too.


## Fields

| Field                                                                            | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `Code`                                                                           | [components.ContractWarningCode](../../models/components/contractwarningcode.md) | :heavy_check_mark:                                                               | N/A                                                                              |
| `RenewalContractID`                                                              | `string`                                                                         | :heavy_check_mark:                                                               | Unique identifier for a contract.                                                |
| `RenewalContractStart`                                                           | [time.Time](https://pkg.go.dev/time#Time)                                        | :heavy_check_mark:                                                               | N/A                                                                              |
| `Message`                                                                        | `string`                                                                         | :heavy_check_mark:                                                               | N/A                                                                              |