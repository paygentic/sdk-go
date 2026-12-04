# ContractEntitlementBlocker

What blocks a line's entitlement: a line of a contract, or an entitlement that no contract line owns.


## Supported Types

### ContractLineEntitlementBlocker

```go
contractEntitlementBlocker := components.CreateContractEntitlementBlockerContractLine(components.ContractLineEntitlementBlocker{/* values here */})
```

### ContractOwnerlessEntitlementBlocker

```go
contractEntitlementBlocker := components.CreateContractEntitlementBlockerEntitlement(components.ContractOwnerlessEntitlementBlocker{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch contractEntitlementBlocker.Type {
	case components.ContractEntitlementBlockerTypeContractLine:
		// contractEntitlementBlocker.ContractLineEntitlementBlocker is populated
	case components.ContractEntitlementBlockerTypeEntitlement:
		// contractEntitlementBlocker.ContractOwnerlessEntitlementBlocker is populated
	default:
		// Unknown type - use contractEntitlementBlocker.GetUnknownRaw() for raw JSON
}
```
