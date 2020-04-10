Filterion can be used in a type-safe context:

```typescript
import { Filterion } from 'filterion';

const filterion = new Filterion<{ name: string }>()
  .add('price', 649);

/*
error TS2345: Argument of type '"price"' is not assignable to parameter of type '"name"'.
*/
```

Also, the base `Filterion<S>` type can be extended:

```typescript
import { Filterion } from 'filterion';

interface IUser {
  name: string;
}

class UserFilter extends Filterion<IUser> {}

const f = new UserFilter();
```