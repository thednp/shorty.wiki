## Attributes (src/attr)

### getAttribute
Shortie for the `HTMLElement.getAttribute()` method.

* **Syntax**: `getAttribute(element, attribute)`
* **Kind**: global function  
* **Returns**: `string` \| `null`

| Param | Type | Description |
| --- | --- | --- |
| element | `HTMLElement` \| `Element` | target element |
| attribute | `string` | attribute name |


### getAttributeNS
Shortie for the `HTMLElement.getAttributeNS()` method.

* **Syntax**: `getAttributeNS(namespace, element, attribute)`
* **Kind**: global function  
* **Returns**: `string` \| `null`

| Param | Type | Description |
| --- | --- | --- |
| element | `HTMLElement` \| `Element` | target element |
| namespace | `string` | attribute namespace |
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


### hasClass(element, [className]) ⇒ `boolean`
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
| options | `AddEventListenerOptions` \| `boolean` | event listener options |


### off
Remove event listener from event target.

* **Kind**: global function
* **Syntax**: `off(element, eventName, listener, options)`
**Returns**: `void`  

| Param | Type | Description |
| --- | --- | --- |
| element | `HTMLElement` \| `Element` \| `Document` \| `Window` | target element |
| eventName | `string` | the name of the event |
| listener | `EventListener` | the event listener |
| options | `AddEventListenerOptions` \| `boolean` | event listener options |

### one
Add an event listener to an eligible target and remove it once the listener is called.

**Kind**: global function
**Syntax**: `one(element, eventName, listener, options)`
**Returns**: `void`  

| Param | Type | Description |
| --- | --- | --- |
| element | `HTMLElement` \| `Element` \| `Document` \| `Window` | the target element or node |
| eventName | `string` | the name of the event |
| listener | `EventListener` | the event listener |
| options | `AddEventListenerOptions` \| `boolean` | event listener options |

## Miscellaneous (src/misc)

### Data
An interface for web components background data.

**Kind**: global constant  
**See**: https://github.com/thednp/bootstrap.native/blob/master/src/components/base-component.js  

