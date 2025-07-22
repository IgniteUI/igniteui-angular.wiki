1. [Revision History](#revision-history)
2. [Objectives](#objectives)
3. [User Stories](#user-stories)
4. [Acceptance criteria](#acceptance-criteria)
5. [Functionality](#functionality)
6. [API](#api)
7. [Accessibility](#accessibility)
8. [Internationalization](#i18n)
9. [Test plan](#test-plan)

- [ ] Konstantin Dinev | Date:
- [x] Radoslav Mirchev | Date: Feb 17, 2021
- [ ] Simeon Simeonov | Date: 

## <a name='revision-history'>1. Revision History</a>

| Version   | User              | Date               | Notes                                        |
| --------: | ----------------- | ------------------ | -------------------------------------------- |
| 0.1       | Stanka Bozalieva  | Oct 5, 2018        | Initial draft                                |
| 0.2       | Stefan Ivanov     | Oct 9, 2019        | Update - in progress                         |
| 1.0       | Zdravko Kolev     | Nov 7, 2019        | Add Test plan                                |
| 2.0       | Zdravko Kolev     | Feb 1, 2021        | Update Accessibility section                 |
| 3.0       | Riva Ivanova      | Nov 19, 2024       | Update Option, Events, Keyboard navigation   |
| 4.0       | Riva Ivanova      | Jul 22, 2025       | Add `select` method with index overload      |


A carousel component is used to browse a collection of slides like galleries of images, cards, on-boarding tutorials or page-based interfaces. It can be used as a separate full – screen element or inside another component

## <a name='objectives'>2. Objectives</a>
`igx-carousel` can be used as standalone component in order to show a set of slides. It should be highly customizable, providing capabilities like `slide transitions and animations`, `hide\show navigation buttons`, `dynamically load images`, `i18n and accessibility support`.

## <a name='user-stories'>3. User Stories</a> 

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

* Be able to provide the slides to be displayed through pure markup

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

* I expect to have buttons for moving to the Next/Previous slide.
* I expect to have templatable indicators that support precise navigation, show the current status/active slide and progress. Such a template can be created for gots (Page indicators - iOS), a small thumb for every slide, or another custom layout.
* I want to create slide templates that can trigger an action that would take the user to a news article for example
* I want to be able a threshold for the number of slides (5 by default) within which navigation indicators are shown e.g. dots 
* The indication area is to be replaced with informative text, e.g. “3 of 6”, when there would be more than the max number of navigable slides.
* I want to utilize touch gestures on the carousel such as:
  - Flick left or right to change the active slide
  - Pan left/right to peek to the next/previous slide without changing the active slide unless panning beyond a certain threshold and lifting your finger
* I want to show more than one slide at a time (similar to coverflow on MacOS)
![](https://i.stack.imgur.com/4OREd.png)
* I want to be disable navigation of the carousel which would hide dots/thumbnail indicators and navigation buttons but also disables all gestures and interactions for the carousel
* Height ( % ) vertical direction
* Width ( % ) horizontal direction
* I want to be able to make the carousel slides loop (false by default allowing the first slide can only go forward/ last slide can only go backwards)
* I want to configure the carousel to auto-play on every 3 seconds or another arbitrary amount of time (auto-play is disabled by default)
  - On touch devices auto-play pauses when a long press is performed on the current slide
  - On desktop devices auto-play pauses on mouse enter on the carousel and un-pauses on mouse leave after a 2 second timeout or another arbitrary amount of time
* I want to be able to set active slide shown by default when the page loads
* I want to set the active slide programmatically
* I expect to have default slide in and slide out animations for a slide that are applied when transition occurs. I also need to be able to tweak or override them.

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
* `indicators` -  Controls whether the carousel should render the indicators. Defaults to `true`. 
* `vertical` -  Controls whether the carousel has vertical alignment. Defaults to `false`. 
* `total` - The number of slides the carousel currently has.  
* `current` - The index of the slide currently showing. 
* `isPlaying` - Returns whether the carousel is paused/playing. 
* `isDestroyed` - If the carousel is destroyed (`ngOnDestroy` was called).
* `maximumIndicatorsCount` - Controls the maximum indexes that can be shown. Default value is `10`.
* `indicatorsOrientation` - Gets/sets the display mode of carousel indicators. Type `CarouselIndicatorsOrientation`. It can be `start` or `end`. Default value is `end`.
* `animationType` - Gets/sets the animation type of carousel. Type `CarouselAnimationType`. Default value is `slide`.

### Events
* `slideChanged` - Emitted on slide change.
* `slideAdded` - Emitted when a slide is being added to the carousel.
* `slideRemoved` - Emitted whe a slide is being removed from the carousel.
* `carouselPaused` - Emitted when the carousel is pausing.
* `carouselPlaying` - Emitted when the carousel starts/resumes playing.

### Methods
* `play()` - Emits `carouselPlaying` event and starts the transition between slides.
* `stop()` - Emits `carouselPaused` event and stops the transition between slides.
* `prev()` - Switches to the previous slide. Emits `slideChanged` event.
* `next()` - Switches to the next slide. Emits `slideChanged` event.
* `add(slide: IgxSlide)` - Adds a slide to the carousel. Emits `slideAdded` event.
* `remove(slide: IgxSlide)` - Removes an existing slide from the carousel. Emits `slideRemoved` event.
* `get(index: number)` - Returns the slide with the given index or null.
* `select(slide: IgxSlide, direction?: Direction)` - Switches to the passed-in slide with a given direction. Emits `slideChanged` event.
* `select(index: number, direction?: Direction)` - Switches to slide by index with a given direction. Emits `slideChanged` event.

## <a name='accessibility'>7. Accessibility</a>
### WAI-ARIA Roles, States, and Properties
 * The Carousel base element role is [`region`](https://www.w3.org/TR/wai-aria-1.1/#region) - section containing content that is relevant to specific purpose and users will likely want to be able to navigate easily.
 * Carousel indicators are with role [`tab`](https://www.w3.org/TR/wai-aria-1.1/#tab) -  grouping label providing a mechanism for selecting the tab content that is to be rendered to the user
 * The element that serves as the container for the set of tabs (carousel indicators) role is set to [`tablist`](https://www.w3.org/TR/wai-aria-1.1/#tab).
 * Each slide element is set with role [`tabpanel`](https://www.w3.org/TR/wai-aria-1.1/#tabpanel).
 * The element that serves as the container for the set of igx-slides is set with [aria-live](https://www.w3.org/TR/wai-aria-1.1/#aria-live)="polite". Both options are
   - `off`: if the carousel is automatically rotating.
   - `polite`: if the carousel is NOT automatically rotating.

### <a name='aria-support'>7.1 ARIA support</a>
#### **Carousel component**
##### `Roles`: 
 * [role="region"](https://www.w3.org/TR/wai-aria-1.1/#region)
 * [role="button"](https://www.w3.org/TR/wai-aria/roles#button)
 * [role="tablist"](https://www.w3.org/TR/wai-aria-1.1/#tablist)
 * [role="tab"](https://www.w3.org/TR/wai-aria-1.1/#tab)
##### `Attributes`:   
 * [aria-roledescription](https://www.w3.org/TR/wai-aria-1.1/#aria-roledescription)='carousel'
 * [aria-selected](https://www.w3.org/TR/wai-aria/states_and_properties#aria-selected)="slide.active" 
 * [aria-controls](https://www.w3.org/TR/wai-aria-1.1/#aria-controls)="'panel-' + slide.index" 
 * [aria-live](https://www.w3.org/TR/wai-aria-1.1/#aria-live)="!interval || stoppedByInteraction ? 'polite' : 'off'" 
 * [aria-label](https://www.w3.org/TR/wai-aria/states_and_properties#aria-label)="carousel" 
 * aria-label="setAriaLabel(slide)" - slide based
 * aria-label (buttons)
   - aria-label="resourceStrings.igx_carousel_previous_slide" (keydown.enter)="prev()"
   - aria-label="resourceStrings.igx_carousel_next_slide" (keydown.enter)="next()"

#### **Slide component**
##### `Roles`: 
 * attr.role=["tabpanel"](https://www.w3.org/TR/wai-aria-1.1/#tabpanel) -  container for the resources associated with a tab, where each tab is contained in a tablist.
##### `Attributes`:
 * id="panel-${this.index}"
 * aria-labelledby="tab-${this.index}-${this.total}"
 * aria-selected="active" active slide - class.igx-slide--current
### <a name='keyboard'>7.2 Keyboard navigation</a>

 * Navigation buttons

| Key                               | Result                                |
| --------------------------------- | ------------------------------------- |
| <kbd>Space</kbd>/<kbd>Enter</kbd> | Navigates to the next/previous slide. |

 * Indicators

| Key                    | Result                                                                      |
| ---------------------- | --------------------------------------------------------------------------- |
| <kbd>Arrow Right</kbd> | Navigates to the next indicator and sets the active slide to its index.     |
| <kbd>Arrow Left</kbd>  | Navigates to the previous indicator and sets the active slide to its index. |
| <kbd>Home</kbd>        | Navigates to the first indicator and sets the the first slide to active.    |
| <kbd>End</kbd>         | Navigates to the last indicator and sets the the last slide to active.      |

## <a name='i18n'>8. Internationalization</a>

### <a name='rtl-support'>8.1 RTL support</a>

 * Indicators

| Key                    | Result                                                                      |
| ---------------------- | --------------------------------------------------------------------------- |
| <kbd>Arrow Right</kbd> | Navigates to the previous indicator and sets the active slide to its index. |
| <kbd>Arrow Left</kbd>  | Navigates to the next indicator and sets the active slide to its index.     |
| <kbd>Home</kbd>        | Navigates to the lest indicator and sets the the first slide to active.     |
| <kbd>End</kbd>         | Navigates to the first indicator and sets the the last slide to active.     |

### <a name='rtl-support'>8.2 Localizable strings</a>
The informative text for the indication area that reads e.g. "3 of 6" should have a localizable string for the "of" text.

## <a name='test-plan'>9. Test plan</a>

### Automation

#### Base tests

1.	Test first slide active state on initial loading. The slide should be focused on the initial load of the carousel.
2.	If a slide element is set as [active]=”true”, it should be with the active state on initial load of the carousel
3.	Test input [navigation]. When it set to false the arrow buttons should be hidden. When [navigation] is set to “true” the arrow buttons should be visible.
4.	Test input [keyboardSupport]. When it’s set to “false” you cannot change slides with arrow keys.
5.	Test slides changing with keyboard actions <kbd>arrowLeft</kbd>, <kbd>arrowRight</kbd>, <kbd>home</kbd> and <kbd>end</kbd> keys. Event `slideChanged` should be fired.
6.	Test slides changing with `indicators`. Event `onSlideChanged` should be fired.
7.	Test slides changing with navigation keys (ui buttons). Event `slideChanged` should be fired.
8.	Test input [loop]. Test navigation from the first and last slide.
9.	Test input [maximumIndicatorsCount]. The indicators should be visible only when the slides count is less than the [maximumIndicatorsCount]. Test showing of indicators labels.
10.	Test input [indicatorsOrientation]. When it is set to top/bottom the indicators should be previewed on top/bottom location of the slide.
11.	Test setting of [indicatorTemplate].
12.	Test that when slides collection is change and a slide is added/removed the Carousel slides collection should be changed and events `slideAdded` and `slideRemoved` should be fired.
13.	Test that when all slides are removed the `navigation buttons` and `indicators` won’t be shown.
14.	Test inputs [interval] and [pause].
15.	Test setting of [animationType] (no visual testing)
16.	Test that when [interval] is set and hover carousel the playing should be paused and then started on mouse unhover. Events `carouselPaused` and `carouselPlaying` should be fired.

#### API
1.	Test methods `select()`, `next()` and `prev()`
2.	Test methods `total()`, `get()` and `current()`
3.	Test methods `add()` and `remove()`. The slides should be added/removed in the carousel.
4.	Test methods `play()`, `stop()` and `isPlaying()`


### Manual

1. Visually verify that `fadeIn` animation is applied as `enterAnimation` for `fade` CarouselAnimationType
2. Visually verify that `slide` animation is applied as `enterAnimation` for slide CarouselAnimationType, and `slide` for `leaveAnimation`
