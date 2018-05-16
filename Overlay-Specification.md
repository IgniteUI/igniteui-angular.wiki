# Overlay Specification

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [ARIA support](#aria-support)
5. [Assumptions and Limitations](#assumptions-and-limitations)
6. [Test scenarios](#tests)
7. [References](#references)

## Revision History

| Version | User               | Date         | Notes                                     |
|--------:|--------------------|--------------|-------------------------------------------|
| 0.1     | Milko Venkov       | May 14, 2018 | Initial Draft                             |

## <a name='overview'>1. Overview</a>

### Objectives

The `igx-overlay` should be able to display and position provided html element above all other elements.

The `igx-overlay` should be able to handle specific mouse and keyboard interactions.

## <a name='user-stories'>2. User Stories</a>

#### As an end user, I want
* there is no end users stories as `igx-overlay` should be an Angular Action.
### Developer Stories

#### As a developer, I want to
* show a drop down at desired position above all other page elements
* show a date picker at desired position above all other page elements
* show a time picker at desired position above all other page elements
* show context menu at desired position above all other page elements
* show tool tip at desired position above all other page elements
* show dialog at desired position above all other page elements
* be notified, when mouse scroll happens
* be notified, when specific key was pressed
* force an element to show at specific positions (Top start, Top end, Bottom start, Bottom end and so on)
* force an element to show at specific position related to an anchor element (Top, Bottom, Left, Right and so on)
* force the overlay to be or not in modal state
* set some background color to the overlay

## <a name='functionality'>3. Functionality</a>

3.1. End User Experience

3.2. Developer Experience

Developers are able to show a html element at desired position.

3.3. API
### Properties

 `IgxOverlay`

   | Name            | Description                                       | Type                                |
   |-----------------|---------------------------------------------------|-------------------------------------|

### Methods

`IgxOverlay`

   | Name            | Description                | Parameters |
   |-----------------|----------------------------|------------|
### Events

`IgxOverlay`

   | Name        | Description                                                             | Cancelable | Parameters |
   |-------------|-------------------------------------------------------------------------|------------|------------|

## <a name='aria-support'>4. ARIA support</a>

## <a name='assumptions-and-limitations'>5. Assumptions and Limitations</a>

## <a name='tests'>6. Test Scenarios
### Automated

### Manual

## <a name='references'>7. References</a>
https://material.io/design/environment/elevation.html#elevation-in-material-design