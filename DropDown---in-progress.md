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
![](https://d2qgd7zjsyaf7z.cloudfront.net/bq/j2/d4/93/yg/47/ztf7cg/project/assets/screen%20shot%202018-02-08%20at%2010.41.16.png?Expires=1518252169&Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9kMnFnZDd6anN5YWY3ei5jbG91ZGZyb250Lm5ldC9icS9qMi9kNC85My95Zy80Ny96dGY3Y2cvKiIsIkNvbmRpdGlvbiI6eyJEYXRlTGVzc1RoYW4iOnsiQVdTOkVwb2NoVGltZSI6MTUxODI1MjE2OX19fV19&Signature=JEP1jV8C7aArdxN9GzIVRqK3pgXbF8wWnHo0pwaNQ3Dt7Vqc81GbacMYL~d4EpNyKJXvHtvo9OgumK7qUzSehYHcUjcXbwh2xCwshshNPd5~wySFYnlVvX-eNzpDYM683pi3ahrk~W2Cza39Jqrv-bCGwwFaiGuxezM~i7i2z2FlE2DtEm~26MnipvjpMkfckb7oUtspR8zjTHRMLXHBwf4wGNAWgUSk-OuG3hbpaGQ-QjcaZ-NpkkE4CG0KpyK5qvAh2Gw4SERH43OWZk1oqEe6JrID4m5jOzvLUzDLNH~G6WnFEBFsdkQCA~1lBlX5yqXiowyxumaks1Peq3q4RQ__&Key-Pair-Id=APKAJE7FO3GJQZIY6SPQ)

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


