# Attributes (src/attr)

<a name="getAttribute"></a>

## getAttribute(element, attribute)
Shortcut for `HTMLElement.getAttribute()` method.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> \| <code>Element</code> | target element |
| attribute | <code>string</code> | attribute name |

<a name="getAttributeNS"></a>

## getAttributeNS(element, attribute, [ns])
Shortcut for `HTMLElement.getAttributeNS()` method.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> \| <code>Element</code> | target element |
| attribute | <code>string</code> | attribute name |
| [ns] | <code>string</code> | attribute namespace |

<a name="hasAttribute"></a>

## hasAttribute(element, attribute)
Shortcut for `HTMLElement.hasAttribute()` method.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> \| <code>Element</code> | target element |
| attribute | <code>string</code> | attribute name |

<a name="hasAttributeNS"></a>

## hasAttributeNS(element, att, [ns])
Shortcut for `HTMLElement.hasAttributeNS()` method.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> \| <code>Element</code> | target element |
| att | <code>string</code> | attribute name |
| [ns] | <code>string</code> | attribute namespace |

<a name="removeAttribute"></a>

## removeAttribute(element, attribute)
Shortcut for `HTMLElement.removeAttribute()` method.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> \| <code>Element</code> | target element |
| attribute | <code>string</code> | attribute name |

<a name="removeAttributeNS"></a>

## removeAttributeNS(element, att, [ns])
Shortcut for `HTMLElement.removeAttributeNS()` method.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> \| <code>Element</code> | target element |
| att | <code>string</code> | attribute name |
| [ns] | <code>string</code> | attribute namespace |

<a name="setAttribute"></a>

## setAttribute(element, attribute, value)
Shortcut for `HTMLElement.setAttribute()` method.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> \| <code>Element</code> | target element |
| attribute | <code>string</code> | attribute name |
| value | <code>string</code> | attribute value |

<a name="setAttributeNS"></a>

## setAttributeNS(element, att, value, [ns])
Shortcut for `SVGElement.setAttributeNS()` method.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> \| <code>Element</code> | target element |
| att | <code>string</code> | attribute name |
| value | <code>string</code> | attribute value |
| [ns] | <code>string</code> | attribute namespace |

# Blocks (src/blocks)
<a name="documentBody"></a>

## documentBody : <code>HTMLBodyElement</code>
A global namespace for `document.body`.

**Kind**: global constant  

<a name="documentElement"></a>

## documentElement : <code>HTMLHTMLElement</code>
A global namespace for `document.documentElement` or the `<html>`.

**Kind**: global constant  

<a name="documentHead"></a>

## documentHead : <code>HTMLHeadElement</code>
A global namespace for `document.head`.

**Kind**: global constant  

# Boolean (src/boolean)
<a name="isApple"></a>

## isApple : <code>boolean</code>
A global `boolean` for Apple browsers.

**Kind**: global constant  
<a name="isFirefox"></a>

## isFirefox : <code>boolean</code>
A global boolean for Gecko browsers. When writing this file,
Gecko was not supporting `userAgentData`.

**Kind**: global constant  
<a name="isMobile"></a>

## isMobile : <code>boolean</code>
A global `boolean` for mobile detection.

**Kind**: global constant  
<a name="support3DTransform"></a>

## support3DTransform : <code>boolean</code>
A global `boolean` for CSS3 3D transform support.

**Kind**: global constant  
<a name="supportAnimation"></a>

## supportAnimation : <code>boolean</code>
A global `boolean` for CSS3 animation support.

**Kind**: global constant  
<a name="supportPassive"></a>

## supportPassive : <code>boolean</code>
A global `boolean` for passive events support,
in general event options are not suited for scroll prevention.

**Kind**: global constant  
**See**: https://github.com/WICG/EventListenerOptions/blob/gh-pages/explainer.md#feature-detection  
<a name="supportTouch"></a>

## supportTouch : <code>boolean</code>
A global `boolean` for touch events support.

**Kind**: global constant  
<a name="supportTransform"></a>

