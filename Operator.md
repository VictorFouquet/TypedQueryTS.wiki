The library provides different `Operators` to help implement the logic when building a query.

## Equality Operator
- `eq` : Equality operator as `EqualityOp`, can be used for any primitive besides `boolean`

## Numerical Operators

Used as a key-type association constraint in [numerical operations](https://github.com/VictorFouquet/TypedQueryTS/wiki/Operations#numerical-operations)

- `lt | lte`: Lower bound operators as `LowerOp`, can be used for `number` and `Date`
- `gt | gte`: Upper bound operators as `UpperOp`, can be used for `number` and `Date`
- `EqualityOp | gt | gte | lt | lte`: Numerical operators as `NumericalOperator`, can be used for `number` and `Date`

## Literal Operators

Used as a key-type association constraint in [literal operations](https://github.com/VictorFouquet/TypedQueryTS/wiki/Operations#literal-operations)
- `like`: Like operator as `LikeOperator`, can be used for `string` dynamic pattern matching
- `EqualityOp | LikeOperator | contains | startswith | endswith`: Literal operators as `LiteralOperator`, can be used for `string`

## Boolean Operators

Used as a key-type association constraint in [boolean operations](https://github.com/VictorFouquet/TypedQueryTS/wiki/Operations#boolean-operations)

- `EqualityOp | is | not`: Boolean operators, as `BooleanOperator`, can be used for `boolean`

## List Operators

Used as a key-type association constraint in [list conditions](https://github.com/VictorFouquet/TypedQueryTS/wiki/Filtering#list-conditions)

- `some | all | none`: Array operators as `ListOperator`, can be used for array with any element type

## Logical Operators

Used as a key-type association constraint in [logical conditions](https://github.com/VictorFouquet/TypedQueryTS/wiki/Filtering#logical-conditions)

- `NOT | OR`: Logical operators as `LogicalOperator`, can be used for a sub query object

## OrderBy Operators

Used as a key-type association constraint in [sorting operations](https://github.com/VictorFouquet/TypedQueryTS/wiki/Sorting)

- `asc | desc`: OrderBy operators as `OrderByOperator`, can be associated to any `Ordering` field query

## Infer Operator Util

An operator util type to infer the value of an operator from the type of a target value is provided as `InferOperator<T>`.

**This util type can only be used to retrieve the operators that can be associated to a primitive**, i.e. `NumericalOperator`, `LiteralOperator` and `BooleanOperator`

This util type enforces the previously described operator-value constraints.