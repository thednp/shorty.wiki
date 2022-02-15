## Attributes (src/attr)

### getAttribute
Shortie for the `HTMLElement.getAttribute()` method.

* **Syntax**: `getAttribute(element, attribute)`
* **Kind**: global function  
* **Returns**: `string` | `null`

| Param | Type | Description |
| --- | --- | --- |
| element | `HTMLElement` \| `Element` | target element |
| attribute | `string` | attribute name |


### getAttributeNS
Shortie for the `HTMLElement.getAttributeNS()` method.

* **Syntax**: `getAttributeNS(namespace, element, attribute)`
* **Kind**: global function  
* **Returns**: `string` | `null`

| Param | Type | Description |
| --- | --- | --- |
| namespace | `string` | attribute namespace |
| element | `HTMLElement` \| `Element` | target element |
| attribute | `string` | attribute name |


### hasAttribute
Shortie for the `HTMLElement.hasAttribute()` method.

* **Kind**: global function  
* **Syntax**: `hasAttribute(element, attribute)`
* **Returns**: `boolean`

| Param | Type | Description |
| --- | --- | --- |
| element | `HTMLElement` \| `Element` | target element |
| attribute | `string` | attribute name |


### hasAttributeNS
Shortie for the `HTMLElement.hasAttributeNS()` method.

**Kind**: global function  
* **Syntax**: `hasAttributeNS(namespace, element, attribute)`
* **Returns**: `boolean`

| Param | Type | Description |
| --- | --- | --- |
| namespace | `string` | attribute namespace |
| element | `HTMLElement` \| `Element` | target element |
| attribute | `string` | attribute name |

### removeAttribute
Shortie for `HTMLElement.removeAttribute()` method.

* **Kind**: global function  
* **Syntax**: `removeAttribute(element, attribute)`
* **Returns**: `void`

| Param | Type | Description |
| --- | --- | --- |
| element | `HTMLElement` \| `Element` | target element |
| attribute | `string` | attribute name |


### removeAttributeNS
Shortie for `HTMLElement.removeAttributeNS()` method.

* **Kind**: global function  
* **Syntax**: `removeAttributeNS(namespace, element, attribute)`
* **Returns**: `void`

| Param | Type | Description |
| --- | --- | --- |
| namespace | `string` | attribute namespace |
| element | `HTMLElement` \| `Element` | target element |
| attribute | `string` | attribute name |


### setAttribute
Shortie for `HTMLElement.setAttribute()` method.

* **Kind**: global function  
* **Syntax**: `setAttribute(element, attribute, value)`
* **Returns**: `void`

| Param | Type | Description |
| --- | --- | --- |
| element | `HTMLElement` \| `Element` | target element |
| attribute | `string` | attribute name |
| value | `string` | attribute value |


### setAttributeNS
Shortie for `SVGElement.setAttributeNS()` method.

* **Kind**: global function  
* **Syntax**: `setAttributeNS(namespace, element, attribute, value)`
* **Returns**: `void`

| Param | Type | Description |
| --- | --- | --- |
| namespace | `string` | attribute namespace |
| element | `HTMLElement` \| `Element` | target element |
| att | `string` | attribute name |
| value | `string` | attribute value |


## Blocks (src/blocks)

### documentBody
A global namespace for `document.body` or the `HTMLBodyElement`.
* **Kind**: global constant  


### documentElement
A global namespace for `document.documentElement` or the `HTMLHtmlElement`.
* **Kind**: global constant  


### documentHead
A global namespace for `document.head` or the `HTMLHeadElement`.
* **Kind**: global constant  


## Boolean (src/boolean)


### isApple
A global `boolean` for Apple browsers.
* **Kind**: global constant


### isFirefox
A global `boolean` for Gecko browsers. When writing this file, Gecko was not supporting `userAgentData`.
* **Kind**: global constant  


### isMobile
A global `boolean` for mobile detection.
* **Kind**: global constant  

### support3DTransform
A global `boolean` for CSS3 3D transform support.
* **Kind**: global constant  


### supportAnimation
A global `boolean` for CSS3 animation support.
* **Kind**: global constant  


