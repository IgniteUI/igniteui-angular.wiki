# Row Pinning Specification

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [ARIA support](#aria-support)
5. [Assumptions and Limitations](#assumptions-and-limitations)
6. [References](#references)


## Revision History
## <a name='overview'>1. Overview</a>
Pinned Column are visible all the time. Horizontal scrolling is applied to the rest of the columns.

| Version | User             | Date                 | Notes                                     |
|--------:|------------------|----------------------|-------------------------------------------|
| 0.1     | Stamen Stoychev  | February 19, 2020    | API draft                                 |

### Objectives

Allows the developer to programmatically pin one or more rows to the top or bottom of the grid.

## <a name='user-stories'>2. User Stories</a>

Developer:

 - Story 1: As a citizen developer, ...


End user:

 - Story 1: As an end user, ...


### Acceptance criteria 

1. Programmatically pin rows ...

## <a name='functionality'>3. Functionality</a>

3.1. End User Experience

It's up to the developer to decide if the default UI for row pinning is enabled for end users. Otherwise pinning will be exclusive to API calls. By default rows are always pinned one after the other (the second pinned appears ***under*** the first pinned one) regardless of the pinning position.

3.2. Developer Experience

Nothing specific is required by the developer in order to allow row pinning. The grid exposes API that allows pinning/unpinning a row by its id that always works. Additionally, where the row is pinned is controlled with the `pinning` input with the following signature:

```typescript
export interface IPinningConfig {
    columns?: ColumnPinningPosition;
    rows?: RowPinningPosition;
}

@Input()
pinning: IPinningConfig;
```

Where `RowPinningPosition` is an enumeration with two options - `RowPinningPosition.Top` and `RowPinningPosition.Bottom`.


3.3. Globalization/Localization

> **Describe any special localization requirements such as the number of localizable strings, regional formats**

3.4. User Interface


3.5. Navigation


3.6. API

### Inputs

| Name    | Type           | Default value                    | Valid values | Description |
|---------|----------------|----------------------------------|--------------|-------------|
| pinning | IPinningConfig | { rows: RowPinningPosition.Top } | Top / Bottom | Controls the pinning direction as a configuration object for both rows and columns |
| ? UI    |                |                                  |              |             |

### Outputs

### Methods

| Name       | Parameters                 | Return type | Description                                                                                                  |
|------------|----------------------------|-------------|--------------------------------------------------------------------------------------------------------------|
| pinRow     | rowID: any, index?: number | boolean     | Pins the row specified by PK or ref, at the chosen index (optional) and returns if the operation succeeded   |
| unpinRow   | rowID: any, index?: number | boolean     | Unpins the row specified by PK or ref, at the chosen index (optional) and returns if the operation succeeded |


## <a name='aria-support'>4. ARIA Support</a>

> **Specify only if applicable**

## <a name='assumptions-and-limitations'>5. Assumptions and Limitations</a>

## <a name='references'>6. References</a>
> **Specify all referenced external sources, incl. competitors’ links. Remove before publishing outside Infragistics**
