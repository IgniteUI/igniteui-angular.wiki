## TOC
- [Revision history](#revision-history)
- [Overview](#overview)
    - [Objectives](#objectives)
- [User Stories](#user-stories)
    - [Developer](#developer)
- [API](#api)
- [ARIA Support](#aria-support)
- [Test Scenarios](#test-scenarios)
    - [Automation](#automation)
    - [Manual](#manual)


## Revision history

| Version   | User                | Date         | Notes         |
| --------: | ------------------- | ------------ | ------------- |
| 0.1       | Zdravko Kolev       |              | Initial implementation of test scenarios  |

## Overview

igxCalendar component - Angular native calendar that lets users to select a date value in variety of different ways. Users can select a single date, multiple dates or pick a range of dates.

## Objectives
Provide Ignite UI for Angular igx-calendar component that supports the following features:
- display date information
- select a single date
- select multiple dates
- pick a range of dates
- provide localization capabilities
- provide date formatting capabilities
- format views 
- provide keyboard navigation

## User Stories

### Developer Stories
> Story 1: As a citizen developer, I want to
> Story 1: As a citizen developer, I want to
> Story 1: As a citizen developer, I want to

### End-user Stories
> Story 1: As an end user, I want the calendar to be responsive, so that I can get calendar layout on:
- desktop environment
- tablet-size touch environment
- phone-size touch environment

> Story 2: As an end user, I want the calendar to be touch-friendly so that I can select and navigate to different dates and montsh on touch-only environment.

> Story 3: As an end user, I want the capability to select range of dates in order to define a multi-day selection.

> Story 4: As an end user, I want the calendar to have templating capabilities.

<!-- app.component.html-->
<igx-calendar>
    <!-- Modify the header to display the month (in titlecase), day and weekday -->
    <ng-template igxCalendarHeader let-parts>
        {{ parts.month.combined | titlecase }} {{parts.day.combined }} {{ parts.weekday.combined }}
    </ng-template>
    <ng-template igxCalendarSubheader let-parts>
        <span class="date__el" (click)="parts.monthView()">{{ parts.month.combined }}</span>
        <span class="date__el" (click)="parts.yearView()">{{ parts.year.combined }}</span>
    </ng-template>
</igx-calendar>

> Story 5: As an end user, I want the calendar to control the locale used for formatting and displaying the dates in the calendar.

> Story 6: As an end user, I want the calendar to controls the date-time components in formatted output.

> Story 7: As an end user, I want the calendar to have different calendar views.

> Story 8: As an end user, I want the calendar to have "disabled" dates, e.g. past-dates, single dates, holidays.


### Integration scenarios

## API

## ARIA support

## Scenarios not covered

## Test Scenarios

### Automation

### Manual