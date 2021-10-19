# Single Selection Combo Specification


### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Test Scenarios](#test-scenarios)
4. [Functionality](#functionality)
5. [ARIA support](#aria-support)
6. [Assumptions and Limitations](#assumptions-and-limitations)
7. [References](#references)

### Owned by
**PwnJS**

**Developer Name**

**Boris Penkov**

### Requires approval from
- [ ] Nikolay Alipiev | Date: 
- [ ] Stefan Ivanov | Date: 

### Signed off by
- [ ] Konstantin Dinev | Date: 
- [ ] Damyam Petev| Date: 

## Revision History

| Version | User             | Date           | Notes                                     |
|--------:|------------------|----------------|-------------------------------------------|
| 0.1     | Boris Penkov     | Oct 19, 2021   | Initial Draft                             |

## <a name='overview'>1. Overview</a>

### Objectives
The `igx-single-combo` is a modification of the `igx-combo` comBonent that allows single selection and have the appropriate UI and behavior for that. It inherits all the `igx-combo` API.

<a href="https://ibb.co/zbXcm0g"><img src="https://i.ibb.co/ZY68MgD/drombo.png" alt="Dropdown" border="0"></a>

Check `igxCombo` [spec](https://github.com/IgniteUI/igniteui-angular/wiki/IgxCombo-(Component)) for more.

The items below will only point the differences in the behavior, UI and API between the `igx-single-combo` and the `igx-combo`.

## <a name='user-stories'>2. User Stories</a>
 - only one input.
 - the input is editable.
 - typing in the input will filter the list.
 - list will be open not only on click in the input or the drop down button but also when we start typing and the list is closed.
 - on opening the text will be automatically selected, so that filtering can start again.
 - if not all the text is selected, then the list will be automatically filtered, according to the input value.
 - Enter will select the first matched item and will close the list, even though the item is not fully typed. No autosuggest will be implemented.
 - Clicking an item should also select an item and close the list.
 - Allow custom values will allow a value to be selected if only presented in the list. If not allowed, value will be cleared.
 - Navigating through the list items should automatically change input text. Value will be updated only on blur.
 - When there is selected item and list is closed not sure if on arrow down, the list should be opened or the values in the input should be changed with the next one from the list???