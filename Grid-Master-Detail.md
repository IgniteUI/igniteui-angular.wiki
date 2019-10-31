# Grid Master Detail Specification 

### Contents

1. [Revision History](#revision-history)
2. [Overview](#overview)
3. [User Stories](#user-stories)
4. [Functionality](#functionality)
    1. [End User Experience](#end-user-experience)
    2. [Developer Experience](#developer-experience)
    3. [Globalization/Localization](#globalization)
    4. [User Interface](#user-interface)
    5. [Navigation](#navigation)
    6. [API](#api)
5. [ARIA support](#aria-support)
6. [Assumptions and Limitations](#assumptions-and-limitations)
7. [Test Scenarios](#test-scenarios)
8. [References](#references)

## <a name='revision-history'>1. Revision History</a>

| Version   | User            | Date              | Notes                   |
| --------: | --------------- | ----------------- | ----------------------- |
| 0.1       | Stefan Ivanov   | November 01, 2019 | Initial draft           |

- [ ] Radoslav Karaivanov | Date:
- [ ] Stamen Stoychev | Date:
- [ ] Konstantin Dinev | Date:

## <a name='overview'>2. Overview</a>

Provide functionality in the igxGrid that would allow each of its recordс to act as a master, which upon expanding will show a details template with arbitrary content.

## <a name='user-stories'>3. User Stories</a>

## **As a developer...**

**1. I expect that Master Detail functionality works along all other grid features**

**2. I expect that an icon indicator is rendered for each row allowing it to be expanded/collapsed**

**3. I expect that I can provide an arbitrary layout within the details template**

**4. I expect that I can expand/collapse certain rows programmatically**

**5. I expect that the expansion state is persisted**

## **As an end user**

**1. I want to be able to expand a row to show its details layout**

**2. I want to be able to collapse a row to hide its details layout**

**3. I want to be able to select and focus elements from the details layout**

**4. I want to be able to navigate between the elements from the details layout with the keyboard**

**5. I want to be able to see the items I have expanded before, the next time I look at the grid**


### Acceptance criteria 

1. The details are template that can render any layout desired
2. Details are displayed after the master (grid row) is "expanded"
3. Child grid states are preserved during scrolling

## <a name='functionality'>4. Functionality</a>

### <a name='end-user-experience'>4.1. End User Experience</a>

![](https://i.ibb.co/6gpmScT/Master-Detail-Group-By.png)

### <a name='developer-experience'>4.2. Developer Experience</a>


### <a name='globalization'>4.3. Globalization/Localization</a>


### <a name='user-interface'>4.4. User Interface</a>


### <a name='navigation'>4.5. Navigation</a>


### <a name='api'>4.6. API</a>


## <a name='aria-support'>5. ARIA Support</a>

> **Specify only if applicable**

## <a name='assumptions-and-limitations'>6. Assumptions and Limitations</a>
|Assumptions | Limitation Notes|
|--|--|
|  |  |

## <a name='test-scenarios'>7. Test scenarios</a>
### Basic:
* 	Should

### Virtualization:
* 	Should 

### Keyboard navigation:

#### Automation:
* 	Should 

#### Manual:
* Test if 

### Feature Integration

## <a name='references'>8. References</a>
> **Specify all referenced external sources**
