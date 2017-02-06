## Overview
`igx-tab-bar` component is used to organize or switch between similar data sets. It should be wrapper component for `igx-tab-panel` and `igx-tab` that will represent respectively the container of the data and the interactable tab. 

	<igx-tab-bar alignment="bottom">
		<igx-tab-panel label="Tab 1">
    		<h1>Tab 1 Content</h1>
    		<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
    	</igx-tab-panel>
    	<igx-tab-panel label="Tab 2">
	    	<h1>Tab 2 Content</h1>
	    	<p>Lorem ipsum dolor sit amet...</p>
    	</igx-tab-panel>
	</igx-tab-bar>


## Objectives
`igx-tab-bar` should follow the mobile-first approach and should be suitable for hybrid applications. Its
`igx-tab-panel` should be associated with particular `igx-tab` and the tabbar should synchronize their states. The tabbar definition should be achieved by a minimum code.

## User Stories 
### Developer

As a developer I want to:

- add multiple (2-5) tabs/panels in the tabbar
- identify each Tab  with:

•	Label. Tab Bar  label should fit on a single line. If the text is longer than it wraps to a second line before it’s truncated
•	Icon 
•	Label and icon (label is one line only)

 

### End user
As a end user, I want to:

 - navigate between the Tabs upon tap/click gesture. 
 - customize the tab through one of the following ways:
  - by label
  - by icon
  - by both

- track the state of the tab/panel. Whether it is selected or updated
- be notified upon Tab updates with a badge component
- navigate between Tabs upon swipe gesture.