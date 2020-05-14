You can check whether a filterion instance holds some value.

```typescript
const exists = new Filterion()
    .fromQueryString('/?show=yes')
    .exists('show', 'yes')
// => true
```

or even check whether a filter has even been applied:

```typescript
const exists = new Filterion()
    .fromQueryString('/?show=yes')
    .exists('show')
// => true
```