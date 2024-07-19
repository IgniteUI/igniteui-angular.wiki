# Filter state model specification [Draft]

- [Filter state model specification \[Draft\]](#filter-state-model-specification-draft)
  - [Description](#description)
  - [Acceptance criteria](#acceptance-criteria)
  - [Existing model(s) and proposed changes](#existing-models-and-proposed-changes)
    - [Types](#types)
      - [Filter logic](#filter-logic)
      - [Filter operation](#filter-operation)
      - [Filter expression](#filter-expression)
      - [FilteringExpressionsTree](#filteringexpressionstree)
    - [Examples](#examples)
      - [Basic serialization](#basic-serialization)
      - [Serialization with additional filter tree](#serialization-with-additional-filter-tree)

## Description

This document outlines a generalized model for representing the filtering state of components that offer such functionality.

## Acceptance criteria

- The model can be serialized/deserialized in JSON format, making it easily transferable between client and server.
- The serialized model contains sufficient information about its state to construct data queries based on that state.
- Consumers (components/services) can restore the exact state of the model from its serialized representation.
- Additional APIs are documented and exposed, allowing backend interpretation as state that should be transformed into additional data sub-queries or relational joins, depending on the type of data persistence service available.

> [!NOTE]
> The following points apply only to data grids

- Data grids can "hydrate" any filtering logic callbacks based on the serialized state (declarative filtering).
- Implement the above points with minimal breaking changes to the existing API.

> [!WARNING]
> This document does not cover additional functionality such as builders/transformers that can construct data queries based on the model state (serialized or not).

## Existing model(s) and proposed changes

The model should reuse as much of the existing API and types available in the package, and used by the data grids and the query builder, as possible. While additional changes will probably be required, they should be scoped to be non-breaking if possible. It is better to wrap and expose new APIs and then deprecate the obsolete ones, rather than break them outright.

> [!NOTE]
> What follows is an "annotated" overview of the types and the proposed changes to the API.

### Types

#### Filter logic

```ts
enum FilteringLogic {
  And,
  Or,
}
```

Represents how a data record should resolve against the tree operands

- AND - the data record must fulfil all conditions
- OR - the data record must fulfil at least one condition

No changes from the current implementation.

---

#### Filter operation

```ts
type FilterOperation = (value: any, searchVal?: any, ignoreCase?: boolean) => boolean

interface IFilteringOperation {
  name: string
  isUnary: boolean
  iconName: string
  hidden?: boolean
  logic: FilterOperation
}
```

The main use of this mishmash of an interface is client-side filtering. The main consumer is of course the data grid
being evident in the additional intrinsic UI state embedded in the model.

This is a proposal for a more generic object that can represent an state for both client/server operations and without
major breaking changes:

```diff
+interface BaseFilterOperation {
-interface IFilteringOperation {
  name: string
  isUnary: boolean
+ logic?: FilterOperation
- iconName: string
- hidden?: boolean
- logic: FilterOperation
}
```

Data grids can still keep the old interface which will be an extension over the proposed one.

---

#### Filter expression

```diff
interface IFilteringExpression {
  field: string
  condition: IFilteringOperation
- searchVal?: any
+ searchVal: string | number | FilteringExpressionTree
  ignoreCase?: boolean
}
```

---

#### FilteringExpressionTree

```diff
class FilteringExpressionTree {
  logic: FilteringLogic 
+ entity?: string
+ returnFields?: string[]
  operands: Array<Operand | FilteringExpressionTree>
}
```

### Examples

#### Basic serialization

```ts
JSON.stringify(
  createFilteringTree(FilteringLogic.Or, 'records')
    .add({ field: 'id', conditionName: '>', searchVal: 1 })
    .add({ field: 'id', conditionName: '<', searchVal: 5 })
)
```

would be transferred as:

```json
{
  "logic": 1,
  "entity": "records",
  "operands": [
    {
      "field": "id",
      "conditionName": ">",
      "searchVal": 1
    },
    {
      "field": "id",
      "conditionName": "<",
      "searchVal": 5
    }
  ]
}
```

which would be used to build the following SQL query on a server for example:

```sql
SELECT * FROM `records` WHERE `id` > ? OR `id` < ? [ 1, 5 ]
```

#### Serialization with additional filter tree

```ts
const state = createFilteringTree(FilteringLogic.Or)
  .add({ field: 'id', condition: 'equals', searchVal: 1 })
  .add({ field: 'id', condition: 'equals', searchVal: 3 })
  .addTree(
    createFilteringTree()
      .add({ field: 'foo', condition: 'equals', searchVal: 1 })
      .add({ field: 'bar', condition: 'equals', searchVal: 1 })
  )
JSON.stringify(state)
```

would amount to:

```json
{
  "logic": 1,
  "entity": "",
  "operands": [
    {
      "field": "id",
      "condition": "equals",
      "searchVal": 1
    },
    {
      "field": "id",
      "condition": "equals",
      "searchVal": 3
    },
    {
      "logic": 0,
      "entity": "",
      "operands": [
        {
          "field": "foo",
          "condition": "equals",
          "searchVal": 1
        },
        {
          "field": "bar",
          "condition": "equals",
          "searchVal": 1
        }
      ]
    }
  ]
}
```
