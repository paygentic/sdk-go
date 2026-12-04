# PlanCreditExpiry

When each refill's credits expire. Optional on write and always returned on read; an allocation stored without one reads as `never`. `end_of_period` is accepted only with a `recurrencePeriod`.


## Supported Types

### PlanCreditExpiryNever

```go
planCreditExpiry := components.CreatePlanCreditExpiryNever(components.PlanCreditExpiryNever{/* values here */})
```

### PlanCreditExpiryEndOfPeriod

```go
planCreditExpiry := components.CreatePlanCreditExpiryEndOfPeriod(components.PlanCreditExpiryEndOfPeriod{/* values here */})
```

### PlanCreditExpiryAfter

```go
planCreditExpiry := components.CreatePlanCreditExpiryAfter(components.PlanCreditExpiryAfter{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch planCreditExpiry.Type {
	case components.PlanCreditExpiryTypeNever:
		// planCreditExpiry.PlanCreditExpiryNever is populated
	case components.PlanCreditExpiryTypeEndOfPeriod:
		// planCreditExpiry.PlanCreditExpiryEndOfPeriod is populated
	case components.PlanCreditExpiryTypeAfter:
		// planCreditExpiry.PlanCreditExpiryAfter is populated
	default:
		// Unknown type - use planCreditExpiry.GetUnknownRaw() for raw JSON
}
```