### supportPassive
A global `boolean` for passive events support, in general event options are not suited for scroll prevention.
* **Kind**: global constant  
* **See**: https://github.com/WICG/EventListenerOptions/blob/gh-pages/explainer.md#feature-detection  


### supportTouch
A global `boolean` for touch events support.
* **Kind**: global constant  


### supportTransform
A global `boolean` for CSS3 transform support.
* **Kind**: global constant  

### supportTransition
A global `boolean` for CSS3 transition support.
* **Kind**: global constant  

## Class (src/class)


### addClass
Add class name to `HTMLElement.classList`.

* **Kind**: global function
* **Syntax**: `addClass(element, className)`
* **Returns**: `void`  

| Param | Type | Description |
| --- | --- | --- |
| element | `HTMLElement` \| `Element` | target element |
| className | `string` | the `className` to add |


### hasClass
Check class in `HTMLElement.classList`.

* **Kind**: global function
* **Syntax**: `hasClass(element, className)`
* **Returns**: `boolean` - the query result

| Param | Type | Description |
| --- | --- | --- |
| element | `HTMLElement` \| `Element` | target element |
| className | `string` | the `className` to check |


### removeClass
Remove class from `HTMLElement.classList`.

* **Kind**: global function
* **Syntax**: `removeClass(element, className)`
* **Returns**: `void`  

| Param | Type | Description |
| --- | --- | --- |
| element | `HTMLElement` \| `Element` | target element |
| className | `string` | the `className` to remove |

## Event (src/event)


### on
Add event listener to an eligible event target.

* **Kind**: global function
* **Syntax**: `on(element, eventName, listener, options)`
* **Returns**: `void`  

| Param | Type | Description |
| --- | --- | --- |
| element | `HTMLElement` \| `Element` \| `Document` \| `Window` | target element |
| eventName | `string` | the name of the event |
| listener | `EventListener` | the event listener |
| options | `AddEventListenerOptions` | `boolean` | event listener options |


### off
Remove event listener from event target.

* **Kind**: global function
* **Syntax**: `off(element, eventName, listener, options)`
* **Returns**: `void`  

| Param | Type | Description |
| --- | --- | --- |
| element | `HTMLElement` \| `Element` \| `Document` \| `Window` | target element |
| eventName | `string` | the name of the event |
| listener | `EventListener` | the event listener |
| options | `AddEventListenerOptions` | `boolean` | event listener options |

### one
Add an event listener to an eligible target and remove it once the listener is called.

* **Kind**: global function
* **Syntax**: `one(element, eventName, listener, options)`
* **Returns**: `void`  

| Param | Type | Description |
| --- | --- | --- |
| element | `HTMLElement` \| `Element` \| `Document` \| `Window` | the target element or node |
| eventName | `string` | the name of the event |
| listener | `EventListener` | the event listener |
| options | `AddEventListenerOptions` | `boolean` | event listener options |


## get (src/get)

### getBoundingClientRect
Returns the bounding client rect of a target `HTMLElement`.

* **Kind**: global function  
* **Syntax**: `getBoundingClientRect(element, includeScale)`
* **Returns**: `object` containing `{ width, height, top, right, bottom, left, x, y}` properties as numbers  
* **See**: https://github.com/floating-ui/floating-ui  

| Param | Type | Description |
| --- | --- | --- |
| element | `HTMLElement` \| `Element` | the target element |
| includeScale | `boolean` | when *true*, the target scale is also computed |


### getDocument
Returns the `Document` or the `#document` element. When *node* parameter is provided, it will return the parent document of that particular node.

* **Kind**: global function  
* **Syntax**: `getDocument(node)`
* **Returns**: `Document`
* **See**: https://github.com/floating-ui/floating-ui  

| Param | Type | Description |
| --- | --- | --- |
| node | `Node` \| `HTMLElement` \| `Element` | the target element or node |


### getDocumentBody
Returns the `document.body` or the `<body>` element. When *node* parameter is provided, it will return the parent body of that particular node.

* **Kind**: global function  
* **Syntax**: `getDocumentBody(node)`
* **Returns**: `HTMLBodyElement`  
* **See**: https://github.com/floating-ui/floating-ui  

