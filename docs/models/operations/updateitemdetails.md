# UpdateItemDetails


## Fields

| Field                                                            | Type                                                             | Required                                                         | Description                                                      |
| ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- |
| `Code`                                                           | `*string`                                                        | :heavy_minus_sign:                                               | ITEM_IN_LIVE_CONTRACT when a live contract's line uses the item. |
| `ItemID`                                                         | `*string`                                                        | :heavy_minus_sign:                                               | N/A                                                              |
| `Count`                                                          | `*int64`                                                         | :heavy_minus_sign:                                               | How many live contracts use the item.                            |
| `Contracts`                                                      | [][operations.Contract](../../models/operations/contract.md)     | :heavy_minus_sign:                                               | Up to five of the live contracts that use the item.              |