* [Data](#Data)
    * [.set(target, component, instance)](#Data.set)
    * [.getAllFor(component)](#Data.getAllFor) ⇒ `Map.&lt;(HTMLElement\|Element), Record.&lt;string, any&gt;&gt;`
    * [.get(target, component)](#Data.get) ⇒ `Record.&lt;string, any&gt;`
    * [.remove(target, component)](#Data.remove)

<a name="Data.set"></a>

### Data.set(target, component, instance)
Sets web components data.

**Kind**: static method of [`Data`](#Data)  

| Param | Type | Description |
| --- | --- | --- |
| target | `HTMLElement` \| `Element` \| `string` | target element |
| component | `string` | the component's name or a unique key |
| instance | `Record.&lt;string, any&gt;` | the component instance |

<a name="Data.getAllFor"></a>

### Data.getAllFor(component) ⇒ `Map.&lt;(HTMLElement\|Element), Record.&lt;string, any&gt;&gt;`
Returns all instances for specified component.

**Kind**: static method of [`Data`](#Data)  
**Returns**: `Map.&lt;(HTMLElement\|Element), Record.&lt;string, any&gt;&gt;` - all the component instances  

| Param | Type | Description |
| --- | --- | --- |
| component | `string` | the component's name or a unique key |

<a name="Data.get"></a>

### Data.get(target, component) ⇒ `Record.&lt;string, any&gt;`
Returns the instance associated with the target.

**Kind**: static method of [`Data`](#Data)  
**Returns**: `Record.&lt;string, any&gt;` - the instance  

| Param | Type | Description |
| --- | --- | --- |
| target | `HTMLElement` \| `Element` \| `string` | target element |
| component | `string` | the component's name or a unique key |

<a name="Data.remove"></a>

### Data.remove(target, component)
Removes web components data.

**Kind**: static method of [`Data`](#Data)  

| Param | Type | Description |
| --- | --- | --- |
| target | `HTMLElement` \| `Element` \| `string` | target element |
| component | `string` | the component's name or a unique key |

<a name="getInstance"></a>

### getInstance : `SHORTER.getInstance.&lt;any&gt;`
An alias for `Data.get()`.

**Kind**: global constant  
<a name="passiveHandler"></a>

### passiveHandler : `Partial.&lt;AddEventListenerOptions&gt;`
A global namespace for most scroll event listeners.

**Kind**: global constant  
<a name="passiveHandler"></a>

### passiveHandler : `Partial.&lt;AddEventListenerOptions&gt;` \| `boolean`
A global namespace for most scroll event listeners in legacy browsers.

**Kind**: global constant  
<a name="TimeCache"></a>

### Timer
An interface that allows adding one or more `TimerHandler`s per `Element`. This comes in handy if you want to check if the callback was fired at any time.

**Kind**: global constant  
**See**: https://github.com/thednp/navbar.js/  

* [Timer](#Timer)
    * [.set(target, callback, delay, [key])](#Timer.set)
    * [.get(target, [key])](#Timer.get) ⇒ `number`
    * [.clear(target, [key])](#Timer.clear)

<a name="Timer.set"></a>

### Timer.set(target, callback, delay, [key])
Sets a new timeout timer for an element, or element -> key association.

**Kind**: static method of [`Timer`](#Timer)  

| Param | Type | Description |
| --- | --- | --- |
| target | `HTMLElement` \| `Element` \| `string` | target element |
| callback | `ReturnType.&lt;TimerHandler&gt;` | the callback |
| delay | `number` | the execution delay |
| [key] | `string` | a unique key |

<a name="Timer.get"></a>

### Timer.get(target, [key]) ⇒ `number`
Returns the timer associated with the target.

**Kind**: static method of [`Timer`](#Timer)  
**Returns**: `number` - the timer  

| Param | Type | Description |
| --- | --- | --- |
| target | `HTMLElement` \| `Element` \| `string` | target element |
| [key] | `string` | a unique |

<a name="Timer.clear"></a>

### Timer.clear(target, [key])
Clears the element's timer.

**Kind**: static method of [`Timer`](#Timer)  

| Param | Type | Description |
| --- | --- | --- |
| target | `HTMLElement` \| `Element` \| `string` | target element |
| [key] | `string` | a unique key |


<a name="ArrayFrom"></a>

### ArrayFrom(arr) ⇒ `Array.&lt;any&gt;`
Shortie for `Array.from()` static method.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| arr | `Array.&lt;any&gt;` \| `HTMLCollection` \| `NodeList` \| `Map.&lt;any, any&gt;` | array-like iterable object |

<a name="createElement"></a>

### createElement(param) ⇒ `HTMLElement`
Add an event listener to an eligible target and remove it once callback is called.

**Kind**: global function
**Returns**: `HTMLElement`  

| Param | Type | Description |
| --- | --- | --- |
| param | Record.&lt;string, string&gt; \| string | `tagName` or object |

<a name="createElementNS"></a>

### createElementNS(param) ⇒ `HTMLElement`
Add an event listener to an eligible target and remove it once callback is called.

**Kind**: global function
**Returns**: `HTMLElement`  

| Param | Type | Description |
| --- | --- | --- |
| namespace | string | `namespaceURI` to associate with the newly created `HTMLElement` |
| param | Record.&lt;string, string&gt; \| string | `tagName` or object |


<a name="dispatchEvent"></a>

### dispatchEvent(element, event)
Shortie for the `Element.dispatchEvent(Event)` method.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | `HTMLElement` \| `Element` | is the target |
| event | `Event` | is the `Event` object |

<a name="distinct"></a>

### distinct(value, index, self) ⇒ `boolean`
JavaScript `Array` distinct.

**Kind**: global function  
**See**: https://codeburst.io/javascript-array-distinct-5edc93501dc4  

| Param | Type |
| --- | --- |
| value | `any` | 
| index | `number` | 
| self | `any` | 

<a name="Float32ArrayFrom"></a>

### Float32ArrayFrom(arr) ⇒ `Float32Array`
Shortie for `Float32Array.from()` static method.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| arr | `Array.&lt;any&gt;` \| `HTMLCollection` \| `NodeList` | array-like iterable object |

<a name="Float64ArrayFrom"></a>

### Float64ArrayFrom(arr) ⇒ `Float64Array`
Shortie for `Float64Array.from()` static method.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| arr | `Array.&lt;any&gt;` \| `HTMLCollection` \| `NodeList` | array-like iterable object |

<a name="noop"></a>

### noop()
A generic function with empty body.

**Kind**: global function  
<a name="ObjectAssign"></a>

### ObjectAssign(obj, source)
Shortie for `Object.assign()` static method.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| obj | `Record.&lt;string, any&gt;` | a target object |
| source | `Record.&lt;string, any&gt;` | a source object |

<a name="ObjectKeys"></a>

### ObjectKeys(obj) ⇒ `Array.&lt;string&gt;`
Shortie for `Object.keys()` static method.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| obj | `Record.&lt;string, any&gt;` | a target object |

<a name="ObjectValues"></a>

### ObjectValues(obj) ⇒ `Array.&lt;any&gt;`
Shortie for `Object.values()` static method.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| obj | `Record.&lt;string, any&gt;` | a target object |

<a name="setElementStyle"></a>

### setElementStyle(element, styles)
Shortie for multiple uses of `HTMLElement.style.propertyName` method.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | `HTMLElement` \| `Element` | target element |
| styles | `Partial.&lt;CSSStyleDeclaration&gt;` | attribute value |

<a name="toLowerCase"></a>

### toLowerCase(source) ⇒ `string`
Shortie for `String.toLowerCase()`.

**Kind**: global function  
**Returns**: `string` - lowercase output string  

| Param | Type | Description |
| --- | --- | --- |
| source | `string` | input string |

<a name="toUpperCase"></a>

### toUpperCase(source) ⇒ `string`
Shortie for `String.toUpperCase()`.

**Kind**: global function  
**Returns**: `string` - uppercase output string  

| Param | Type | Description |
| --- | --- | --- |
| source | `string` | input string |

