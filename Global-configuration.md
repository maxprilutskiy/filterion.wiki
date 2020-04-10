Filterion global configuration can be configured as well. It then will be used by default for all newly created instances.

```javascript
import { Filterion } from 'filterion';

Filterion.configure({ defaultOperator: '==', operators: ['=='] });

const f = new Filterion()
  .add('name', 'Max');

console.log(f);

/*
{ name: { '==': [ 'Max' ] } }
*/
```