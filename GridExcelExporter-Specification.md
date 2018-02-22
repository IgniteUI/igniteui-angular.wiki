Feature specification for the GridExcelExporter feature.

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)

## Revision History
## <a name='overview'>1. Overview</a>
 
| Version | User |	Date | Notes |  
|--|--|--|--|
|1.0  |DDavidkov  |	2/22/2018 | Initial Draft |

### Objectives

We want to provide an option to export the IgniteUI for Agular IgxGridComponent to excel. By default the resulting xlsx file will fully represent the exported grid. This means that it will contain all the columns and rows visible to the end user, in the order they are shown. All the filtered and hidden rows and columns shouldn't be a part of the exported xlsx file. Once implemented, features that affect the UI of the grid, such as summaries or pinned columns, will also be reflected in the exported grid.

However, we will also allow the developers to specify if they want to export hidden columns or filtered out rows. The developers will also be able to prevent the exporting of columns and rows that are visible in the grid and change values of the exported cells. We will provide options for setting the width and the height of the rows and columns in the exported file, while choosing reasonable defaults if such settings are not provided.

Another option available to the developer will be to export JSON with homogeneous data directly to excel.

We will only support xlsx format and the exporter will always create a new file with one sheet containing our grid.

## <a name='user-stories'>2. User Stories</a>

Developer:

 - As a developer, I want to provide options for exporting the IgxGridComponent to Excel.
 - As a developer, I want to be able to control which columns and rows are exported with options to change the exported data.
 - As a developer, I want additional features that affect the UI of the grid to also be reflected in the exported Excel file.
 - As a developer, I want to be able to export homogeneous JSON data to excel.
 - As a developer, I want to be able to specify the width and height of columns and rows in the excel file.

End user:

 - As an end user, I want to be able to export the grid I am working on directly in excel.
 - As an end user, I want the exported grid to closely represent the grid shown on the screen.

### Acceptance criteria 

1. Be able to export the IgxGrid and the resulting excel file to closely represent the grid.
2. Be able to prevent any column or row from exporting, this includes the headers.
3. Be able to specify the column width and the row height in the exported excel file.
4. Be able to export homogeneous JSON data.

## <a name='functionality'>3. Functionality</a>
The exporter will provide means of exporting the IgxGrid to excel files.

3.1. End User Experience 
The user will not be directly aware of the existence of the exporter as it will have no UI. They will be able to export the grid through button clicks or other other means provided by the developer.

3.2. Developer Experience 
The exporter will provide a method that can be called to do the exporting. The exporter will also have properties that can be used to modify the layout of the exported excel, such as whether hidden columns or filtered out rows should be exported. We will also provide cancelable events for RowExporting and ColumnExporting in which, if canceled, will prevent the row/column from exporting.

3.3. Globalization/Localization 

The exporter will be able to export grids/data that contains non Latin characters supported by Excel.

3.4. User Interface

There is no user interface for this feature.

3.5. API

### Options

|Name|Description|Type|Default value|Valid values|
|--|--|--|--|--|
| ExportFilteredOutRows  | Specifies whether filtered out rows should be exported | Boolean | false | true/false |
| ExportHiddenColumn  | Specifies whether hidden columns should be exported | Boolean  | false | true/false |

### Methods

|Name|Description|Return type|Parameters|
|--|--|--|--|
| Export | Exports the provided grid to excel | void | The file name, the IgxGrid component to be exported, and optionally an options parameter, specifying things like the author and the date created |
| Export | Exports the provided data to excel | void | The file name, the homogeneous JSON data, and optionally an options parameter, specifying things like the author and the date created |

### Events
|Name|Description|Cancelable|Event arguments|
|--|--|--|--|
| RowExporting | Raised when a grid row is being exported | True | The event arguments will have a cancel field and a reference to the row |
| HeaderRowExporting | Raised when a header row is being exported | True | The event arguments will have a cancel field and an array with the header captions that can be modified |
| ColumnExporting | Raised when a grid column is being exported | True | The event arguments will have a cancel field and a reference to the column |