| Param | Type | Description |
| --- | --- | --- |
| node | `Node` \| `HTMLElement` \| `Element` | the target element or node |


### getDocumentElement
Returns the `document.documentElement` or the `<html>` element. When *node* parameter is provided, it will return the parent `<html>` of that particular node.

* **Kind**: global function  
* **Syntax**: `getDocumentElement(node)`
* **Returns**: `HTMLHtmlElement`  
* **See**: https://github.com/floating-ui/floating-ui  

| Param | Type | Description |
| --- | --- | --- |
| node | `Node` \| `HTMLElement` \| `Element` | the target element or node |


### getDocumentHead
Returns the `document.head` or the `<head>` element. When *node* parameter is provided, it will return the `<head>` element of the parent `Document` which contains that particular node.

* **Kind**: global function  
* **Syntax**: `getDocumentHead(node)`
* **Returns**: `HTMLHeadElement`  
* **See**: https://github.com/floating-ui/floating-ui  


### getElementAnimationDelay
Utility to get the computed `animationDelay` from a target element in miliseconds. There is also a version of this utility for legacy browsers.

* **Kind**: global function  
* **Syntax**: `getElementAnimationDelay(element)`
* **Returns**: `number` - the delay value in miliseconds

| Param | Type | Description |
| --- | --- | --- |
| element | `HTMLElement` \| `Element` | the target element |


### getElementAnimationDuration
Utility to get the computed `animationDuration` from a target element in miliseconds. There is also a version of this utility for legacy browsers.

* **Kind**: global function  
* **Syntax**: `getElementAnimationDuration(element)`
* **Returns**: `number` - the duration value in miliseconds

| Param | Type | Description |
| --- | --- | --- |
| element | `HTMLElement` \| `Element` | the target element |


### getElementStyle
Shortie for `window.getComputedStyle(element).propertyName` static method.

* **Kind**: global function  
* **Syntax**: `getElementStyle(element, property)`
* **Returns**: `string` - the property value

| Param | Type | Description |
| --- | --- | --- |
| element | `HTMLElement` \| `Element` | the target element |
| property | `string` | the property name |


### getElementTransitionDelay
Utility to get the computed `transitionDelay` from a target element in miliseconds. There is also a version of this utility for legacy browsers.

* **Kind**: global function  
* **Syntax**: `getElementTransitionDelay(element)`
* **Returns**: `number` - the delay value in miliseconds

| Param | Type | Description |
| --- | --- | --- |
| element | `HTMLElement` \| `Element` | the target element |


### getElementTransitionDuration
Utility to get the computed `transitionDuration` from a target element in miliseconds. There is also a version of this utility for legacy browsers.

* **Kind**: global function  
* **Syntax**: `getElementTransitionDuration(element)`
* **Returns**: `number` - the duration value in miliseconds

| Param | Type | Description |
| --- | --- | --- |
| element | `HTMLElement` \| `Element` | the target element |


### getNodeScroll
Returns an `{x,y}` object with the target `HTMLElement` / `Node` scroll position.

* **Kind**: global function  
* **Syntax**: `getNodeScroll(element)`
* **Returns**: `{x: number, y: number}` - the `{x,y}` values of the element scroll position
* **See**: https://github.com/floating-ui/floating-ui

| Param | Type | Description |
| --- | --- | --- |
| element | `HTMLElement` \| `Element` \| `Window` | the target element |


### getParentNode
Returns the `parentNode` of a target element, an utility that also goes through `ShadowRoot` instances.

* **Kind**: global function  
* **Syntax**: `getParentNode(element)`
* **Returns**: `HTMLElement` | `Element` | `Node` - the parent `Element` / `Node`
* **See**: https://github.com/floating-ui/floating-ui

| Param | Type | Description |
| --- | --- | --- |
| element | `HTMLElement` \| `Element` \| `Node` | the target element |


### getRectRelativeToOffsetParent
Returns an `Element`'s rectangle relative to a given offset parent and its scroll position.

