- [Revision history](#revision-history)
- [Coding conventions](#coding-conventions)
- [General naming guidelines](#general-naming-guidelines)
- [Test implementation guidelines](#test-implementation-guidelines)

## <a name='revision-history'>Revision History</a>

| Version   | User            | Date              | Notes                   |
| --------: | --------------- | ----------------- | ----------------------- |
| 0.1       | Zdravko Kolev   | June 4, 2019      | Initial version         |

- [ ] Radoslav Karaivanov | Date:
- [ ] Konstantin Dinev | Date:

## <a name='coding-conventions'>Coding Conventions<a>
1. Use `upper camel case (PascalCase)` when naming `classes` and `interfaces` (`exceptionService` to `ExceptionService`)
2. Use `camelCase` for `methods`, `properties` and `local variables`.
3. Use `capitalized` enums. [Different in TypeScript guidelines](https://github.com/Microsoft/TypeScript/wiki/Coding-guidelines).
4. Use `underscore` for `private properties` (private _size: string). [Different in TypeScript guidelines](https://github.com/Microsoft/TypeScript/wiki/Coding-guidelines).
5. Use `underscore` for `private events` (private _onOpening(event: OverlayCancelableEventArgs))
6. Use "I" as a prefix for `Interface names`. [Different in TypeScript guidelines](https://github.com/Microsoft/TypeScript/wiki/Coding-guidelines).
7. Explicitly set the type of a returned element. Example with `HTMLElement` below:
```typescript
public get element(): HTMLElement {
    return this.elementRef.nativeElement;
}
```
8. Use `@hidden` tag to hide classes, methods, properties, and events from the API documentation:
```typescript
/**
 * @hidden
 */
public toggleRowEditingOverlay(show) { .. }
```
9. Provide detailed descriptions to classes, properties, methods and events. This is mandatory for `public` and optional for `private` and `protected` members:
```typescript
/**
 * An @Input property that autogenerates the `IgxGridComponent` columns.
 * The default value is false.
 * ```html
 * <igx-grid [data]="Data" [autoGenerate]="true"></igx-grid>
 * ```
 * @memberof IgxGridBaseComponent
 */
@Input()
public autoGenerate = false;
```
10. Using of `Anonymous objects` is not a good practice. Instead of having an anonymous object type define a specific `Interface` that can be referenced by our code.
11. Use whole words in names when possible.
12. [Strive for Cyclomatic Complexity not higher than 7](https://blogs.msdn.microsoft.com/zainnab/2011/05/17/code-metrics-cyclomatic-complexity/)

## <a name='general-naming-guidelines'>General Naming Guidelines<a>
1. Use upper camel case for class names `export class IgxAvatar`
2. Add 'Igx' prefix to class names `export class IgxAvatar`
3. Do use consistent names for all pipes, named after their feature
4. Do name events with the prefix on. [Different in Angular guideline](https://angular.io/guide/styleguide#style-05-16).
5. Use attribute directives when you have presentation logic without a template.
6. Use dashes to separate words in the descriptive name (Separate File Names with Dots and Dashes)
7. File names, do give the filename the conventional suffix (such as `.component.ts`, `.directive.ts`, `.module.ts`, `.pipe.ts`, or `.service.ts`) for a file of that type. Follow a pattern that describes the symbol's feature then its type.  `Example`: The recommended pattern is `feature.type.ts` (badge.component.ts)
8. Do name test specification files the same as the component they test (with a suffix of `.spec`; `Example`: `badge.component.spec.ts`)
9. Extract templates and styles into a separate file, when more than 3 lines. Name the template file `[component-name].component.html`, where `[component-name]` is the component name the style file with `[component-name].component.css`.	
10. Do define small functions and consider limiting to no more than 75 lines.
11. Component selectors - Use `igx` as a selector prefix and `dashed-case` or `kebab-case` for naming the element selectors of components.
12. Component styling follows the [BEM methodology](http://getbem.com/)

```typescript
@Component({
selector: 'igx-badge',
templateUrl: 'badge.component.html'
})
export class IgxBadgeComponent {}
```

13. Directive selector - Use `igx` as a selector prefix and lower camel case for naming the selectors of directives.

```typescript
@Directive({
selector: '[igxAutocomplete]'
})
export class IgxAutocompleteDirective
```

## Test implementation guidelines
1. Use separate `describes`. When multiple tests are using the same `testBed`, it should be initialized in a `beforeEach`. [Example](https://github.com/IgniteUI/igniteui-angular/blob/master/projects/igniteui-angular/src/lib/grids/grid/grid-multi-cell-selection.spec.ts#L14):
```typescript
describe('IgxGrid - Multi Cell selection', () => {
    configureTestSuite();
    beforeEach(async(() => {
        TestBed.configureTestingModule({
            declarations: [
                SelectionWithScrollsComponent,
                SelectionWithTransactionsComponent
            ],
            imports: [NoopAnimationsModule, IgxGridModule]
        }).compileComponents();
    }));
    describe('Base', () => {
        ...
        beforeEach(fakeAsync(/** height/width setter rAF */() => {
           fixture = TestBed.createComponent(TestComponentX);
           ...
        }));

        it('Should be able to select a range with mouse dragging', () => {
...
```
2. The helper functions for the tests are in HelperUtils. Review and reuse them in tests instead of rewriting them. For example, `verifyCheckbox()`, `clearOverlay()` etc.

3. Tests should be excluded with pending() function; Do not use `x`. Example:
```
it('my it block', () => {
   pending('my pending comment');
   ...
});
```
4. When writing tests for a new control/functionality the method `configureTestSuite()` must be called.
5. When adding tests for the Grids (`igxGrid`, `igxTreeGrid`, `igxHieraticalGrid`) the test beds from the files `grid-base-components.spec`, `grid-samples.spec` and `tree-grid-components.spec.ts` should be used or extended /Most probably one of the test components already defined in them would be suitable for your scenario/. When a new test component is necessary, add it to one of these files so it can be easily reused later. 
6. Avoid defining test components in the test files. Define them in a separate file instead (for example, `grid-samples.spec.ts`) so they can be easily reused in other test files.  
7. Implement different tests for each scenario, based on the `Test plan`.
8. Common logic should be exposed in separate functions. Example:
```typescript
// tests column and column group header rendering
function testColumnGroupHeaderRendering(column: DebugElement, width: number, height: number,
title: string, descendentColumnCssClass?: string, descendentColumnCount?: number) {}
```
9. When keyboard or mouse events are needed, the functions from the UIInteractions (ui-interactions.spec) should be used. For example `UIInteractions.triggerKeyDownEvtUponElem('tab', cell.nativeElement, true)`, `UIInteractions.simulateClickAndSelectCellEvent()`, `UIInteractions. simulateTouchMoveEvent()` etc. New event functions should also be added here.
10. Define constants when using a class name as a selector to find an element for easier maintenance.
```typescript
const ITEM_CLASS = 'igx-grid-summary__item';
const SUMMARY_ROW = 'igx-grid-summary-row';
const SUMMARY_CELL = 'igx-grid-summary-cell';
```
11. Consider `fakeAsync`
- When using animations
- Using of `fixture.detectChanges` and `tick()`
- Do not use `fakeAsync` and `setTimeout`
- Keep in mind requests cannot be made, we should mock the service.
12. Use `native` async (when `fakeAsync` is not an option) - [Example](https://github.com/IgniteUI/igniteui-angular/blob/master/projects/igniteui-angular/src/lib/navigation-drawer/navigation-drawer.component.spec.ts#L507).
- When there are delays in the execution. For example, when testing `Grid's scrolling` or `Resizing` - this is because the `scrolling` is happening out of the `zone`.
- When using `await wait` with `fixture.detectChanges()`.
13. Consider Jasmine `async` and `callback` when using promises - whenStable, rendering done, etc.
14. Avoid using `done()` callback, with `timeout()` and `fixture.whenStable` when possible.
15. Use `NoopAnimationsModule` in tests where animations are not the subject of tests.
```typescript
import { NoopAnimationsModule } from '@angular/platform-browser/animations';
```
16. Use `Spies` to:
 - check for different calls. Example:
```typescript
    it('should not trigger onRemove event when ..', () => {
        ...
        const firstChipComp = fix.componentInstance.chips.toArray()[0];
        spyOn(firstChipComp.onRemove, 'emit');
```
 - prevent a certain function from execution. For example:
```
    // Spy the saveBlobToFile method so the files are not really created
    spyOn(ExportUtilities as any, 'saveBlobToFile');
```