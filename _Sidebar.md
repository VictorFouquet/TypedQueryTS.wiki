## Home
- [Overview](https://github.com/VictorFouquet/TypedQueryTS/wiki)
- [Selecting](https://github.com/VictorFouquet/TypedQueryTS/wiki#selecting)
- [Sorting](https://github.com/VictorFouquet/TypedQueryTS/wiki#sorting)
- [Filtering](https://github.com/VictorFouquet/TypedQueryTS/wiki#filtering)
- [Building Blocks](https://github.com/VictorFouquet/TypedQueryTS/wiki#building-blocks)

## Query

Query is the main type that should be used to build a strongly typed [query](https://github.com/VictorFouquet/TypedQueryTS/wiki/Query) tree that :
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

## Query clauses

### [Selecting](https://github.com/VictorFouquet/TypedQueryTS/wiki/Selecting)
- [Select Clause](https://github.com/VictorFouquet/TypedQueryTS/wiki/Selecting#select-clause)
- [Selection](https://github.com/VictorFouquet/TypedQueryTS/wiki/Selecting#selection)

### [Sorting](https://github.com/VictorFouquet/TypedQueryTS/wiki/Sorting)
- [OrderBy Clause](https://github.com/VictorFouquet/TypedQueryTS/wiki/Sorting#orderby-clause)
- [Ordering](https://github.com/VictorFouquet/TypedQueryTS/wiki/Sorting#ordering)
- [Hierarchical Ordering](https://github.com/VictorFouquet/TypedQueryTS/wiki/Sorting#hierarchical-ordering)

### [Filtering](https://github.com/VictorFouquet/TypedQueryTS/wiki/Filtering)
- [Where Clause](https://github.com/VictorFouquet/TypedQueryTS/wiki/Filtering#where-clause)
- [Scalar Conditions](https://github.com/VictorFouquet/TypedQueryTS/wiki/Filtering#scalar-conditions)
- [List Conditions](https://github.com/VictorFouquet/TypedQueryTS/wiki/Filtering#list-conditions)
- [Logical Conditions](https://github.com/VictorFouquet/TypedQueryTS/wiki/Filtering#logical-conditions)

## Building Blocks

### [Operations](https://github.com/VictorFouquet/TypedQueryTS/wiki/Operations)
- [Numerical Operations](https://github.com/VictorFouquet/TypedQueryTS/wiki/Operations#numerical-operations)
- [Literal Operations](https://github.com/VictorFouquet/TypedQueryTS/wiki/Operations#literal-operations)
- [Boolean Operations](https://github.com/VictorFouquet/TypedQueryTS/wiki/Operations#boolean-operations)

### [Operators](https://github.com/VictorFouquet/TypedQueryTS/wiki/Operator)
- [Equality](https://github.com/VictorFouquet/TypedQueryTS/wiki/Operator#equality-operator)
- [Numerical](https://github.com/VictorFouquet/TypedQueryTS/wiki/Operator#numerical-operators)
- [Literal](https://github.com/VictorFouquet/TypedQueryTS/wiki/Operator#literal-operators)
- [Boolean](https://github.com/VictorFouquet/TypedQueryTS/wiki/Operator#boolean-operators)
- [List](https://github.com/VictorFouquet/TypedQueryTS/wiki/Operator#list-operators)
- [Logical](https://github.com/VictorFouquet/TypedQueryTS/wiki/Operator#logical-operators)
- [OrderBy](https://github.com/VictorFouquet/TypedQueryTS/wiki/Operator#orderby-operators)
- [InferOperator](https://github.com/VictorFouquet/TypedQueryTS/wiki/Operator#infer-operator-util)

### [Helpers](https://github.com/VictorFouquet/TypedQueryTS/wiki/Helper-types)
- [Primitives](https://github.com/VictorFouquet/TypedQueryTS/wiki/Helper-types#primitive-helper-types)
- [Structural Constraints](https://github.com/VictorFouquet/TypedQueryTS/wiki/Helper-types#structural-constraint-types)
- [Data extraction](https://github.com/VictorFouquet/TypedQueryTS/wiki/Helper-types#data-extraction-types)