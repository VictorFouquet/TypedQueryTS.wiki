Query is the main type that should be used to build a strongly typed tree that :
- takes a generic argument to maintain structural, logical and semantical constraints inside the tree
- supports select clauses to extract data
- supports where clauses to filter data
- supports orderBy clauses to sort data
- supports any combination of select, where and orderBy clauses
- supports empty object assignation

Example

```typescript
const query: Query<User> = {
    // Select clause ✅
    select: {
        name: true,
        address: {
            zipcode: true
        }
    },
    // Where clause ✅
    where: {
        name: "John",
        address: {
            zipcode: {
                gte: 10000,
                lt:  20000,
            }
        }
    },
    // OrderBy clause ✅
    orderBy: [
        { name: "asc" },
        { address: { zipcode: "desc" } }
    ]
}
```