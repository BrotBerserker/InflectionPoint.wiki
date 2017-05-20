# Naming Conventions
## C++
### UFUNCTIONs
- Kategorie:  `Category="InflectionPoint|{Unterkategorie}"`
---
# Coding Conventions
### Actor über SetLifeSpan zerstören (zu klären)
- `[Actor].SetLifeSpan(DestroyDelay + 0.0000001); // 0 does not destroy o0 `
- DestroyDelay z.B. als UPROPERTY
- **Sinn**: DestroyDelay kann dadurch z.B. im BlueprintEditor intuitiv auf 0 gesetzt werden, um den Actor sofort zu zerstören