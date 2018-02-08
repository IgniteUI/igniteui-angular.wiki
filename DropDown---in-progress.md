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

* when opened, attempt to vertically align the currently selected menu item with the list item. The currently selected menu item is highlighted. 

On following B keypresses after reaching the last item that starts with a B, the selection loops back to the first
![](https://d2qgd7zjsyaf7z.cloudfront.net/4k/xt/9b/2z/xe/0h/bmzryk/project/assets/screen%20shot%202018-02-08%20at%2012.48.56.png?Expires=1518259796&Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9kMnFnZDd6anN5YWY3ei5jbG91ZGZyb250Lm5ldC80ay94dC85Yi8yei94ZS8waC9ibXpyeWsvKiIsIkNvbmRpdGlvbiI6eyJEYXRlTGVzc1RoYW4iOnsiQVdTOkVwb2NoVGltZSI6MTUxODI1OTc5Nn19fV19&Signature=jAQOAsFvtxaUQ99zZ3s78aHkJ-Es9-RQo4zJpnY7XMXXeSk0beGrpXvtC8rRjWEAVhIod56yRCstx3Jil9BGuua8yYLwimfTdV6LSrrLqlbeAs7YFpMO0ee-UzTv14R7sQY2YhgIIZsseqQZLF5afYzbU5qvQkuu4k~80pag4icqMJ4vHDD2d6D7EytO9HsdTd2Za6NDlgLwWbUCeR4xIPMwvIXCAHycQLzbo3WK7FE0jjfiEtV5Y6Gb3ILkB4fl41ZW9UuSNPFEs8TIJvtHb9znNXrSvyMgg3rAQoBwqcaayM-ROqm8xJb1Ghb47-MhWTPKBK8YlcOtgSDGWHZdhg__&Key-Pair-Id=APKAJE7FO3GJQZIY6SPQ)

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

