# js=(()=>'love')()
Just found a great use for self-executing functions: to declare a bunch of related constants!

Let's say you have an object `Foo` with a property `type` which can be either `FOOS`, `FOOZ` or (as @plrenaudin likes to say) `FUSS`. A typical implementation would be:
```
const FOOS = 'FOOS';
const FOOZ = 'FOOZ';
const FUSS = 'FUSS';
```

Then you want to a provide a list of all Foo types to, say display in drop-down, but still expose each type individually for specific logic, you add:
```
const types = [FOOS, FOOZ, FUSS];
export { types, FOOS, FOOZ, FUSS };
```

That's a lot of exports! Self-execution function to the rescue!
```
const types = (() => {
  const FOOS = 'FOOS';
  const FOOZ = 'FOOZ';
  const FUSS = 'FUSS';
  return {
    FOOS, FOOZ, FUSS,
    all: [FOOS, FOOZ, FUSS]
  }
})();
export { types };
```

In client code, you can now `import { types } from './foo'`, then use the list with `types.all`, or individual values as `types.FOOS`, etc.

This pattern is even more useful when you need to add more domain value lists to the same file, example `kind` which can be `BAR`, `BAZ` or even `FOOS`. What we typically do in that case (without this pattern) is to prepend with `TYPE_` and `KIND_`, as in `TYPE_FOOS` & `KIND_FOOS` to differentiate `FOOS`. Well, not with this pattern which cleanly adds:
```
...
const kinds = (() => {
  const BAR = 'BAR';
  const BAZ = 'BAZ';
  const FOOS = types.FOOS;
  return {
    BAR, BAZ, FOOS,
    all: [BAR, BAZ, FOOS]
  };
})();
export { types, kinds };
```