## supportTransform : <code>boolean</code>
A global `boolean` for CSS3 transform support.

**Kind**: global constant  
<a name="supportTransition"></a>

## supportTransition : <code>boolean</code>
A global `boolean` for CSS3 transition support.

**Kind**: global constant  

# Class (src/class)
<a name="addClass"></a>

### addClass(element, [className]) ⇒ <code>void</code>
Add class name to `HTMLElement.classList`.

**Kind**: global function
**Returns**: <code>void</code>  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> \| <code>Element</code> | target element |
| [className] | <code>string</code> | the `className` to add |

<a name="hasClass"></a>

### hasClass(element, [className]) ⇒ <code>boolean</code>
Check class in `HTMLElement.classList`.

**Kind**: global function
**Returns**: <code>boolean</code> - the query result

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> \| <code>Element</code> | target element |
| [className] | <code>string</code> | the `className` to check |

<a name="removeClass"></a>

### hasClass(element, [className]) ⇒ <code>void</code>
Remove class from `HTMLElement.classList`.

**Kind**: global function
**Returns**: <code>void</code>  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> \| <code>Element</code> | target element |
| [className] | <code>string</code> | the `className` to remove |

# Event (src/event)
<a name="on"></a>

### on(element, [eventName], listener, options) ⇒ <code>void</code>
Add event listener to an eligible event target.

**Kind**: global function
**Returns**: <code>void</code>  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> \| <code>Element</code> \| <code>Document</code> \| <code>Window</code> | target element |
| [eventName] | <code>string</code> | the name of the event |
| listener | <code>EventListener</code> | the event listener |
| options | <code>AddEventListenerOptions</code> \| <code>boolean</code> | event listener options |

<a name="off"></a>

### off(element, [eventName], listener, options) ⇒ <code>void</code>
Remove event listener from event target.

**Kind**: global function
**Returns**: <code>void</code>  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> \| <code>Element</code> \| <code>Document</code> \| <code>Window</code> | target element |
| [eventName] | <code>string</code> | the name of the event |
| listener | <code>EventListener</code> | the event listener |
| options | <code>AddEventListenerOptions</code> \| <code>boolean</code> | event listener options |

<a name="one"></a>

### one(element, [eventName], listener, options) ⇒ <code>void</code>
Add an event listener to an eligible target and remove it once callback is called.

**Kind**: global function
**Returns**: <code>void</code>  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> \| <code>Element</code> \| <code>Document</code> \| <code>Window</code> | target element |
| [eventName] | <code>string</code> | the name of the event |
| listener | <code>EventListener</code> | the event listener |
| options | <code>AddEventListenerOptions</code> \| <code>boolean</code> | event listener options |

# Miscellaneous (src/misc)
## Constants

