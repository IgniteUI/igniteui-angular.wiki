1. [Revision History](#revision-history)
2. [Objectives](#objectives)
3. [User Stories](#user-stories)
4. [Acceptance criteria](#acceptance-criteria)
5. [Functionality](#functionality)
6. [API](#api)
7. [Accessibility](#accessibility)
7. [Internationalization](#i18n)

- [ ] Konstantin Dinev | Date:
- [ ] Radoslav Mirchev | Date: 
- [ ] Simeon Simeonov | Date: 

## <a name='revision-history'>1. Revision History</a>

| Version   | User              | Date              | Notes                   |
| --------: | ----------------- | ----------------- | ----------------------- |
| 0.1       | Stanka Bozalieva  | Oct 5, 2018       | Initial draft           |
| 0.2       | Stefan Ivanov     | Oct 9, 2019       | Update - in progress    |

A carousel component is used to browse a collection of slides like galleries of images, cards, on-boarding tutorials or page-based interfaces. It can be used as a separate full – screen element or inside another component

## <a name='objectives'>2. Objectives</a>
`igx-carousel` can be used as standalone component in order to show a set of slides. It should be highly customizable, providing capabilities like `slide transitions and animations`, `hide\show navigation buttons`, `dynamically load images`, `i18n and accessibility support`.

## ## <a name='user-stories'>3. User Stories</a> 

### End user

As end user I would like to:
* Be able to navigate through a set of slides.
* Be able to navigate the slides via Next and Previous soft buttons.
* Be able to navigate the slides via the keyboard arrows.
* Be able to select and show a particular slide from the collection through pager/thumbs.
* Be able to interact with the slide so that it would open other relevant content.
* Have an indication about the current slide in the context of the collection.


### Developer

As a developer I want to:
* Be able to provide the slides to be displayed using ngFor directive. 

```html
<igx-carousel [interval]="interval" [pause]="pause" [loop]="loop">
     <igx-slide *ngFor="let slide of slides;" [active]="slide.active">
         <img [src]="slide.image">
     </igx-slide>
</igx-carousel>
```

Through pure markup

```html
<igx-carousel [interval]="interval" [pause]="pause" [loop]="loop">
    <igx-slide [active]="slide.active">
        <img [src]="...">
    </igx-slide>
    <igx-slide>
        <img [src]="...">
    </igx-slide>
</igx-carousel>
```

* I would like to have the ability to hook up on events emitted during certain state changes in the carousel and apply custom logic based on the events. 
* Navigation with Slide Indicators - As a citizen developer I want to add indicators to the carousel that support navigation, support the current status and progress ((in a bar for mobile devices)): 
 * Dots (Page indicators - iOS) within the carousel at the bottom; if a vertical or on the right/left 
 * Arrows outside the carousel; if a vertical or on the right/left  
 * Text , ex.g., 3 out of 15 (more than 7 dots) within the carousel at the bottom; if a vertical or on the right/left 
 * Progress Bar (more than 7 dots) 
 * Thumbnails
* Gestures - As a citizen developer I want to define gestures on a carousel/slider level (swipe to the left/right up/down) on touch devices.
* I want to be able to set a route to which the user will navigate upon tap/click. (href to a new view)
* I want to show multiple slides at the same time or to show no slide indicators and to define that by adjusting slide’s dimensions: 
 * Height ( % ) vertical direction 
 * Width ( % ) horizontal direction 
* I want to loop the carousel slides (false by default, not available in multiple slides shown) 
 * The First and the Last slide can go backward and forward 
 * If the loop is false: first slide can only go forward/ last slide can only go backwards 
* I want to choose if the carousel will be over scrollable or not (disables loop, bouncing animation).
* I want to choose if the carousel will auto play or not (false by default, not available in multiple slides shown) 
 * Auto-play is disabled on mobile and touch devices (hover doesn’t work) 
 * Pause on user interaction (click, tap on the slide or the indicators), unpause on mouse leave
 * Pause on Hover, unpause on mouse leave in 5seconds (default) 
* I want to be disable navigation of the carousel.
* I want to be able to set active slide.

## <a name='acceptance-criteria'>4. Acceptance criteria</a> 
1. Have carousel that shows image/set of images.
2. Have carousel that should navigation button and image indicators.
3. Have the ability to stop, pause or play the image transition.
4. Have the ability to change current active slide.

## <a name='functionality'>5. Functionality</a>
### End User Experience 
`igx-carousel` should always display initial image and navigation buttons or image indicators.
### Developer Experience
`igx-carousel` should provide properties, events and methods what will manage carousel configuration and behaviors.

### User Interface 
The end user interface consists of:
 
1. Navigation buttons

2. Slide indicators

3. Slides container

## <a name='api'>6. API</a>
### Options
* `loop` - Should the carousel wrap back to the first slide after it reaches the last. Defaults to `true`. 
* `pause` - Should the carousel stop playing on user interaction. Defaults to `true`.  
* `interval` - The amount of time in milliseconds between slides transition. 
* `navigation` - Controls should the carousel render the left/right navigation buttons. Defaults to `true`. 
* `total` - The number of slides the carousel currently has.  
* `current` - The index of the slide currently showing. 
* `isPlaying` - Returns whether the carousel is paused/playing. 
* `isDestroyed` - If the carousel is destroyed (`ngOnDestroy` was called).

### Events
* `onSlideChanged` - Emitted on slide change.
* `onSlideAdded` - Emitted when a slide is being added to the carousel.
* `onSlideRemoved` - Emitted whe a slide is being removed from the carousel.
* `onCarouselPaused` - Emitted when the carousel is pausing.
* `onCarouselPlaying` - Emitted when the carousel starts/resumes playing.

### Methods
* `play()` - Emits `onCarouselPlaying` event and starts the transition between slides.
* `stop()` - Emits `onCarouselPaused` event and stops the transition between slides.
* `prev()` - Switches to the previous slide. Emits `onSlideChanged` event.
* `next()` - Switches to the next slide. Emits `onSlideChanged` event.
* `add(slide: IgxSlide)` - Adds a slide to the carousel. Emits `onSlideAdded` event.
* `remove(slide: IgxSlide)` - Removes an existing slide from the carousel. Emits `onSlideRemoved` event.
* `get(index: Number)` - Returns the slide with the given index or null.
* `select(slide: IgxSlide, direction: Direction)` - Selects the slide and the direction to transition to. Emits `onSlideChanged` event.

## <a name='accessibility'>7. Accessibility</a>

### <a name='aria-support'>7.1 ARIA support</a>
* `Roles`: 
 * role="button" https://www.w3.org/TR/wai-aria/roles#button
 * role="list" https://www.w3.org/TR/wai-aria/roles#list
* `Attributes`: 
 * aria-label="carousel" https://www.w3.org/TR/wai-aria/states_and_properties#aria-label
 * aria-label="setAriaLabel(slide)" - slide based
 * aria-selected="slide.active" https://www.w3.org/TR/wai-aria/states_and_properties#aria-selected

### <a name='keyboard'>7.2 Keyboard navigation</a>


## <a name='i18n'>8. Internationalization</a>

### <a name='rtl-support'>7.1 RTL support</a>