**General Naming Guidelines**

1. Implement `'igx'` as a selector prefix (dash separator)
2. Naming: follow a pattern that describes the symbol's feature then its type. The recommended pattern is feature.type.ts (`badge.component.ts`)
3. Use dashes to separate words in the descriptive name. (Separate File Names with Dots and Dashes)
4. Use upper camel case for class names (`export class IgxAvatar`)
5. Add `'Igx'` prefix to class names (`export class IgxAvatar`)
6. Do use consistent names for all pipes, named after their feature
7. Do name test specification files the same as the component they test (with a suffix of `.spec`; Example: `badge.component.spec.ts`) 
8. Prefixes for Directives - 

```
@Directive({
    selector: '[igxLabel]
})
```

**Coding Conventions:**

1. Use upper camel case when naming classes and interfaces (`exceptionService to ExceptionService`)
2. Do use lower camel case to name properties and methods
3. Use underscore for private properties (`private _size: string`)
4. Use capitalized `enums`:

bad:
```ts
export enum A: {
   VALUE1,
   VALUE2
}
```

good:
```ts
export enum A: {
   Value1,
   Value2
}
```
