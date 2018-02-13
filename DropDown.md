# DropDown

Allows the user to choose a single option from a list. The list itself can be anything.

> The dropdown element uses the Toggle box properties.

As an user I want to 
* **select a value** from a list.

* know the current **state** of the dropdown is active, disabled, readonly or in focus.

* have an **indicator** that points that I can select a value from a list.

* have a default selection already made.(empty one, a default one, or the first one in the list)

*  change the selected values indefinitely.

* have to access the dropdown using just keyboard.

* be able to choose values from the dropdown using **keyboard** and **loop selection**. 
e.g. Based on the alphabetical order of items a B keypress selects the first item that starts with a B.

On following B keypresses after reaching the last item that starts with a B, the selection loops back to the first

* when opened, attempt to vertically align the currently selected menu item with the list item. The currently selected menu item is highlighted. Positions:

![](https://d2qgd7zjsyaf7z.cloudfront.net/r7/k8/e6/rv/dn/pv/25r2tc/project/assets/screen%20shot%202018-02-08%20at%2012.50.41.png?Expires=1518259879&Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9kMnFnZDd6anN5YWY3ei5jbG91ZGZyb250Lm5ldC9yNy9rOC9lNi9ydi9kbi9wdi8yNXIydGMvKiIsIkNvbmRpdGlvbiI6eyJEYXRlTGVzc1RoYW4iOnsiQVdTOkVwb2NoVGltZSI6MTUxODI1OTg3OX19fV19&Signature=NjhvO~KVKYHcGJSegdUx7amw5rYcaaxcwdufUgHc-D3y~jOMlRjwzakE2Zcn8E2YCCidvXGj6yofT~xXlKgMsMqP9qOOFTsqSQixGY76KuF8Bd1GtqwetcUOvjSA04qxDAO~s1-5IBpsx8u-ByFx3OKZpgPAWAuUtKdCerha1kaS6~xRmnX-OYPnb1-EyE18YUyCfXNP3D~NvFijx-BpGbfzXRU5zSVJVHvYh8ks~wKrVYMqt~af0CffKckni0FN1DeLnFAvbi1Eeda~~74AdP0E-9EO6c-P-61Qg8~w13D8abRcYDbDRpa1uObx~4EWhzYNqNmVxNuReWgDYtx5Aw__&Key-Pair-Id=APKAJE7FO3GJQZIY6SPQ)

Dev.
## Keyboard Navigation

Down Arrow: Focus next option

Up Arrow: Focus previous option

Enter or Space: Select focused item

## Accessibility
https://www.w3.org/TR/wai-aria-1.1/#aria-selected
## Limitations
## API

The width is defined by the width of the target element.
The Hight of the element can be programatically set. Default : X

https://material-components-web.appspot.com/select.html
https://material.angular.io/components/select/overview