<dl>
<dt><a href="#componentData">componentData</a> : <code>Map.&lt;string, Map.&lt;(HTMLElement|Element), Record.&lt;string, any&gt;&gt;&gt;</code></dt>
<dd></dd>
<dt><a href="#Data">Data</a></dt>
<dd><p>An interface for web components background data.</p>
</dd>
<dt><a href="#getInstance">getInstance</a> : <code>SHORTER.getInstance.&lt;any&gt;</code></dt>
<dd><p>An alias for <code>Data.get()</code>.</p>
</dd>
<dt><a href="#passiveHandler">passiveHandler</a> : <code>Partial.&lt;AddEventListenerOptions&gt;</code></dt>
<dd><p>A global namespace for most scroll event listeners.</p>
</dd>
<dt><a href="#passiveHandler">passiveHandler</a> : <code>Partial.&lt;AddEventListenerOptions&gt;</code> | <code>boolean</code></dt>
<dd><p>A global namespace for most scroll event listeners in legacy browsers.</p>
</dd>
<dt><a href="#TimeCache">TimeCache</a> : <code>Map.&lt;(HTMLElement|Element), any&gt;</code></dt>
<dd></dd>
<dt><a href="#Timer">Timer</a></dt>
<dd><p>An interface for one or more <code>TimerHandler</code>s per <code>Element</code>.</p>
</dd>
<dt><a href="#Version">Version</a> : <code>string</code></dt>
<dd><p>A global namespace for library version.</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#ArrayFrom">ArrayFrom(arr)</a> ⇒ <code>Array.&lt;any&gt;</code></dt>
<dd><p>Shortcut for <code>Array.from()</code> static method.</p>
</dd>
<dt><a href="#dispatchEvent">dispatchEvent(element, event)</a></dt>
<dd><p>Shortcut for the <code>Element.dispatchEvent(Event)</code> method.</p>
</dd>
<dt><a href="#distinct">distinct(value, index, self)</a> ⇒ <code>boolean</code></dt>
<dd><p>JavaScript <code>Array</code> distinct.</p>
</dd>
<dt><a href="#Float32ArrayFrom">Float32ArrayFrom(arr)</a> ⇒ <code>Float32Array</code></dt>
<dd><p>Shortcut for <code>Float32Array.from()</code> static method.</p>
</dd>
<dt><a href="#Float64ArrayFrom">Float64ArrayFrom(arr)</a> ⇒ <code>Float64Array</code></dt>
<dd><p>Shortcut for <code>Float64Array.from()</code> static method.</p>
</dd>
<dt><a href="#noop">noop()</a></dt>
<dd><p>A generic function with empty body.</p>
</dd>
<dt><a href="#ObjectAssign">ObjectAssign(obj, source)</a></dt>
<dd><p>Shortcut for <code>Object.assign()</code> static method.</p>
</dd>
<dt><a href="#ObjectKeys">ObjectKeys(obj)</a> ⇒ <code>Array.&lt;string&gt;</code></dt>
<dd><p>Shortcut for <code>Object.keys()</code> static method.</p>
</dd>
<dt><a href="#ObjectValues">ObjectValues(obj)</a> ⇒ <code>Array.&lt;any&gt;</code></dt>
<dd><p>Shortcut for <code>Object.values()</code> static method.</p>
</dd>
<dt><a href="#setElementStyle">setElementStyle(element, styles)</a></dt>
<dd><p>Shortcut for multiple uses of <code>HTMLElement.style.propertyName</code> method.</p>
</dd>
<dt><a href="#toLowerCase">toLowerCase(source)</a> ⇒ <code>string</code></dt>
<dd><p>Shortcut for <code>String.toLowerCase()</code>.</p>
</dd>
<dt><a href="#toUpperCase">toUpperCase(source)</a> ⇒ <code>string</code></dt>
<dd><p>Shortcut for <code>String.toUpperCase()</code>.</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#niceValue">niceValue</a> : <code>string</code> | <code>HTMLElement</code> | <code>function</code> | <code>number</code> | <code>boolean</code> | <code>null</code></dt>
<dd><p>The raw value or a given component option.</p>
</dd>
</dl>

<a name="componentData"></a>

## componentData : <code>Map.&lt;string, Map.&lt;(HTMLElement\|Element), Record.&lt;string, any&gt;&gt;&gt;</code>
**Kind**: global constant  
<a name="Data"></a>

## Data
An interface for web components background data.

**Kind**: global constant  
**See**: https://github.com/thednp/bootstrap.native/blob/master/src/components/base-component.js  