* **Kind**: global function  
* **Syntax**: `getRectRelativeToOffsetParent(element, offsetParent, scroll)`
* **Returns**: `object` - the `{x, y, width, height}` representing the size and position of the target element
* **See**: https://github.com/floating-ui/floating-ui

| Param | Type | Description |
| --- | --- | --- |
| element | `HTMLElement` \| `Element` | the target element |
| offsetParent | `HTMLElement` \| `Element` | the `offsetParent` element |
| scroll | `{x: number, y: number}` | the scroll position of the `offsetParent` element |


### getUID
Returns a unique identifier for Popover, Tooltip, ScrollSpy.

* **Kind**: global function  
* **Syntax**: `getUID(element, key)`
* **Returns**: `number` a unique number associated with the target element and the designated identified key
* **See**: https://github.com/thednp/bootstrap.native/blob/master/src/components/scrollspy-native.js

| Param | Type | Description |
| --- | --- | --- |
| element | `HTMLElement` \| `Element` | the target element |
| key | `string` | the identifier key |


### getWindow
Returns the `Window` element. When *node* parameter is provided, it will return the `Window` instance which contains that particular node.

* **Kind**: global function  
* **Syntax**: `getWindow(node)`
* **Returns**: `Window` - the `globalThis` / `self` object  
* **See**: https://github.com/floating-ui/floating-ui  

| Param | Type | Description |
| --- | --- | --- |
| node | `Node` \| `HTMLElement` \| `Element` | the target element or node |


## is (src/is)

### isArray
Shortie for `Array.isArray()` static method.

* **Kind**: global function  
* **Syntax**: `isArray(array)`
* **Returns**: `boolean` - the query result  

| Param | Type | Description |
| --- | --- | --- |
| array | `any` | array-like iterable object |


### isCustomElement
Checks if an object is a `CustomElement` instance.

* **Kind**: global function  
* **Syntax**: `isCustomElement(element)`
* **Returns**: `boolean` - the query result  

| Param | Type | Description |
| --- | --- | --- |
| element | `any` | the target element |


### isDocument
Checks if an object is a `Document` instance.

* **Kind**: global function  
* **Syntax**: `isDocument(element)`
* **Returns**: `boolean` - the query result  

| Param | Type | Description |
| --- | --- | --- |
| element | `any` | the target element |


### isElement
Checks if an object is an `Element` instance.

* **Kind**: global function  
* **Syntax**: `isElement(element)`
* **Returns**: `boolean` - the query result  

| Param | Type | Description |
| --- | --- | --- |
| element | `any` | the target element |


### isElementInScrollRange
Utility to determine if an `HTMLElement` is partially visible in viewport.

* **Kind**: global function  
* **Syntax**: `isElementInScrollRange(element)`
* **Returns**: `boolean` - the query result  

| Param | Type | Description |
| --- | --- | --- |
| element | `HTMLElement` \| `Element` | target element |


### isElementInViewport
Utility to determine if an `HTMLElement` is fully visible in the viewport.

* **Kind**: global function  
* **Syntax**: `isElementInViewport(element)`
* **Returns**: `boolean` - the query result  

| Param | Type | Description |
| --- | --- | --- |
| element | `HTMLElement` \| `Element` | target element |


### isElementsArray
Checks if an object is an `Array` in which all items are `Element` or `HTMLElement`.

* **Kind**: global function  
* **Syntax**: `isElementsArray(object)`
* **Returns**: `boolean` - the query result  

| Param | Type | Description |
| --- | --- | --- |
| object | `any` | the target object |


### isFunction
Checks if an object is a `Function` instance.

* **Kind**: global function  
* **Syntax**: `isFunction(object)`
* **Returns**: `boolean` - the query result  

| Param | Type | Description |
| --- | --- | --- |
| object | `any` | the target object |


### isHTMLCollection
Checks if an object is an `HTMLCollection` instance.

* **Kind**: global function 
* **Syntax**: `isHTMLCollection(object)`
* **Returns**: `boolean` - the query result  

| Param | Type | Description |
| --- | --- | --- |
| object | `any` | the target object |


### isHTMLElement
Checks if an element is an `HTMLElement` instance.

