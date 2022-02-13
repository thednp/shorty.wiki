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

# Miscelanious (src/misc)