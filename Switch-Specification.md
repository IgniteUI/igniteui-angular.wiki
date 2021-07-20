### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [Test Scenarios](#test-scenarios)
5. [Accessibility](#accessibility)

### Owned by
**Team Name**: Phoenix

**Developer**: Zdravko Kolev

**Designer**: Stefan Ivanov

### Signed off by
- [ ] Product Owner: Radoslav Mirchev | Date: 
- [ ] Radoslav Karaivanov | Date: 

## Revision History

| Version | Users                              | Date              | Notes                                     |
|--------:|------------------------------------|-------------------|-------------------------------------------|
| 1       | Zdravko Kolev                      | Date  2  Feb 2017 | Initial Draft                             |
| 2       | Stefan Ivanov                      | Date  20 Jul 2021 | Update Template, Add stories and test scenarios, Complete API |



## <a name='overview'>1. Overview</a>

The `<igx-switch>` component is used to provide a capability for making a binary choice of a single settings option.

### Objectives
It is providing API for the most common use cases when it comes make a binary choice for a certain condition. *Switch* takes on common visual properties of the radio button.

### Acceptance criteria 

1. The switch component should have a toggle visual representation.
2. The switch component should have a clickable button.
3. The switch component should be identifiable via a property, like name.
4. The switch component should represent a unit of information, like value.
5. The switch component should provide a way to be disabled.
6. The switch component should provide a way to be a required field.
7. The switch component should have the ability to add a corresponding label (before or after).
8. The switch component should be interacted via mouse and/or keyboard.
9. The switch component should be accessible.
10. The switch component should emit an event when it gains focus.
11. The switch component should emit an event when it loses focus.
12. The switch component should emit an event when its checked status changes.
13. The switch component should be able to report validation errors in the context of web forms.

## <a name='user-stories'>2. User Stories</a>

**Developer stories:**

 - Story 1: As a developer, I want to be able to provide a way to display a binary choice - true or false.
 - Story 2: As a developer, I want to be able to name the switch, so that I can easily identify it when used with other selection controls of the same type.
 - Story 3: As a developer, I want to be able to set the value of the switch, so that I can associate a piece of information with it.
 - Story 4: As a developer, I want to be able to place content between the opening and closing brackets of the switch component, so that it can be used as a corresponding label.
 - Story 5: As a developer, I want to be able to specify the default state of the switch - checked or unchecked. 
 - Story 6: As a developer, I want to be able to disable the switch, so that the user cannot change its state.
 - Story 7: As a developer, I want to be able to use the switch in a form, so that the user can provide binary information with it.
 - Story 8: As a developer, I want to be able to position the label of the switch either before or after the control, so that it better suits the design.
 - Story 9: As a developer, I want to be able to programmatically click the switch, so that I can interact with it via means other than a computer mouse.
 - Story 10: As a developer, I want to be able to programmatically focus the switch, so that I can manually trigger the focus event.
 - Story 11: As a developer, I want to be able to programmatically blur the switch, so that I can manually trigger the blur event.
 - Story 12: As a developer, I want to be able to listen to blur, focus, and change events, so that I can better manage the state of the switch component.
 - Story 13: As a developer, I want to be able to check the validity of the switch, so that I can handle form errors and/or warnings.
 - Story 14: As a developer, I want to be able to set a custom validation message, so that the users can easily identify and fix form errors and/or warnings.
 - Story 15: As a developer, I want to be able to customize the appearance of the switch component, so that it better fits the design language of my application.

**End-user stories:**

 - Story 1: As an end-user, I want to be shown a visual representation of certain state changes.
 - Story 2: As an end-user, I want to be able to identify if a switch is disabled or not.
 - Story 3: As an end-user, I want to be able to identify if a switch is checked or not.
 - Story 4: As an end-user, I want to be able to identify the option I am selecting via label or some other visual aid.
 - Story 5: As an end-user, I want to be able to identify if my selection is valid.

## <a name='functionality'>3. Functionality</a>

3.1. End-User Experience 

The switch component displays a toggle changing the state of a single settings option. When selected, the switch thumb (a small circle) moves from left to right and changes the color of the control as well as its own. It comes with an optional corresponding label that can be position either before or after the selection control. The user can click on both the circle and the label to change the state of the switch.

3.2. Developer Experience 

Defining a switch:
```html
<igx-switch [(ngModel)]="user.subscribed">
  Subscribed
</igx-switch>
```

Using a switch in a form:
```html
<form (submit)="saveForm()">
    <div *ngFor="let item of order.items">
         <ig-switch [disabled]="order.completed || order.canceled"
             [checked]="order.completed"
             [(ngModel)]="item.completed">
             {{ item.description }}
         </ig-switch>
    </div>
</form>
```

3.3. API

### Properties

You should be able to configure the `igx-switch` by setting its properties: 

| Name | Description | Type | Default value | Reflected |
|--|--|--|--|--|
| `name` | set the name of the switch | string | - | - |
| `value` | set the value of the switch | string | - | - |
| `disabled` | toggle element accessibility state | boolean | - | `false` |
| `checked` | set initial state of the switch | boolean | - | `false` |
| `focused` | set/get whether the switch component is on focus | boolean | - | `false` |
| `disableRipple` | enables/disables the ripple effect | boolean | - | `false` |
| `labelPosition` | set/get the position of the label in the switch component | string | `after` | - |
| `required` | set/get whether the switch is required for validation | boolean | - | `false` |

### Events

The `igx-switch` should emit the following events:

| Name | Description | Type |
|--|--|--|
| `change` | triggered on toggle state change of the element | - |
| `focus` | triggered on focus of the element (focus in) | - |
| `blur` | triggered when focus is moved away from the element | - |

### Methods

The `igx-switch` exposes the following methods:

| Name | Description | Arguments |
|--|--|--|
| `toggle` | toggles the checked state of the switch | - |

## <a name='test-scenarios'>4. Test Scenarios</a>

**Automation**

* Scenario 1: Should change the switch checked state correctly.
* Scenario 2: Should change the switch disabled state correctly.
* Scenario 3: Should set the switch required option correctly.
* Scenario 4: Should position the switch label correctly.
* Scenario 5: Should set the switch validity correctly.
* Scenario 6: Should emit event when the switch checked state changes.
* Scenario 7: Should emit events when the switch gains or loses focus.

## <a name='accessibility'>5. Accessibility</a>

* `Roles`: 
 * role="checkbox". https://www.w3.org/TR/wai-aria-1.1/#checkbox
* `Attributes`: 
 * aria-checked="checked". https://www.w3.org/TR/wai-aria-1.1/#aria-checked
 * aria-disabled="disabled". https://www.w3.org/TR/wai-aria-1.1/#aria-disabled
 * aria-labelledby="labelId". https://www.w3.org/TR/wai-aria-1.1/#aria-labelledby