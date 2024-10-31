# Helper types

The library provides different helper types

## Structural constraint types

- `AtLeastOne<T>` ensures at least one field of type T is contained in an object
- `ExactlyOne<T>` ensures an object has exactly one field and this field must be a field contained in type T

## Data extraction types

- `EntityScalarKeys<T>` extracts all the fields of a type T whose value is a scalar as a string union
- `EntityListKeys<T>` extracts all the fields of a type T whose value is an array as a string union