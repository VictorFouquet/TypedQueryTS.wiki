The library provides different helper types

## Primitive helper types

The following types are combined under the `Primitive` type :
- `number`
- `Date `
- `string`
- `boolean`

As `number` and `Date` support the same operations, they are combined under `Numeric` type.

```typescript
type Numeric = number | Date;
type Primitive = Numeric | string | boolean;
```

## Structural constraint types

### AtLeastOne

`AtLeastOne<T>` ensures at least one field of type T is contained in an object

```typescript
let q: AtLeastOne<{ id: number, name: string }>;

// Valid with exactly one key
q = {
  id: 0
};

// Valid with combination of keys
q = {
  id: 0,
  name: "john"
};

// Invalid empty object
q = { };
```

- `ExactlyOne<T>` ensures an object has exactly one field and this field must be a field contained in type T

## Data extraction types

- `EntityScalarKeys<T>` extracts all the fields of a type T whose value is a scalar as a string union
- `EntityListKeys<T>` extracts all the fields of a type T whose value is an array as a string union