* **Kind**: global function  
* **Syntax**: `isHTMLElement(element)`
* **Returns**: `boolean` - the query result  

| Param | Type | Description |
| --- | --- | --- |
| element | `any` | the target object |


### isHTMLImageElement
Check if a target element is an `<img>`.

* **Kind**: global function  
* **Syntax**: `isHTMLImageElement(element)`
* **Returns**: `boolean` - the query result  

| Param | Type | Description |
| --- | --- | --- |
| element | `any` | the target element |


### isMedia
Checks if an element is an `<svg>` (or any type of SVG element), `<img>` or `<video>`.

* **Kind**: global function  
* **Syntax**: `isMedia(element)`
* **Returns**: `boolean` - the query result  

| Param | Type | Description |
| --- | --- | --- |
| element | `any` | the target element |


### isNode
Checks if an object is a `Node` instance.

* **Kind**: global function  
* **Syntax**: `isNode(node)`
* **Returns**: `boolean` - the query result  

| Param | Type | Description |
| --- | --- | --- |
| node | `any` | the target object |


### isNodeList
Checks if an object is a `NodeList`.

* **Kind**: global function 
* **Syntax**: `isNodeList(object)`
* **Returns**: `boolean` - the query result  

| Param | Type | Description |
| --- | --- | --- |
| object | `any` | the target object |


### isRTL
Checks if a page is Right To Left Language.

* **Kind**: global function  
* **Syntax**: `isRTL(node)`
* **Returns**: `boolean` - the query result  

| Param | Type | Description |
| --- | --- | --- |
| node | `Node` \| `HTMLElement` \| `Element` | the target element to look at it's containing `<html>` parent's `dir` attribute value |


### isShadowRoot
Check if target is a `ShadowRoot` instance.

* **Kind**: global function  
* **Syntax**: `isShadowRoot(node)`
* **Returns**: `boolean` - the query result  

| Param | Type | Description |
| --- | --- | --- |
| node | `any` | target |


### isString
Shortie for `typeof SOMETHING === string` comparison.

* **Kind**: global function
* **Syntax**: `isString(str)`
* **Returns**: `boolean` - the query result  

| Param | Type | Description |
| --- | --- | --- |
| str | `any` | array-like iterable object |


### isSVGElement
Check if an element is an `<svg>` or any other SVG element.

* **Kind**: global function  
* **Syntax**: `isSVGElement(element)`
* **Returns**: `boolean` - the query result  

| Param | Type | Description |
| --- | --- | --- |
| element | `any` | the target element |


### isTableElement
Check if a target element is a `<table>`, `<td>` or `<th>`.

* **Kind**: global function  
* **Syntax**: `isTableElement(element)`
* **Returns**: `boolean` - the query result  

| Param | Type | Description |
| --- | --- | --- |
| element | `any` | the target element |


## Miscellaneous (src/misc)

### ArrayFrom
Shortie for `Array.from()` static method.

* **Kind**: global function  
* **Syntax**: `ArrayFrom(array)`
* **Returns**: `Array<any>`

| Param | Type | Description |
| --- | --- | --- |
| array | `Array.<any>` \| `HTMLCollection` \| `NodeList` \| `Map.<any, any>` | array-like iterable object |


### createElement
Add an event listener to an eligible target and remove it once callback is called.

* **Kind**: global function
* **Syntax**: `createElement(param)`
* **Returns**: `HTMLElement`  

| Param | Type | Description |
| --- | --- | --- |
| param | Record.<string, string> | string | `tagName` or configuration object |


### createElementNS
Add an event listener to an eligible target and remove it once callback is called.

* **Kind**: global function
* **Syntax**: `createElementNS(namespace, param)`
* **Returns**: `HTMLElement`  

| Param | Type | Description |
| --- | --- | --- |
| namespace | string | `namespaceURI` to associate with the newly created `HTMLElement` |
| param | Record.<string, string> | string | `tagName` or configuration object |


### Data
An interface for web components background data.

* **Kind**: global constant  
* **See**: https://github.com/thednp/bootstrap.native/blob/master/src/components/base-component.js  

