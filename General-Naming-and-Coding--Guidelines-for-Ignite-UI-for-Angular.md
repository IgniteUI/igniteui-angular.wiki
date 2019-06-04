## <a name='revision-history'>Revision History</a>

| Version   | User            | Date              | Notes                   |
| --------: | --------------- | ----------------- | ----------------------- |
| 0.1       | Zdravko Kolev   | June 4, 2019      | Initial version         |

- [ ] Radoslav Karaivanov | Date:
- [ ] Konstantin Dinev | Date:

## General Naming Guidelines
1. Follow the [Single responsibility principle](Single responsibility principle) to all components and services.
   1. Use dashes to separate words in the descriptive name (Separate File Names with Dots and Dashes)
   2. File names, do give the filename the conventional suffix (such as `.component.ts`, `.directive.ts`, `.module.ts`, `.pipe.ts`, or `.service.ts`) for a file of that type. Follow a pattern that describes the symbol's feature then its type.  `Example`: The recommended pattern is `feature.type.ts` (badge.component.ts)
   3. Do name test specification files the same as the component they test (with a suffix of `.spec`; `Example`: `badge.component.spec.ts`)
   4. Extract templates and styles into a separate file, when more than 3 lines. Name the template file `[component-name].component.html`, where `[component-name]` is the component name the style file with `[component-name].component.css`.
	
2. Do define small functions and consider limiting to no more than 75 lines.
3. Component selectors - Use `igx` as a selector prefix and `dashed-case` or `kebab-case` for naming the element selectors of components.

```
@Component({
selector: 'igx-badge',
templateUrl: 'badge.component.html'
})
export class IgxBadgeComponent {}
```

4. Directive selector - Use `igx` as a selector prefix and lower camel case for naming the selectors of directives.

```
@Directive({
selector: '[igxAutocomplete]'
})
export class IgxAutocompleteDirective
```
5. Use attribute directives when you have presentation logic without a template.
   1. Use upper camel case for class names `export class IgxAvatar`
   2. Add 'Igx' prefix to class names `export class IgxAvatar`
   3. Do use consistent names for all pipes, named after their feature
   4. Do name events with the prefix on. [Different in Angular guideline](https://angular.io/guide/styleguide#style-05-16).

## Coding Conventions
1. Use `upper camel case` when naming `classes` and `interfaces` (`exceptionService` to `ExceptionService`)
2. Use `camelCase` for `methods`, `properties` and `local variables`.
3. Use `capitalized` enums. [Different in TypeScript guidelines](https://github.com/Microsoft/TypeScript/wiki/Coding-guidelines).
4. Use `underscore` for `private properties` (private _size: string). [Different in TypeScript guidelines](https://github.com/Microsoft/TypeScript/wiki/Coding-guidelines).
5. Use "I" as a prefix for `interface names`. [Different in TypeScript guidelines](https://github.com/Microsoft/TypeScript/wiki/Coding-guidelines).
6. Use whole words in names when possible.
