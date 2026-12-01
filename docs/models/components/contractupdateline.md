# ContractUpdateLine


## Supported Types

### ContractExistingLineEntry

```go
contractUpdateLine := components.CreateContractUpdateLineContractExistingLineEntry(components.ContractExistingLineEntry{/* values here */})
```

### ContractItemLineEntry

```go
contractUpdateLine := components.CreateContractUpdateLineContractItemLineEntry(components.ContractItemLineEntry{/* values here */})
```

### ContractPlanVersionLineEntry

```go
contractUpdateLine := components.CreateContractUpdateLineContractPlanVersionLineEntry(components.ContractPlanVersionLineEntry{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch contractUpdateLine.Type {
	case components.ContractUpdateLineTypeContractExistingLineEntry:
		// contractUpdateLine.ContractExistingLineEntry is populated
	case components.ContractUpdateLineTypeContractItemLineEntry:
		// contractUpdateLine.ContractItemLineEntry is populated
	case components.ContractUpdateLineTypeContractPlanVersionLineEntry:
		// contractUpdateLine.ContractPlanVersionLineEntry is populated
}
```