#### Data.set
Sets web components data.

* **Kind**: static method of [`Data`](#Data)  
* **Syntax**: `Data.set(target, component, instance)`
* **Returns**: `void`

| Param | Type | Description |
| --- | --- | --- |
| target | `HTMLElement` \| `Element` \| `string` | target element or selector |
| component | `string` | the component's name or a unique key |
| instance | `object` | the component instance |


#### Data.getAllFor
Returns all instances for specified component.

* **Kind**: static method of [`Data`](#Data)  
* **Syntax**: `Data.getAllFor(component)`
* **Returns**: `Map.<(HTMLElement|Element), Object>` - all the component instances  

| Param | Type | Description |
| --- | --- | --- |
| component | `string` | the component's name or a unique key |


#### Data.get
Returns the instance associated with the target.

* **Kind**: static method of [`Data`](#Data)  
* **Syntax**: `Data.get(target, component)`
* **Returns**: `object` - the component instance  

| Param | Type | Description |
| --- | --- | --- |
| target | `HTMLElement` \| `Element` \| `string` | target element or selector |
| component | `string` | the component's name or a unique key |


#### Data.remove
Removes web components data.

* **Kind**: static method of [`Data`](#Data)  
* **Syntax**: `Data.remove(target, component)`
* **Returns**: `void`

| Param | Type | Description |
| --- | --- | --- |
| target | `HTMLElement` \| `Element` \| `string` | target element or selector |
| component | `string` | the component's name or a unique key |


### dispatchEvent
Shortie for the `Element.dispatchEvent()` method.

* **Kind**: global function  
* **Syntax**: `dispatchEvent(element, event)`
* **Returns**: `void`

| Param | Type | Description |
| --- | --- | --- |
| element | `HTMLElement` \| `Element` | is the target |
| event | `Event` | is the `Event` object |


### distinct
JavaScript `Array` distinct, useful for filtering `Array` duplicate items.

* **Kind**: global function  
* **Syntax**: `distinct(value, index, self)`
* **See**: https://codeburst.io/javascript-array-distinct-5edc93501dc4  

| Param | Type | Description |
| --- | --- | --- |
| value | `any` | array item value |
| index | `number` | array item index |
| self | `any` | a clone of the item |


### emulateAnimationEnd
Utility to make sure callbacks are consistently called when keyframe animation ends. There is also a version for legacy browsers.

* **Kind**: global function  
* **Syntax**: `emulateAnimationEnd(element, handler)`
* **Returns**: `void` 

| Param | Type | Description |
| --- | --- | --- |
| element | `HTMLElement` \| `Element` | is the target |
| handler | `function` | is your regular `(event) => {}` event listener callback |


### emulateTransitionEnd
Utility to make sure callbacks are consistently called when transition ends. There is also a version for legacy browsers.

* **Kind**: global function  
* **Syntax**: `emulateTransitionEnd(element, handler)`
* **Returns**: `void` 

| Param | Type | Description |
| --- | --- | --- |
| element | `HTMLElement` \| `Element` | is the target |
| handler | `function` | is your regular `(event) => {}` event listener callback |


### Float32ArrayFrom
Shortie for `Float32Array.from()` static method.

* **Kind**: global function  
* **Syntax**: `Float32ArrayFrom(arr)`
* **Returns**: `Float32Array`

| Param | Type | Description |
| --- | --- | --- |
| arr | `Array.<any>` \| `HTMLCollection` \| `NodeList` | array-like iterable object |


### Float64ArrayFrom
Shortie for `Float64Array.from()` static method.

* **Kind**: global function  
* **Syntax**: `Float64ArrayFrom(arr)`
* **Returns**: `Float64Array`

| Param | Type | Description |
| --- | --- | --- |
| arr | `Array.<any>` \| `HTMLCollection` \| `NodeList` | array-like iterable object |


### focus
Shortie for `Element.focus()` method.

* **Kind**: global function  
* **Syntax**: `focus(element)`
* **Returns**: `void`

| Param | Type | Description |
| --- | --- | --- |
| element | `HTMLElement` \| `Element` | target element |


### normalizeOptions
Utility to normalize web component options.

* **Kind**: global constant  
* **Syntax**: `normalizeOptions(element, defaultOps, inputOps, namespace)`
* **Returns**: `object` - the normalized component options 
* **See**: https://github.com/thednp/bootstrap.native/blob/master/src/components/base-component.js  

| Param | Type | Description |
| --- | --- | --- |
| element | `HTMLElement` \| `Element` | target element |
| defaultOps | `object` | the component's default options |
| inputOps | `object` | the component's instance options |
| namespace | `string` | the component's namespace designation |


### noop()
A generic function with empty body. Usually looks like `() => {}`.
* **Kind**: global function  


### ObjectAssign
Shortie for `Object.assign()` static method.

* **Kind**: global function  
* **Syntax**: `ObjectAssign(object, source)`
* **Returns**: `object`

| Param | Type | Description |
| --- | --- | --- |
| object | `object` | a target object |
| source | `object` | a source object |


### ObjectKeys
Shortie for `Object.keys()` static method.

* **Kind**: global function  
* **Syntax**: `ObjectKeys(object, source)`
* **Returns**: `Array<string>`

| Param | Type | Description |
| --- | --- | --- |
| object | `object` | a target object |


### ObjectValues
Shortie for `Object.values()` static method.

* **Kind**: global function  
* **Syntax**: `ObjectValues(object, source)`
* **Returns**: `Array<any>` 

| Param | Type | Description |
| --- | --- | --- |
| object | `object` | a target object |


### OriginalEvent
Returns a namespaced `CustomEvent` specific to a web component and enables adding additional event properties.

* **Kind**: global function  
* **Syntax**: `OriginalEvent(EventType, config)`
* **Returns**: `CustomEvent` a new namespaced event

| Param | Type | Description |
| --- | --- | --- |
| EventType | `string` | the custom event name |
| config | `object` | additional event properties specific to a web component, usually `relatedTarget` and other properties |


### passiveHandler
A global namespace for most scroll event listeners, an object with `passive`: *true* value.
* **Kind**: global constant  


### reflow
Utility to force re-paint of an `HTMLElement` target.

* **Kind**: global function  
* **Syntax**: `reflow(element)`
* **Returns**: `number` the target's `offsetHeight`

| Param | Type | Description |
| --- | --- | --- |
| element | `HTMLElement` \| `Element` | target element |


### setElementStyle
Shortie for multiple uses of `HTMLElement.style.propertyName` method.

* **Kind**: global function  
* **Syntax**: `setElementStyle(element, styles)`
* **Returns**: `void`

| Param | Type | Description |
| --- | --- | --- |
| element | `HTMLElement` \| `Element` | target element |
| styles | `Partial.<CSSStyleDeclaration>` | An object with multiple style rules. EG: `{ margin: 1rem; display: inline; } ` |


### Timer
An interface that allows adding one or more `TimerHandler`s per `Element`. This comes in handy if you want to check if the callback was fired at any time.

* **Kind**: global constant  
* **See**: https://github.com/thednp/navbar.js/  

#### Timer.set
Sets a new timeout timer for an element, or element -> key association.

* **Kind**: static method of [`Timer`](#Timer)  
* **Syntax**: `Timer.set(target, callback, delay, key)`
* **Returns**: `void`

| Param | Type | Description |
| --- | --- | --- |
| target | `HTMLElement` \| `Element` \| `string` | target element or selector |
| callback | `ReturnType.<TimerHandler>` | the callback |
| delay | `number` | the execution delay |
| key | `string` | a unique key |


#### Timer.get
Returns the timer associated with the target.

* **Kind**: static method of [`Timer`](#Timer)  
* **Syntax**: `Timer.get(target, key)`
* **Returns**: `number` - the timer  

| Param | Type | Description |
| --- | --- | --- |
| target | `HTMLElement` \| `Element` \| `string` | target element or selector |
| key | `string` | a unique |


#### Timer.clear
Clears the element's timer.

* **Kind**: static method of [`Timer`](#Timer)  
* **Syntax**: `Timer.clear(target, key)`
* **Returns**: `void`

| Param | Type | Description |
| --- | --- | --- |
| target | `HTMLElement` \| `Element` \| `string` | target element or selector |
| key | `string` | a unique key |


### toLowerCase
Shortie for `String.toLowerCase()`.

* **Kind**: global function  
* **Syntax**: `toLowerCase(source)`
* **Returns**: `string` - lowercase output string  

| Param | Type | Description |
| --- | --- | --- |
| source | `string` | input string |


### toUpperCase
Shortie for `String.toUpperCase()`.

* **Kind**: global function  
* **Syntax**: `toUpperCase(source)`
* **Returns**: `string` - uppercase output string  

| Param | Type | Description |
| --- | --- | --- |
| source | `string` | input string |


### tryWrapper
Utility to wrap a callback in a `try()` and `catch(e)` closure.

* **Kind**: global function  
* **Syntax**: `tryWrapper(callback, origin)`
* **Returns**: `void`

| Param | Type | Description |
| --- | --- | --- |
| callback | `function` | the callback to be executed within the wrapper |
| origin | `string` | some minimal information on the context of potential error(s) |


## selectors (src/selectors)

### closest
Shortie for `HTMLElement.closest` method which also works with children of `ShadowRoot`. The order of the parameters is intentional since they're both required.

* **Kind**: global function  
* **Syntax**: `closest(element, selector)`
* **Returns**: `HTMLElement`
* **See**: https://stackoverflow.com/q/54520554/803358

| Param | Type | Description |
| --- | --- | --- |
| element | `HTMLElement` \| `Element` | target element |
| selector | `string` | the parent selector |


### getCustomElements
Returns an `Array` of `Node` elements that are registered as `CustomElement`.

* **Kind**: global function  
* **Syntax**: `getCustomElements(parent)`
* **Returns**: `Array<HTMLElement|Element>`

| Param | Type | Description |
| --- | --- | --- |
| parent | `HTMLElement` \| `Element` \| `Node` \| `Document` | parent element |


### getElementById
Shortie for `document.getElementById` which returns an `Element` from the document that matches the given id.

* **Kind**: global function  
* **Syntax**: `getElementById(id)`
* **Returns**: `HTMLElement | Element`

| Param | Type | Description |
| --- | --- | --- |
| id | `string` | element id |


### getElementsByClassName
Shortie for `document.getElementsByClassName` which returns an `HTMLCollection` from the document or a given parent element.

* **Kind**: global function  
* **Syntax**: `getElementsByClassName(className, parent)`
* **Returns**: `HTMLCollectionOf<HTMLElement | Element>`

| Param | Type | Description |
| --- | --- | --- |
| className | `string` | class name |
| parent | `HTMLElement` \| `Element` \| `Node` \| `Document` | parent element |


### getElementsByTagName
Shortie for `document.getElementsByTagName` which returns an `HTMLCollection` from the document or a given parent element.

* **Kind**: global function  
* **Syntax**: `getElementsByTagName(tagName, parent)`
* **Returns**: `HTMLCollectionOf<HTMLElement | Element>`

| Param | Type | Description |
| --- | --- | --- |
| tagName | `string` | element tag name |
| parent | `HTMLElement` \| `Element` \| `Node` \| `Document` | parent element |


### querySelector
Utility to check if target is typeof `HTMLElement`, `Element`, `Node` or find one that matches a given selector.

* **Kind**: global function  
* **Syntax**: `querySelector(selector, parent)`
* **Returns**: `HTMLElement | Element`

| Param | Type | Description |
| --- | --- | --- |
| selector | `string` | any valid selector string |
| parent | `HTMLElement` \| `Element` \| `Node` \| `Document` | parent element |


### querySelectorAll
A shortie for `(document|Element).querySelectorAll`.

* **Kind**: global function  
* **Syntax**: `querySelectorAll(selector, parent)`
* **Returns**: `NodeListOf<HTMLElement | Element>`

| Param | Type | Description |
| --- | --- | --- |
| selector | `string` | any valid selector string |
| parent | `HTMLElement` \| `Element` \| `Node` \| `Document` | parent element |
