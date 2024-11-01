The following example objects will be used to illustrate the different conditions that can be built in the next sections :

```typescript
interface User {
    id: number
    firstname: string,
    lastname: string,
    address: Address,
    grades: number[],
    locations: Address[],
};

interface Address {
    streetNumber: number,
    streetName: string,
    zipcode: number,
    city: string
};
```
### OrderBy Clause
- An orderBy clause must be built by using the `orderBy` key to nest an `Ordering` or `HierarchicalOrdering` object.

Examples:

```typescript
const orderById: OrderByClause<User> = {
    orderBy: {
        id: "asc"  // Orders by ascending id ✅
    }
};

const orderByZipCode: OrderByClause<User> = {
    orderBy: {
        address: {
            zipcode: "desc"  // Orders by address' zipcode descending id ✅
        }
    }
};

const orderByIdThenZipCode: OrderByClause<User> = {
    orderBy: [
        { id: "asc" },                   // Orders by ascending id ✅
        { address: { zipcode: "desc" }   // Then by address' zipcode descending id ✅
    ]
};
```

### Ordering

- An ordering query can be built using any of the entity's primitive field associated to an [order by operator](https://github.com/VictorFouquet/TypedQueryTS/wiki/Operator#orderby-operators)
- An ordering query can be built using any of the entity's nested objects fields associated to a nested `Ordering` query object
- An ordering query cannot be built using array fields, either they contain primitive or objects

Examples:
```typescript
let orderBy: Ordering<User>;

// Order users by ascending id ✅
orderBy = {
    id: 'asc'
};

// Order users by descending name ✅
orderBy = {
    firstname: 'desc'
};

// Order users by nested ascending address' city ✅
orderBy = {
    address: {
        city: 'asc'
    }
};

// Invalid for ordering by two fields ❌
orderBy = {
    id: 'asc',
    firstname: 'desc'
}

// Invalid for ordering by arrays ❌
orderBy = {
    grades: 'asc'
};

orderBy = {
    locations: {
        city: 'desc'
    }
};
```

### Hierarchical Ordering

- An hierarchical ordering can be built by providing a list of `Ordering` query object
- Consecutive ordering statements will be used in the order of the list if two compared primitives have the same value

Examples:
```typescript
let orderBy: HierarchicalOrdering<User>;

orderBy = [
    { id: 'asc'},                 // Order by id ✅
    { firstname: 'desc' },        // then by firstname ✅
    { address: { city: 'asc' } }  // then by address' city ✅
];
```