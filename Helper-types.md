The library provides different helper types

## Primitive helper types

The following types are combined under the `Primitive` type :
- `number`
- `Date `
- `string`
- `boolean`

As `number` and `Date` support the same operations, they are combined under `Numeric` type.

```typescript
// Valid assignments ✅
const num:  Primitive = 0;
const date: Primitive = new Date();
const str:  Primitive = "";
const bool: Primitive = true;

// Valid narrowed assignments ✅
const narrowNum:  Numerical = 0;
const narrowDate: Numerical = new Date();

// Invalid assignments ❌
const obj: Primitive = { };
const arr: Primitive = [ ];

// Invalid narrowed assignments ❌
const narrowStr:  Numerical = "";
const narrowBool: Numerical = true;
```

## Structural constraint types

### AtLeastOne

`AtLeastOne<T>` ensures at least one field of type T is contained in an object

```typescript
let q: AtLeastOne<{ id: number, name: string }>;

// Valid with exactly one key ✅
q = {
  id: 0
};

// Valid with combination of keys ✅
q = {
  id: 0,
  name: "john"
};

// Invalid empty object ❌
q = { };
```

### ExactlyOne

- `ExactlyOne<T>` ensures an object has exactly one field and this field must be a field contained in type T


```typescript
let q: ExactlyOne<{ id: number, name: string }>;

// Valid with exactly one key ✅
q = {
  id: 0
};

// Invalid with combination of keys ❌
q = {
  id: 0,
  name: "john"
};

// Invalid empty object ❌
q = { };
```

## Data extraction types

Helper types provided to help the extraction of key-value pairs contained in a given object.

### EntityScalarKeys

- `EntityScalarKeys<T>` extracts all the fields of a type T whose value is a scalar as a string union

```typescript
interface Entity {
  id: number,
  name: string,
  grades: number[],
  nicknames: string[]
}

// Valid assignment ✅
const id:   EntityScalarKeys = "id";
const name: EntityScalarKeys = "name";

// Invalid for assigning array associated fields ❌
const grades:    EntityScalarKeys = "grades";
const nicknames: EntityScalarKeys = "nicknames";
```

### EntityListKeys

- `EntityListKeys<T>` extracts all the fields of a type T whose value is an array as a string union

```typescript
interface Entity {
  id: number,
  name: string,
  grades: number[],
  nicknames: string[]
}

// Valid assignment ✅
const grades:    EntityScalarKeys = "grades";
const nicknames: EntityScalarKeys = "nicknames";

// Invalid for assigning scalar associated fields ❌
const id:   EntityScalarKeys = "id";
const name: EntityScalarKeys = "name";
```