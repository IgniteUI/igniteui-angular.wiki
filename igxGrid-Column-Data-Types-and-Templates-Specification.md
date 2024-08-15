# igxGrid Column Data Types and Templates Specification

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [Test Scenarios](#test-scenarios)

4.1. [Test Plan - Date](#test-scenarios-date)

5. [Accessibility](#accessibility)
6. [Assumptions and Limitations](#assumptions-and-limitations)
7. [References](#references)

### Owned by
**Team Name**

**Developer Name**

**Designer Name**

### Requires approval from
- [ ] Peer Developer Name | Date: 
- [x] Stefan Ivanov | Date: 12 Apr 2021

### Signed off by
- [x] Radoslav Mirchev | Date: 13 Apr 2021
- [x] Konstantin Dinev | Date: 15 Nov 2022

## Revision History

| Version | Users                              | Date              | Notes                                     |
|--------:|------------------------------------|-------------------|-------------------------------------------|
| 1.0     | Yoanna Ivanova                     | 07/24/2020        | Initial Draft                             |
| 2.0     | Zdravko Kolev, Yoanna Ivanova      | 04/09/2021        | Currency, Percent, Datetime               |
| 2.1     | Zdravko Kolev                      | 04/20/2021        | Update test plan                          |
| 3.0     | Konstantin Dinev                   | 11/15/2022        | Image                                     |
| 4.0     | Bozhidara Pachilova                | 08/15/2024        | Column editorOptions property             |

## <a name='overview'>1. Overview</a>

The different default templates for various types of data shown in different columns of the grid are crucial for ease of comprehension and distinguishing between the different meanings that columns have in large amounts of data shown in tabular form. The default value for column dataType is a string.

**Number column type**

![Number column](https://i.ibb.co/nMVRvt8/number-column-type.png)

**String column type**

![String column](https://i.ibb.co/jJf22j8/String-column-type.png)

**DateTime column type**

![DateTime column](https://i.ibb.co/KjGyqSB/Date-Time-column-type.jpg)

**Date column type**

![Date column](https://i.ibb.co/HH7F00N/Date-column-type.jpg)

**Time column type**

![Time column](https://i.ibb.co/w6KLQwp/Time-column-type.jpg)

**Boolean column type**

![Boolean column](https://i.ibb.co/njv7RyJ/Boolean-column-type.jpg)

**Currency column type**

![Currency column](https://i.ibb.co/TRgthLL/Currency-column-type.png)

**Percent column type**

![Currency column](https://i.ibb.co/qNbcK2J/Percent-column-type.png)

**Image column type**

![Image column](https://user-images.githubusercontent.com/1472513/202171199-e10c1db2-2762-466b-bdd5-ba803790dcc7.png)


### Objectives

- Providing a default handling of number, string, date, boolean, currency, percent and image column data types
- Enabling data type-specific templates
- RTL support and support for different display formats based on locale settings
- Editing of cell's value
- Increment/decrement of numeric value with keyboard arrow keys (number, currency, percent)
- ARIA support

### Acceptance criteria 
> **Must-have before we can consider the feature a sprint candidate**

1. Default handling for Boolean data type columns.
2. Default handling for Currency and Percent data type columns.
3. Default handling for Datetime and Time data type columns.
4. Default handling for Image data type columns.
5. To be able to perform sorting with any data type columns.
6. To be able to perform filtering operations with any data type columns.
7. To be able to perform editing operations with any data type columns.
8. To be able to perform grouping operations with any data type columns.
9. To have all operations disabled by default for image data type columns.

## <a name='user-stories'>2. User Stories</a>

### Number data type

**Developer stories:**

- Story 1: As a developer, I want to be able to change the value programmatically through the API, so that I have control over the data.
- Story 2: As a developer, I want to be able to specify the format of negative numbers e.g. -23 or (23), so that I have control over how they are displayed.
- Story 3: As a developer, I want to be able to change the format of number value as an integer or non-integer number, so that I can cover different types of numbers.
- Story 4: As a developer, I want to be able to enter specify the number of digits after the decimal point, so that I have control over the number format.
- Story 5: As a developer, I want to be able to enter a thousand separator e.g. 1 000 000 or 1,000,000 so that end users can distinguish large numbers more precisely.
- Story 6: As a developer, I want to be able to format the number value based on locale settings, so that it is shown based on the display formats that the end-user use.

**End-user stories:**

- Story 1: As an end-user, I want to be able to enter different types of numbers e.g. integer, so that I can cover different conditions.
- Story 2: As an end-user, I expect that the number column has a right horizontal alignment so that it can be distinguished from the string value.
- Story 3: As an end-user, I expect that the number column has RTL support so that it can cover other language formats.

> Note: When using up/down **arrow keys** the value should increment/decrement with a step based on the *digitsInfo* - minFractionDigits (The minimum number of digits after the decimal point. Default is 0.)

### String data type

**Developer stories:**

- Story 1: As a developer, I want to be able to change the value programmatically through the API, so that I have control over the data.
- Story 2: As a developer, I expect that very long strings are automatically trimmed and ellipsis is added, so that they can fit the available column width.
- Story 3: As a developer, I want to be able to format strings e.g. display them only as upper case, so that I have control over the display.

**End-user stories:**

- Story 1: As an end-user, I want to be able to enter characters e.g. letters, spaces, punctuation, digits, emojis, so that I can write various combinations of characters.
- Story 2: As an end-user, I want to be able to enter lowercase and uppercase letters, so that I can write names of people, cities, etc.
- Story 3: As an end-user, I expect that the string column has a left horizontal alignment, so it looks like Excel.
- Story 4: As an end-user, I expect that the string column has RTL support so that it supports different languages.

### DateTime, Date and Time data types

**Developer stories:**

- Story 1: As a developer, I want to be able to change the datetime portions e.g. day, month, year, hours, minutes, and seconds through the API, so that I have control over the data.

DateTime

```html
<igx-column field="OrderDate" 
    [dataType]="'dateTime'">
</igx-column>
```

Date

```html
<igx-column field="OrderDate" 
    [dataType]="'date'">
</igx-column>
```

Time

```html
<igx-column field="OrderDate" 
    [dataType]="'time'">
</igx-column>
```

> Note: This is applicable for *Date* and *Time* type columns as well. The date or time portion will be based on the column dataType.

- Story 2:  As a developer, I want the datetime/date/time value 'format' to change based on 'grid.locale' property. If the grid `locale` value is not set, value to be determined based on the global Angular application `LOCALE_ID`.

LOCALE_ID

```ts
import { LOCALE_ID } from '@angular/core';
...

 @Component({
    selector: 'app-component.sample',
    templateUrl: 'grid-component.sample.html',
    providers: [{provide: LOCALE_ID, useValue: 'fr-FR' }]
})

```

Set Grid's locale

```html
<igx-grid locale="'fr-FR'"...>
</igx-grid>

```

- Story 3: As a developer, I want to be able to customize the 'format' and 'timezone' of the datetime/date/time value by passing format options - leveraging the [pipeArgs] column input.

```ts
public options = {
  format: 'longTime',
  timezone: 'UTC'
};
public formatOptions = this.options;
```

```html
<igx-column field="OrderDate" 
    [pipeArgs]="formatOptions" 
    [dataType]="'dateTime'">
</igx-column>
```
> Note: This is applicable for *Date* and *Time* type columns as well. Based on the column type a certain portion of the datetime value will be used.

- Story 4:  As a developer, I want to still be able to pass a custom date pipe through ng-template.

```html
<igx-grid #grid1 [data]="data | async" [autoGenerate]="true" [dataType]="'dateTime'"></igx-grid>

<!-- Through template with the Angular currency pipe -->
<ng-template let-value>
  {{ value | date:'medium'}}
</ng-template>
```

> Note: This is applicable for *Date* and *Time* type columns as well. Based on the column type a certain portion of the datetime value will be used.

- Story 5: As a developer, I want to be able to perform sorting and filtering based on the relying value. In the case of:
  - **DateTime column** - The operation will be performed on the whole *datetime* value.
  - **Time column** - The operation will be performed only on the *time* portion of the value, the *date* portion will be ignored.
  - **Date column** - The operation will be performed only on the *date* portion of the value, the *time* portion will be ignored.

> Note: The custom template should take precedence over the column data type.

- Story 6: As a developer, I want to have the date pickers used in the grid to be controlled by the grid `locale` property. If the grid `locale` is “FR”, I want the same `locale` to be used by the `igx-date-picker` or `igx-date-range-picker`. 

- Story 7: As a developer, I want to be able to control the `weekStart` property of the date pickers used in the grid. The `IColumnPipeArgs` interface to include a `weekStart` property along with the `format`, `display`, `timezone`, etc.:

```typescript
const pipeArgs: IColumnPipeArgs = { 
   weekStart: WEEKDAYS.Monday // or just a number 
   format: 'longDate', 
   timezone: 'UTC', 
   digitsInfo: '1.1-2' 
} 

export interface IColumnPipeArgs { 
    /** The first week day to be be displayed in calendar when filtering or editing a date column */ 
    weekStart?: WEEKDAYS | number; 
    format?: string; 
    timezone?: string; 
    digitsInfo?: string; 
    currencyCode?: string; 
    display?: string; 
} 
```

```html
<igx-column dataType="date" [pipeArgs]="pipeArgs"></igx-column> 
```

- Story 8: As a developer, I want to be able to customize the input format of the built-in cell editors without having to retemplate the entire editor cell. The `IColumnEditorOptions` interface includes a `dateTimeFormat`, property that can define this format.
```ts
export interface IColumnEditorOptions {
    /** A custom or a predefined format string used for the built-in editors of date/time columns */
    dateTimeFormat?: string;
}

const editorOptions: IColumnEditorOptions = {
    dateTimeFormat: 'MM/dd/YYYY',
}
```
```html
<igx-column field="sampleDate" dataType="date" [editorOptions]="editorOptions"></igx-column>
```

- Story 9: As a developer, I want the default cell editors' input format to be inferred from the column's `pipeArgs.displayFormat` in case I have not set the `editorOptions.dateTimeFormat` property. The condition for this is that the `displayFormat` contains only numeric date-time parts or such that can be handled by the editors.

- Story 10: As a developer, I want the default cell editors' input format, if not set through the `editorOptions.dateTimeFormat` or `pipeArgs.displayFormat` properties, to fallback to the format based on the 'grid.locale' property, or the global Angular application `LOCALE_ID`.

- Story 11: As a developer, I want the defined by me cell editors' input format to be applied to the different filter inputs (quick filter, ESF, Advanced filter) in addition to the grid cell. 

**End-user stories:**

- Story 1: As an end-user, I want to be able to set a preferred datetime value through an input, so that I can change its display value in the table.
- Story 2: As an end-user, I expect that the date column has a left horizontal alignment, so it is distinguished from the number column type.
- Story 3: As an end-user, when using a column of type *DateTime* I expect to change the cell value with an input editor that accesses both the date and time portion of the value.

![](https://i.ibb.co/bX4gZXF/DateTime.png)


- Story 4: As an end-user, when using a column of type *Date* I expect to change the cell value with a DatePicker editor.

![](https://i.ibb.co/cLwrQBT/Date.png)


- Story 5: As an end-user, when using a column of type *Time* I expect to change the cell value with a TimePicker editor.

![](https://i.ibb.co/6gD4fps/Time.png)


### Boolean data type

**Developer stories:**

- Story 1: As a developer, I want to have the boolean value display as [check](https://material.io/resources/icons/?search=chec&icon=check&style=baseline) or [clear](https://material.io/resources/icons/?search=erase&icon=clear&style=baseline) material icons instead of true or false by default, so that it is easier and quicker for the end-user to distinguish them.
- Story 2: As a developer, I want to change the boolean value for the column through the API, so that I have direct control over them.
- Story 3: As a developer, I want to be able to change the default way boolean columns are visualized by providing a template, so I have control over the visualization.

**End-user stories:**

- Story 1: Аs an end-user, I want to be able to visually identify what is the current value of a boolean column so that I can distinguish the values quickly.
- Story 2: Аs an end-user, I want to be able to edit the current value of a boolean column so that I can change the state.
- Story 3: Аs an end-user, I expect that the boolean column has a central horizontal alignment so that the icons are more readable and visually clear.

### Currency data type

**Developer stories:**

- Story 1: As a developer, I want to have the currency value displayed with a dollar, euro, or any other currency sign based on **grid.locale** (if not set, grid.locale fallbacks to **app LOCALE_ID**)

LOCALE_ID

```ts
import { LOCALE_ID } from '@angular/core';
...

 @Component({
    selector: 'app-component.sample',
    templateUrl: 'grid-component.sample.html',
    providers: [{provide: LOCALE_ID, useValue: 'fr-FR' }]
})

```

Result:

![Initial state](https://i.ibb.co/vX8hxWY/1.png)

Set Grid's locale

```html
<igx-grid [locale]="'fr-FR'" [data]="data">
</igx-grid>
```

- Story 2: As a developer, I want to be able to customize the 'decimal point (digitsInfo)', 'currencyCode' and 'display' of the currency value by passing a format options - leveraging the [pipeArgs] column input:

```ts
public options = {
  digitsInfo: '3.4-4',
  currencyCode: 'USD',
  display: 'symbol-narrow'
};
public formatOptions = this.options;
```

```html
<igx-column field="UnitsInStock" 
    [pipeArgs]="formatOptions" 
    [dataType]="'currency'">
</igx-column>
```

Result without `pipeArgs`:

![Without pipeArgs](https://i.ibb.co/947pR8H/3.png)

Result with `pipeArgs`:

![With set pipeArgs](https://i.ibb.co/7G06mz8/2.png)

> Note: When using up/down **arrow keys** the value should increment/decrement with a step based on the *digitsInfo* - minFractionDigits (The minimum number of digits after the decimal point. Default is 0.)

- Story 3: As a developer, I want to be able to see the currency symbol while editing a cell. The position is based on the `locale` value (left or right):

![In edit mode](https://i.ibb.co/Lz9hC5h/4.png)

- Story 4: As a developer, I want to still be able to pass a custom currency pipe through ng-template [(online sample)](https://stackblitz.com/edit/angular-gokdfw-ehzkdj?file=src/app/grid/grid-sample-2/grid-sample-2.component.ts):

```html
<igx-grid #grid1 [data]="data | async" [autoGenerate]="true" [dataType]="'currency'"></igx-grid>

<!-- Through template with the Angular currency pipe -->
<ng-template let-value>
  {{ value | currency:'USD':'symbol':'1.0-0'}}
</ng-template>
```

> Note: The custom template should take precedence over the column data type.

- Story 5: As a developer, I want to still be able to pass a custom currency pipe through a column formatter[(online sample)](https://stackblitz.com/edit/angular-gokdfw-ehzkdj?file=src/app/grid/grid-sample-2/grid-sample-2.component.ts):

```ts
  // Through column formatter property
  public formatCurrency(value: number) {
    return `$${value.toFixed(0)}`;
  }

  init(column: IgxColumnComponent, template) {
    switch (column.field) {
      ...
      case "Open Price":
        column.formatter = this.formatCurrency;
        break;
      default:
        return;
    }
```

> Note: The [formatter] should take precedence over the column data type.

**End-user stories:**

- Story 1: Аs an end-user, I want to be able to visually identify what is the current value of a currency column so that I can distinguish the values quickly.
- Story 2: Аs an end-user, I want to be able to edit the current value of a currency column.
- Story 3: As an end-user, I want to see the currency format applied to the Summary row:

![Initial state](https://i.ibb.co/gb00KyH/5.png)

- Story 4: As an end-user, I want to see the currency format applied to the Filtering UI:

![Initial state](https://i.ibb.co/x70bwRC/7.png)

### Percent data type

**Developer stories:**

- Story 1: As a developer, I want to have the cell value displayed with percent (%) symbol when the column dataType is set to 'percent':

![Initial state](https://i.ibb.co/xfq59fz/default-value-with-percent.png)

- Story 2: As a developer, I want to be able to customize the 'decimal point (digitsInfo)' - leveraging the [pipeArgs] column input:

```ts
public options = {
  digitsInfo: '2.2-3'
};
public formatOptions = this.options;
```

```html
<igx-column field="UnitsInStock" 
    [pipeArgs]="formatOptions" 
    [dataType]="'percent'">
</igx-column>
```

Result without `pipeArgs`:

![Without digits info](https://i.ibb.co/xfq59fz/default-value-with-percent.png)

Result with `pipeArgs`:

![With digits info](https://i.ibb.co/TPkMVVq/with-digits-info.png)

> Note: When using up/down **arrow keys** the value should increment/decrement with a step based on the *digitsInfo* - minFractionDigits (The minimum number of digits after the decimal point. Default is 0.)

- Story 3: As a developer, I want to be able to see the percent symbol while editing a cell and modify the underlying data. Also, a preview of the 'percent' equivalent should be shown:

![Preview value](https://i.ibb.co/3pZhhzX/percent-preview.png)

- Story 4: As a developer, I want to still be able to pass a custom currency pipe through ng-template.

> Note: The custom template should take precedence over the column data type.

- Story 5: As a developer, I want to still be able to pass a custom currency pipe through a column formatter.

> Note: The [formatter] should take precedence over the column data type.

**End-user stories:**

- Story 1: Аs an end-user I want to be able to visually identify what is the value of a percent column so that I can distinguish the values from the other columns quickly.
- Story 2: Аs an end-user I want to be able to edit the current value of a percent column. The underlying data source value should be edited, not a formatter equivalent of it.
- Story 3: As an end-user, I want to see the percent symbol part of the Summary row.
- Story 4: As an end-user, I want to be able to distinguish negative from positive percent values by text color.

### Image data type

**Developer stories:**

- Story 1: As a developer, I want to have the cell value coming as image urls displayed as images when column dataType is set to `image`:

[Initial state]

- Story 2: As a developer, I want to have the cell value coming as image urls be picked up for image extensions and be automatically recognized as images making the column dataType image:

```ts
// Matching the below regex should result in default handing for the values as images
(/\.(gif|jpe?g|tiff?|png|webp|bmp)$/i).test(column.ProfilePicture);
```

```html
<igx-column field="ProfilePicture">
</igx-column>
```

- Story 3: As a developer, I want all column operations to be disabled for columns of dataType image, unless I explicitly provide custom strategies for handling each operation:

[Image column sorting/filtering disabled]

**End-user stories:**

- Story 1: Аs an end-user I want to see images in grid cells when image urls are provided in the data source.

## <a name='functionality'>3. Functionality</a>

3.1. End-User Experience 

**Number column**

Initially, users see the number value display:

![Initial state](https://i.ibb.co/Z2MdZnY/Number-default-behavior-01.jpg)

Upon double-click on the cell, the users enter edit mode:

![Edit](https://i.ibb.co/CHBtS8S/Number-default-behavior-02.jpg)

**String column**

Initially, users see the string value display:

![Initial state](https://i.ibb.co/9Ybvf97/string.jpg)

Upon double-click on the cell, the users enter edit mode:

![Edit](https://i.ibb.co/7G971k3/string-edit.jpg)

**Date column**

Initially, users see the date value display:

![Initial state](https://i.ibb.co/GJhcccw/date.jpg)

Upon double-click on the cell, the users enter edit mode:

![Edit](https://i.ibb.co/fqRrbPr/date-edit.jpg)

**Boolean column**

Initially, users see a "clear" icon for false values and a "check" icon for true values:

![Initial state](https://i.ibb.co/5ncbtDQ/Feature-default-behavior-01.jpg)

Upon double-click on the cell, the users enter edit mode with a checkbox:

![Edit](https://i.ibb.co/Vp1nZ6K/Feature-default-behavior-02.jpg)

[Edit boolean type - a prototype](https://cloud.indigo.design/share/c7jvap8jh4hk)

![Dimensions](https://i.ibb.co/2P5ysnD/dimensions.jpg)

> Note: Icons sizes according to display density (cosy, comfortable, compact) - remain the same.

**Currency column**

Initially, users see the currency value display:

![Initial state](https://i.ibb.co/yYrSwqj/currency-initial.png)

Upon double-click on the cell, the users enter edit mode:

![Edit](https://i.ibb.co/6Bgmvjs/currency-edit.png)

**Percent column**

Initially, users see the percent value display:

![Initial state](https://i.ibb.co/N2W5wrV/percent-initial.png)

Upon double-click on the cell, the users enter edit mode:

![Edit](https://i.ibb.co/TrW4wnm/percent-edit.png)

* **Comfortable** display density - default display density with the lowest intense and row height equal to 50px. Left and Right paddings are 24px; Minimal column width is 48px.

![Comfortable](https://i.ibb.co/d2VnyYC/comfortable.jpg)

* **Cosy** display density - the middle intense density with 40px row height. Left and Right paddings are 16px; Minimal column width is 32px.

![Cosy](https://i.ibb.co/mykhjsJ/cosy.jpg)

* **Compact** display density - the density with highest intense and 32px row height. Left and Right paddings are 12px; Minimal column width is 24px.

![Compact](https://i.ibb.co/zm2NysM/compact.jpg)

> Note: There is no change of the typeface when the display density is changed. Only the long string data can be shown with ellipses.

**Image column**

Initially, users see the currency value display:

[Image column Initial state]

3.2. Developer Experience 

3.3. Globalization/Localization 

> **Describe any special localization requirements such as the number of localizable strings, regional formats**

3.4. Keyboard Navigation

|Keys|Description|
|----|-----------|
|    |           |

3.5. API

### Options

|Name|Description|Type|Default value|Valid values|
|--|--|--|--|--|
|  |  |  |  |  |

### Methods

|Name|Description|Return type|Parameters|
|--|--|--|--|
|  |  |  |  |

### Events
|Name|Description|Cancelable|Parameters|
|--|--|--|--|
|  |  |  |  |

## <a name='test-scenarios'>4. Test Scenarios</a>

**Currency type test plan**

1. Verify euro currency sign is present after `grid.locale` property is set to 'fr-FR'
2. Verify changing of the currency sign after using a different `grid.locale` - for example 'en-US' value.
3. Verify a proper set of pipeArgs, example:

```ts
public options = {
  digitsInfo: '3.4-4',
  currencyCode: 'USD',
  display: 'symbol-narrow'
};
public formatOptions = this.options;
```

```html
<igx-column [pipeArgs]="formatOptions" [dataType]="'currency'">
</igx-column>
```

4. Verify that the summary rows have applied formatting based on `locale` and/or `pipeArgs`.
5. Verify that the Filtering UI list is populated with values that include the currency code based on `locale` and/or `pipeArgs`.
6. When a cell is put in edit mode - verify that the editing input group has its currency code displayed.
7. Verify that while editing the value is incremented/decremented with up/down arrow keys based on default step (1) or from `digitsInfo` - minFractionDigits.

**Percent type test plan**

1. Verify percent (%) symbol is present after column dataType is set to 'percent' value.
2. Verify that **preview value** is present on cell and row editing.
3. Verify a proper set of pipeArgs, example:

```ts
public options = {
  digitsInfo: '1.4-4',
};
public formatOptions = this.options;
```

```html
<igx-column [pipeArgs]="formatOptions" [dataType]="'percent'">
</igx-column>
```

4. Verify that the summary rows have applied formatting based on `pipeArgs`.
5. Verify that the Filtering UI list is populated with values that include the percent symbol and formatting based on `pipeArgs`.
6. When a cell is put in edit mode - verify that the editing input group has its percent sign displayed.
7. Verify that while editing the value is incremented/decremented with up/down arrow keys based on default step (1) or from `digitsInfo` - minFractionDigits.
8. Verify that negative values have appropriate text color.

**Image type test plan**

1. Verify image templates are rendered when image regex is recognized without explicit data type.
2. Verify image templates are rendered with explicit data type.
3. Verify operations (sorting/filtering/grouping/summaries/editing) are off by default.

### <a name='test-scenarios-date'>4.1. DateTime, Date and Time type test plan</a>

#### Common tests
1. Verify a proper set of pipeArgs, example:

```ts
public options = {
  format: 'longTime',
  timezone: 'UTC'
};
public formatOptions = this.options;
```

```html
// dateType could be 'dateTime', 'date' and 'time'
<igx-column [pipeArgs]="formatOptions" [dataType]="'dateTime'">
</igx-column>
```

2. Verify that the summary rows have applied formatting based on `pipeArgs`.
3. Verify that while editing the DateTime, Date, or Time value, it would be incremented/decremented with up/down arrow keys.
4. Verify that the value is submitted on enter press after updating it with arrow keys.
5. Verify `editorOptions.dateTimeFormat` is applied as input format for the default cell editor.
6. Verify `pipeArgs.format` is applied as input format for the default cell editor if numeric and `editorOptions.dateTimeFormat` is unset.
7. Verify the default locale format is applied as input format for the default cell editor when `editorOptions/pipeArgs` formats are unset.
8. Verify the `editorOptions.dateTimeFormat`/`pipeArgs.format` or a locale-based input format is applied for the filtering inputs (quick filter, ESF, advanced).

#### Filtering
1. [Exce-style filtering] Verify that the value input is not editable when any Unary operands are used.
2. [Exce-style filtering] Verify that the Filtering UI list is populated with values with a format based on the set `pipeArgs`.
3. [Quick filter] Verify that on open/close (toggle) and blur of the editor the value is not submitted for filtering (the chip should not be added).
4. Filter by all available conditions (IgxTimeFilteringOperand, IgxDateTimeFilteringOperand, IgxDateFilteringOperand) - Example with At, Not At, Before, After, At or Before, At or After, Empty, Not Empty, Null, Not Null

## <a name='accessibility'>5. Accessibility</a>

> **ARIA Support**

When the grid is loaded and a cell of any type is selected the default aria support will be present - the elements are navigable and the values will be identified with ease by any narrator. For example, the number value will be read by its number and relevant Column header when a cell of type Currency is selected, the number value will be read with the corresponding currency sign and related column header, the same applies to the percent and date type columns.

> Note: Boolean type column currently is not returning any readable value and only the column header is read.

Based on the column type when a cell is put in edit mode, the following components with editing capabilities will appear:
- **Number** - Regular igxInput. 'Edit text numeric' and number value will be read.
- **DateTime** - igxDateTimeEditor directive is used. 'Edit text' and the date value will be read.
- **Date** - igxDatePicker is used when put in edit mode. 'Edit text' and the date value will be read. [DatePicker ARIA spec](https://github.com/IgniteUI/igniteui-angular/wiki/Date-Picker-Specification#accessibility).
- **Time** - igxTimePicker is used when put in edit mode. 'Edit text' and the time value will be read.
- **Boolean** - ARIA support only for the column header is present when the cell is selected. When the cell is put in edit mode 'Checkbox not checked/checked' will be read.
- **Currency** - `Edit text numeric` and the numeric value will be read, without the currency sign.
- **Percent** - `Edit text numeric` and the numeric value will be read, without pronouncing the percent sign.

> **RTL Support**

## <a name='assumptions-and-limitations'>6. Assumptions and Limitations</a>
|Assumptions | Limitation Notes|
|--|--|
|  |  |

## <a name='references'>7. References</a>
> **Specify all referenced external sources**
