# igxGrid Column Data Types and Templates Specification

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)  
 - [Number data type](#number-type)
 - [String data type](#string-type)
 - [Date data type](#date-type)
 - [Boolean data type](#bool-type)
 - [Currency data type](#currency-type)
3. [Functionality](#functionality)

### Owned by
**Team Name - Team Leader Name**

### Requires approval from
- [ ] Peer Developer Name | Date: 
- [ ] Stefan Ivanov | Date: 

### Signed off by
- [ ] Radoslav Mirchev | Date: 
- [ ] Platform Architect Name | Date: 

## Revision History

| Version | Users                              | Date              | Notes                                     |
|--------:|------------------------------------|-------------------|-------------------------------------------|
| 0.1     | Yoanna Ivanova                     | Date              | Initial Draft                             |
| 1.0     | Zdravko Kolev                      | 02/03/2021        | Currency data type column                 |

## <a name='overview'>1. Overview</a>

### Objectives
The different default templates for various types of data shown in different columns of the grid are crucial for ease of comprehension and distinguishing between the different meanings that columns have in large amounts of data shown in tabular form.

**Number column type**

![Number column](https://i.ibb.co/nMVRvt8/number-column-type.png)

**String column type**

![String column](https://i.ibb.co/jJf22j8/String-column-type.png)

**Date column type**

![Date column](https://i.ibb.co/HH7F00N/Date-column-type.jpg)

**Boolean column type**

![Boolean column](https://i.ibb.co/njv7RyJ/Boolean-column-type.jpg)

**Currency column type**
![Currency column](https://i.ibb.co/4pw6tzG/currency-Type.png)

### Acceptance criteria 
> **Must-have before we can consider the feature a sprint candidate**

1.
2.
3.
...

## <a name='user-stories'>2. User Stories</a>

### <a id='number-type'>Number data type</a>

**Developer stories:**

- Story 1: As a developer, I want to be able to change the value programmatically through the API, so that I have control over the data.
- Story 2: As a developer, I want to be able to specify the format of negative numbers e.g. -23 or (23), so that I have control over how they are displayed.
- Story 3: As a developer, I want to be able to change the format of number value as an integer or non-integer number, so that I can cover different types of numbers.
- Story 4: As a developer, I want to be able to enter specify the number of digits after the decimal point, so that I have control over the number format.
- Story 5: As a developer, I want to be able to enter a thousand separator e.g. 1 000 000 or 1,000,000 so that end users can distinguish large numbers more precisely.
- Story 6: As a developer, I want to be able to format the number value based on locale settings, so that it is shown based on the display formats that the end-user use.

**End-user stories:**

- Story 1: As an end-user, I want to be able to enter different types of numbers e.g. integer, currency, percent, so that I can cover different conditions.
- Story 2: As an end-user, I expect that the number column has a right horizontal alignment so that it can be distinguished from the string value.
- Story 3: As an end-user, I expect that the number column has RTL support so that it can cover other language formats.

### <a id='string-type'>String data type</a>

**Developer stories:**

- Story 1: As a developer, I want to be able to change the value programmatically through the API, so that I have control over the data.
- Story 2: As a developer, I expect that very long strings are automatically trimmed and ellipsis is added, so that they can fit the available column width.
- Story 3: As a developer, I want to be able to format strings e.g. display them only as upper case, so that I have control over the display.

**End-user stories:**

- Story 1: As an end-user, I want to be able to enter characters e.g. letters, spaces, punctuation, digits, emojis, so that I can write various combinations of characters.
- Story 2: As an end-user, I want to be able to enter lowercase and uppercase letters, so that I can write names of people, cities, etc.
- Story 3: As an end-user, I expect that the string column has a left horizontal alignment, so it looks like Excel.
- Story 4: As an end-user, I expect that the string column has RTL support so that it supports different languages.

### <a id='date-type'>Date data type</a>

**Developer stories:**

- Story 1: As a developer, I want to be able to change the date portions e.g. day, month, year, programmatically through the API, so that I have control over the data.
- Story 2: As a developer, I want to be able to format the date and time value, so that I can adjust them according to locale format (dd/mm/yyyy, month/dd, etc. and hh:mm:ss, hh:tt, etc.).
- Story 3: As a developer, I want to be able to show only the time portion of the date, so that I hide the rest of the date when it is not needed.

**End-user stories:**

- Story 1: As an end-user, I want to be able to select a preferred date through a date picker, so that I can change its display value in the table.
- Story 2: As an end-user, I want to be able to edit the date as text, so that I can change its display value in the table.
- Story 3: As an end-user, I expect that the date column has a left horizontal alignment, so it is not confused with the number column type.


### <a id='bool-type'>Boolean data type</a>

**Developer stories:**

- Story 1: As a developer, I want to have the boolean value display as [check](https://material.io/resources/icons/?search=chec&icon=check&style=baseline) or [clear](https://material.io/resources/icons/?search=erase&icon=clear&style=baseline) material icons instead of true or false by default, so that it is easier for the end-user to distinguish them.
- Story 2: As a developer, I want to change the boolean value for the column through the API, so I have direct control over them.
- Story 3: As a developer, I want to be able to change the default way boolean columns are visualized by providing a template, so I have control over the visualization.

**End-user stories:**

- Story 1: Аs an end-user, I want to be able to visually identify what is the current value of a boolean column so that I can distinguish the values quickly.
- Story 2: Аs an end-user, I want to be able to edit the current value of a boolean column so that I can change the state.
- Story 3: Аs an end-user, I expect that the boolean column has a central horizontal alignment so that the icons are more readable and visually clear.

### <a id='currency-type'>Currency data type</a>

**Developer stories:**

- Story 1: As a developer, I want to have the currency value display as dollar, euro or any other currency based on [`currencyCode`, `symbol` or `symbol-narrow`](https://angular.io/api/common/CurrencyPipe#currencypipe):

```html
<p>{{Value | currency:'INR':'code'}}</p>

<!--output 'CA$100.23'-->
<p>{{Value | currency:'CAD':'symbol'}}</p>

<!--output '$100.23'-->
<p>{{Value |currency:'CAD':'symbol-narrow'}}</p>

<!--output '₹100.23'-->
<p>{{Value |currency:'INR':'symbol-narrow'}}</p>

<!--output 'Indian Rupee100.23'-->
<p>{{Value | currency:'INR':'Indian Rupee'}}</p>
```
Few countries like Canada have two currency codes like symbol CA$ and symbol-narrow $. If the country locale does not have symbol-narrow, default symbol will be displayed.

Indian rupee does not have symbol-narrow so the default rupee symbol displayed.

If I want to display my own custom name as symbol I should pass symbol as a parameter as shown in last example. I am passing ‘Indian Rupee’ as display parameter.

- Story 2:  As a developer I want to be able to customize the decimal point of the currency value by passing a digitInfo parameter.

The syntax of the digitInfo parameter should be: “numberOfInteger:minimumFractions-maxFractions”.

```html
<!--output '₹0,100.35'-->
<p>{{Value |currency:'INR':'symbol':'4.2-2'}}</p>

<!--output '₹100.2'-->
<p>{{Value |currency:'INR':'symbol':'3.1-1'}}</p>
```

Angular Currency Pipe by default displays two decimal points irrespective of currency type. 

- Story 3: As a developer I want to be able to pass a `local` format as parameter:

```html
<!--output '0 100,23 $CA'-->
<p>{{Value | currency:'CAD':'symbol':'4.2-2':'fr'}}</p>

<!--output '100,23 $CA'-->
<p>{{Value | currency:'CAD':'symbol':'3.2-2':'fr'}}</p>
```

- Story 4: As a developer I want to still be able to pass a custom currency pipe through ng-template [(online sample)](https://stackblitz.com/edit/angular-gokdfw-ehzkdj?file=src/app/grid/grid-sample-2/grid-sample-2.component.ts):

```html
<igx-grid (onColumnInit)="init($event, t)" #grid1 [data]="data | async" [autoGenerate]="true"></igx-grid>
<br />

<!-- Through template with the Angular currency pipe -->
<ng-template #t let-value>
  {{ value | currency:'USD':'symbol':'1.0-0'}}
</ng-template>
```
- Story 5: As a developer I want to still be able to pass a custom currency pipe through a column formatter[(online sample)](https://stackblitz.com/edit/angular-gokdfw-ehzkdj?file=src/app/grid/grid-sample-2/grid-sample-2.component.ts):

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

**End-user stories:**

- Story 1: Аs an end-user, I want to be able to visually identify what is the current value of a currency column so that I can distinguish the values quickly.
- Story 2: Аs an end-user, I want to be able to edit the current value of a currency column so that I can change the value.

## <a name='functionality'>3. Functionality</a>

3.1. End-User Experience 

**Number column**

Initially, users see the number value display.

![Initial state](https://i.ibb.co/Z2MdZnY/Number-default-behavior-01.jpg)

Upon double click on the cell, the users enter edit mode.

![Edit](https://i.ibb.co/CHBtS8S/Number-default-behavior-02.jpg)

**String column**

Initially, users see the string value display.

![Initial state](https://i.ibb.co/9Ybvf97/string.jpg)

Upon double click on the cell, the users enter edit mode.

![Edit](https://i.ibb.co/7G971k3/string-edit.jpg)

**Date column**

Initially, users see the date value display.

![Initial state](https://i.ibb.co/GJhcccw/date.jpg)

Upon double click on the cell, the users enter edit mode.

![Edit](https://i.ibb.co/fqRrbPr/date-edit.jpg)

**Boolean column**

Users see a "clear" icon for false values and a "check" icon for true values.

![Initial state](https://i.ibb.co/5ncbtDQ/Feature-default-behavior-01.jpg)

Upon double click on the cell, the users enter edit mode.

![Edit](https://i.ibb.co/Vp1nZ6K/Feature-default-behavior-02.jpg)

[Edit boolean type - a prototype](https://cloud.indigo.design/share/c7jvap8jh4hk)

![Dimensions](https://i.ibb.co/2P5ysnD/dimensions.jpg)

* Icons sizes according to display density (cosy, comfortable, compact) - remain the same.

* **Comfortable** display density - default display density with the lowest intense and row height equal to 50px. Left and Right paddings are 24px; Minimal column width is 48px.

![Comfortable](https://i.ibb.co/d2VnyYC/comfortable.jpg)

* **Cosy** display density - the middle intense density with 40px row height. Left and Right paddings are 16px; Minimal column width is 32px.

![Cosy](https://i.ibb.co/mykhjsJ/cosy.jpg)

* **Compact** display density - the density with highest intense and 32px row height. Left and Right paddings are 12px; Minimal column width is 24px.

![Compact](https://i.ibb.co/zm2NysM/compact.jpg)

* There is no change of the typeface when the display density is changed. Only the long string data can be shown with ellipses.
