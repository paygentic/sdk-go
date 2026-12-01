# ContractCreateLine


## Supported Types

### ContractItemLineEntry

```go
contractCreateLine := components.CreateContractCreateLineContractItemLineEntry(components.ContractItemLineEntry{/* values here */})
```

### ContractPlanVersionLineEntry

```go
contractCreateLine := components.CreateContractCreateLineContractPlanVersionLineEntry(components.ContractPlanVersionLineEntry{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch contractCreateLine.Type {
	case components.ContractCreateLineTypeContractItemLineEntry:
		// contractCreateLine.ContractItemLineEntry is populated
	case components.ContractCreateLineTypeContractPlanVersionLineEntry:
		// contractCreateLine.ContractPlanVersionLineEntry is populated
}
```
