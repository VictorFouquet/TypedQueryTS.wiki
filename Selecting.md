The following objects will be used to illustrate a selection :

```typescript
interface User {
    id: number
    firstname: string,
    address: Address,
    grades: number[],
    todos: Todo[],
};

interface Address {
    streetNumber: number,
    streetName: string,
    zipcode: number,
    city: string
};

interface Todo {
    title: string
    ratings: number[]
}
```

Selection can be done on the entity's primitive fields :

```typescript
const selection: Selection<User> = { // Direct field selection ✅
    id: true
};
```

Selection can be done on the entity's nested objects primitive fields :

```typescript
const selection: Selection<User> = { // Nested object field selection ✅
    address: {
        zipcode: true      
    }
};
```

Selection can be done on the entity's flat arrays of primitive fields :

```typescript
const selection: Selection<User> = { // Flat array of primitives field selection ✅
    grades: true
};
```


Selection can be done on the entity's flat arrays of nested object fields :

```typescript
const selection: Selection<User> = { // Flat array of nested object field selection ✅
    todos: {
        title: true,
    }
}
```

If an entity contains fields associated to nested arrays values, those fields will not be selectable :

```typescript
// Invalid selection on nested array fields ❌
const selection: Selection<{ binGrid: boolean[][]}> = {
    binGrid: true
}
```

Instead, the nested arrays should be implemented by nesting objects containing flat arrays :

```typescript
// Valid selection on nested array fields ✅
const selection: Selection<User> = {
    todos: {
        grades: true
    }
}
```