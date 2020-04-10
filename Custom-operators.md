Filterion allows usage of custom, user-defined operators:

```javascript
import { Filterion } from 'filterion';

const filterion = new Filterion({ operators: ['=', '<', '>'], defaultOperator: '=' })
      .add('name', 'Max')
      .add('age', 0, '>')
      .add('age', 100, '<');

```

Please keep in mind that custom operators array must include the default operator value.