* [Data](#Data)
    * [.set(target, component, instance)](#Data.set)
    * [.getAllFor(component)](#Data.getAllFor) ⇒ <code>Map.&lt;(HTMLElement\|Element), Record.&lt;string, any&gt;&gt;</code>
    * [.get(target, component)](#Data.get) ⇒ <code>Record.&lt;string, any&gt;</code>
    * [.remove(target, component)](#Data.remove)

<a name="Data.set"></a>

### Data.set(target, component, instance)
Sets web components data.

**Kind**: static method of [<code>Data</code>](#Data)  

| Param | Type | Description |
| --- | --- | --- |
| target | <code>HTMLElement</code> \| <code>Element</code> \| <code>string</code> | target element |
| component | <code>string</code> | the component's name or a unique key |
| instance | <code>Record.&lt;string, any&gt;</code> | the component instance |

<a name="Data.getAllFor"></a>

### Data.getAllFor(component) ⇒ <code>Map.&lt;(HTMLElement\|Element), Record.&lt;string, any&gt;&gt;</code>
Returns all instances for specified component.

**Kind**: static method of [<code>Data</code>](#Data)  
**Returns**: <code>Map.&lt;(HTMLElement\|Element), Record.&lt;string, any&gt;&gt;</code> - all the component instances  

| Param | Type | Description |
| --- | --- | --- |
| component | <code>string</code> | the component's name or a unique key |

<a name="Data.get"></a>

### Data.get(target, component) ⇒ <code>Record.&lt;string, any&gt;</code>
Returns the instance associated with the target.

**Kind**: static method of [<code>Data</code>](#Data)  
**Returns**: <code>Record.&lt;string, any&gt;</code> - the instance  

| Param | Type | Description |
| --- | --- | --- |
| target | <code>HTMLElement</code> \| <code>Element</code> \| <code>string</code> | target element |
| component | <code>string</code> | the component's name or a unique key |

<a name="Data.remove"></a>

### Data.remove(target, component)
Removes web components data.

**Kind**: static method of [<code>Data</code>](#Data)  

| Param | Type | Description |
| --- | --- | --- |
| target | <code>HTMLElement</code> \| <code>Element</code> \| <code>string</code> | target element |
| component | <code>string</code> | the component's name or a unique key |

<a name="getInstance"></a>

## getInstance : <code>SHORTER.getInstance.&lt;any&gt;</code>
An alias for `Data.get()`.

**Kind**: global constant  
<a name="passiveHandler"></a>

## passiveHandler : <code>Partial.&lt;AddEventListenerOptions&gt;</code>
A global namespace for most scroll event listeners.

**Kind**: global constant  
<a name="passiveHandler"></a>

## passiveHandler : <code>Partial.&lt;AddEventListenerOptions&gt;</code> \| <code>boolean</code>
A global namespace for most scroll event listeners in legacy browsers.

**Kind**: global constant  
<a name="TimeCache"></a>

## TimeCache : <code>Map.&lt;(HTMLElement\|Element), any&gt;</code>
**Kind**: global constant  
<a name="Timer"></a>

## Timer
An interface for one or more `TimerHandler`s per `Element`.

**Kind**: global constant  
**See**: https://github.com/thednp/navbar.js/  

* [Timer](#Timer)
    * [.set(target, callback, delay, [key])](#Timer.set)
    * [.get(target, [key])](#Timer.get) ⇒ <code>number</code>
    * [.clear(target, [key])](#Timer.clear)

<a name="Timer.set"></a>

### Timer.set(target, callback, delay, [key])
Sets a new timeout timer for an element, or element -> key association.

**Kind**: static method of [<code>Timer</code>](#Timer)  

| Param | Type | Description |
| --- | --- | --- |
| target | <code>HTMLElement</code> \| <code>Element</code> \| <code>string</code> | target element |
| callback | <code>ReturnType.&lt;TimerHandler&gt;</code> | the callback |
| delay | <code>number</code> | the execution delay |
| [key] | <code>string</code> | a unique key |

<a name="Timer.get"></a>

### Timer.get(target, [key]) ⇒ <code>number</code>
Returns the timer associated with the target.

**Kind**: static method of [<code>Timer</code>](#Timer)  
**Returns**: <code>number</code> - the timer  

| Param | Type | Description |
| --- | --- | --- |
| target | <code>HTMLElement</code> \| <code>Element</code> \| <code>string</code> | target element |
| [key] | <code>string</code> | a unique |

<a name="Timer.clear"></a>

### Timer.clear(target, [key])
Clears the element's timer.

**Kind**: static method of [<code>Timer</code>](#Timer)  

| Param | Type | Description |
| --- | --- | --- |
| target | <code>HTMLElement</code> \| <code>Element</code> \| <code>string</code> | target element |
| [key] | <code>string</code> | a unique key |

<a name="Version"></a>

## Version : <code>string</code>
A global namespace for library version.

**Kind**: global constant  
<a name="ArrayFrom"></a>

## ArrayFrom(arr) ⇒ <code>Array.&lt;any&gt;</code>
Shortcut for `Array.from()` static method.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| arr | <code>Array.&lt;any&gt;</code> \| <code>HTMLCollection</code> \| <code>NodeList</code> \| <code>Map.&lt;any, any&gt;</code> | array-like iterable object |

<a name="dispatchEvent"></a>

## dispatchEvent(element, event)
Shortcut for the `Element.dispatchEvent(Event)` method.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> \| <code>Element</code> | is the target |
| event | <code>Event</code> | is the `Event` object |

<a name="distinct"></a>

## distinct(value, index, self) ⇒ <code>boolean</code>
JavaScript `Array` distinct.

**Kind**: global function  
**See**: https://codeburst.io/javascript-array-distinct-5edc93501dc4  

| Param | Type |
| --- | --- |
| value | <code>any</code> | 
| index | <code>number</code> | 
| self | <code>any</code> | 

<a name="Float32ArrayFrom"></a>

## Float32ArrayFrom(arr) ⇒ <code>Float32Array</code>
Shortcut for `Float32Array.from()` static method.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| arr | <code>Array.&lt;any&gt;</code> \| <code>HTMLCollection</code> \| <code>NodeList</code> | array-like iterable object |

<a name="Float64ArrayFrom"></a>

## Float64ArrayFrom(arr) ⇒ <code>Float64Array</code>
Shortcut for `Float64Array.from()` static method.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| arr | <code>Array.&lt;any&gt;</code> \| <code>HTMLCollection</code> \| <code>NodeList</code> | array-like iterable object |

<a name="noop"></a>

## noop()
A generic function with empty body.

**Kind**: global function  
<a name="ObjectAssign"></a>

## ObjectAssign(obj, source)
Shortcut for `Object.assign()` static method.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| obj | <code>Record.&lt;string, any&gt;</code> | a target object |
| source | <code>Record.&lt;string, any&gt;</code> | a source object |

<a name="ObjectKeys"></a>

## ObjectKeys(obj) ⇒ <code>Array.&lt;string&gt;</code>
Shortcut for `Object.keys()` static method.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| obj | <code>Record.&lt;string, any&gt;</code> | a target object |

<a name="ObjectValues"></a>

## ObjectValues(obj) ⇒ <code>Array.&lt;any&gt;</code>
Shortcut for `Object.values()` static method.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| obj | <code>Record.&lt;string, any&gt;</code> | a target object |

<a name="setElementStyle"></a>

## setElementStyle(element, styles)
Shortcut for multiple uses of `HTMLElement.style.propertyName` method.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> \| <code>Element</code> | target element |
| styles | <code>Partial.&lt;CSSStyleDeclaration&gt;</code> | attribute value |

<a name="toLowerCase"></a>

## toLowerCase(source) ⇒ <code>string</code>
Shortcut for `String.toLowerCase()`.

**Kind**: global function  
**Returns**: <code>string</code> - lowercase output string  

| Param | Type | Description |
| --- | --- | --- |
| source | <code>string</code> | input string |

<a name="toUpperCase"></a>

## toUpperCase(source) ⇒ <code>string</code>
Shortcut for `String.toUpperCase()`.

**Kind**: global function  
**Returns**: <code>string</code> - uppercase output string  

| Param | Type | Description |
| --- | --- | --- |
| source | <code>string</code> | input string |

<a name="niceValue"></a>

## niceValue : <code>string</code> \| <code>HTMLElement</code> \| <code>function</code> \| <code>number</code> \| <code>boolean</code> \| <code>null</code>
The raw value or a given component option.

**Kind**: global typedef  
