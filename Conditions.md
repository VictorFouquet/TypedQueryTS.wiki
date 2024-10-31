Condition types are the main building blocks for typing a `where` clause.

`WhereCondition` type takes a generic argument from which it can extract the queryable fields.

It allows to build sub-conditions on nested entities and collections contained in the main object.

Logical operations `or` and `not` can be implemented at the condition's root level.

By default, the association of fields inside the condition object is set to a logical `and`.

The following example objects will be used to illustrate the different conditions that can be built in the next sections :

```typescript
interface User {
    id: number
    firstname: string,
    lastname: string,
    address: Address,
    grades: number[],
    todos: Todo[],
    binGrid: boolean[][]
};

interface Address {
    streetNumber: number,
    streetName: string,
    zipcode: number,
    city: string
};

interface Todo {
    title: string
}
```

## Scalar conditions

### Primitive conditions

- Scalar conditions can be performed on any scalar field of the entity, either it is a primitive or a nested entity.
- A primitive scalar can be associated to the primitive [operation](https://github.com/VictorFouquet/TypedQueryTS/wiki/Operations) type corresponding to its value.
- Alternatively, the scalar key can be directly associated to the value used for the condition, representing an equality operation query.

Examples:

```typescript
let condition: WhereCondition<User>;

condition = { // Simple condition to get user by id ✅
    id: 5
};
// Composed condition combining both direct equality and LiteralOperation ✅
condition = {
    firstname: {
        startswith: "J", endswith: "n"
    },
    lastname: "Doe"
};

// Invalid as User interface doesn't contain an email field ❌
condition = {
    email: "abc@mail.com"
}
```

### Nested entity condition

- A nested entity scalar condition must be a nested condition containing at least one of the nested entity fields

Examples:

```typescript
let condition: WhereCondition<User>;

// Nested condition getting users whose address' zipcode equals 123456 ✅
condition = {
    address: {
        zipcode: 12345
    }
};

// Composed condition on nested entity field ✅
condition = {
    address: {
        street: "Main Street",
        city: { contains: "city" }
    }
};

// Composed condition combining primitive and nested entity condition ✅
condition = {
    lastname: "Doe",
    address: {
        street: "Main Street",
        city: { contains: "city" }
    }
};

// Invalid as nested Address interface doesn't contain a state field ❌
condition = {
    address: { state: "State" }
}
```

## List conditions

The `WhereCondition` makes use of the [list operator](https://github.com/VictorFouquet/TypedQueryTS/wiki/Operator#list-operators) types to handle conditions on list fields.

Both entity and primitive elements are supported to create the list conditions.

A list condition inside a List field can contain only one list operator.

**Note that all the following examples can be combined**, for instance, the `WhereCondition` type would support conditions on an object containing lists of nested objects that contain nested arrays of primitives in their fields.

#### Primitive list condition

- A primitive list condition can be built with any of the `ListOperator` keys
- The associated value must be an operation compatible with the value of the items in the list

Examples:

```typescript
let conditon: WhereCondition<User>;
// Condition to get all users who have at least one 5 in their grades ✅
condition = {
    grades: {
        some: 5
    }
};

// Condition to get all users who have none of their grades between 5 and 15 ✅
condition = {
    grades: {
        none: { gte: 5, lte: 15}
    }
};

// Invalid for combining two list conditions inside the same field ❌
condition = {
    grades: {
        all: 5,
        some: { gt: 5 }
    }
};
```

### Entity list condition

- An entity list condition can be built with any of the [list operator](https://github.com/VictorFouquet/TypedQueryTS/wiki/Operator#list-operators) keys
- The associated value must be an entity operation compatible with the entity elements keys

Examples:

```typescript
let conditon: WhereCondition<User>;

// Condition to get all users who have at least one todo with title "Todo" in their todos ✅
condition = {
    todos: {
        some: {
            title: "Todo"
        }
    }
};
```

#### Nested list condition

- A nested list condition can be built with any of the [list operator](https://github.com/VictorFouquet/TypedQueryTS/wiki/Operator#list-operators) keys
- A nested list condition can only be built for fields that are nested arrays of primitives or objects
- The `ListOperator` must be nested to follow the structure of the nested arrays they target

Examples:

```typescript
let conditon: WhereCondition<User>;

// Condition to get users whose binary grid has at least one row with all values set to true ✅
condition = {
    binGrid: {
        some: {
            all: true
        }
    }
};
```

## Logical conditions

The `WhereCondition` type makes use of [logical operators](https://github.com/VictorFouquet/TypedQueryTS/wiki/Operator#logical-operators) to offer flexibility when dealing with conditions.

The default association in a combined condition is an implicit logical `and`.

### Or conditions

- An or condition for type T must be associated to a tupple containing two sub-conditions of type `WhereCondition<T>`

Examples:

```typescript
let condition: WhereCondition<User>;

// Get users whose id is either 0 or 1 ✅
condition = {
    or: [
        { id: 0 },
        { id: 1 }
    ]
};

// Get users whose name starts with John or ends with Doe ✅
condition = {
    or: [
        { name: { startswith: "John" } },
        { name: { endswith: "Doe" } }
    ]
};
```

### Not conditions

- A not condition for type T must be associated to a sub-query of type `WhereCondition<T>`

Examples:

```typescript
let condition: WhereCondition<User>;

// Get users whose id is not 0 ✅
condition = {
    not: { id: 0 }
};

// Get users whose name does not starts with John ✅
condition = {
    not: { 
        name: { startswith: "John" }
    }
};
```

### Combined logical conditions

- Any logical combination can be used to build a condition

Examples:

```typescript
let condition: WhereCondition<User>;

// Get users whose name starts with "John" OR ends with "Doe" AND is NOT "John Doe" ✅
condition = {
    or: [
        { name: { startswith: "John" } },
        { name: { endswith: "Doe" } }
    ],
    not: { name: "John Doe" }
};
```