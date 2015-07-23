## Classes
<dl>
<dt><a href="#Base">Base</a></dt>
<dd></dd>
</dl>
## Members
<dl>
<dt><a href="#$origin">$origin</a> : <code>base</code></dt>
<dd></dd>
<dt><a href="#$val">$val</a> : <code>*</code></dt>
<dd><p>Returns the value of a base object</p>
</dd>
</dl>
<a name="Base"></a>
## Base
**Kind**: global class  
**Todo**

- [ ] find a better name


* [Base](#Base)
  * [new Base(val, [event], [parent], [key])](#new_Base_new)
  * [.$parent](#Base+$parent) : <code>base</code>
  * [.keys](#Base+keys) : <code>array</code>
  * [.$createContextGetter(key)](#Base+$createContextGetter)
  * [.$createListContextGetter(key)](#Base+$createListContextGetter)
  * [.$setValue(val, [event])](#Base+$setValue) ⇒ <code>[Base](#Base)</code>
  * [.$set(val, [event])](#Base+$set) ⇒ <code>[Base](#Base)</code>
  * [.$setKeyInternal(key, [val], [property], [event])](#Base+$setKeyInternal)
  * [.convert([options])](#Base+convert) ⇒ <code>object</code>
  * [.each(fn)](#Base+each) ⇒ <code>\*</code>
  * [.filter(options)](#Base+filter) ⇒ <code>base</code>
  * [.find(path, [options])](#Base+find) ⇒ <code>array</code>
  * [.get(path, [set])](#Base+get) ⇒ <code>base</code>
  * [.lookDown(path, [options])](#Base+lookDown) ⇒ <code>object</code>
  * [.lookUp(path, [options])](#Base+lookUp) ⇒ <code>object</code>
  * [.map(fn)](#Base+map) ⇒ <code>\*</code>
  * [.setWithPath(path, [set])](#Base+setWithPath) ⇒ <code>base</code>
  * [.toString()](#Base+toString) ⇒ <code>string</code>

<a name="new_Base_new"></a>
### new Base(val, [event], [parent], [key])

| Param | Type |
| --- | --- |
| val | <code>\*</code> | 
| [event] | <code>Event</code> | 
| [parent] | <code>base</code> | 
| [key] | <code>string</code> | 

<a name="Base+$parent"></a>
### base.$parent : <code>base</code>
Parent of base object

**Kind**: instance property of <code>[Base](#Base)</code>  
<a name="Base+keys"></a>
### base.keys : <code>array</code>
**Kind**: instance property of <code>[Base](#Base)</code>  
**Read only**: true  
<a name="Base+$createContextGetter"></a>
### base.$createContextGetter(key)
**Kind**: instance method of <code>[Base](#Base)</code>  

| Param | Type | Description |
| --- | --- | --- |
| key | <code>string</code> | Key to create the context getter for |

<a name="Base+$createListContextGetter"></a>
### base.$createListContextGetter(key)
//REMOVE THIS!

**Kind**: instance method of <code>[Base](#Base)</code>  

| Param | Type | Description |
| --- | --- | --- |
| key | <code>string</code> | Key to create the context getter for |

<a name="Base+$setValue"></a>
### base.$setValue(val, [event]) ⇒ <code>[Base](#Base)</code>
**Kind**: instance method of <code>[Base](#Base)</code>  
**Returns**: <code>[Base](#Base)</code> - this  
**Todo**

- [ ] find a better name


| Param | Type | Description |
| --- | --- | --- |
| val | <code>\*</code> | The value that will be set on _$val   adds a listener on val if val is a base |
| [event] | <code>Event</code> | Current event |

<a name="Base+$set"></a>
### base.$set(val, [event]) ⇒ <code>[Base](#Base)</code>
**Kind**: instance method of <code>[Base](#Base)</code>  
**Returns**: <code>[Base](#Base)</code> - this  

| Param | Type | Description |
| --- | --- | --- |
| val | <code>\*</code> | The value that will be set on Base |
| [event] | <code>Event</code> | when false events are not executed |

<a name="Base+$setKeyInternal"></a>
### base.$setKeyInternal(key, [val], [property], [event])
**Kind**: instance method of <code>[Base](#Base)</code>  
**Todo**

- [ ] find a better name


| Param | Type | Description |
| --- | --- | --- |
| key | <code>String</code> | Key to be set on base |
| [val] | <code>\*</code> | The value that will be set on base[key]   uses .$set internaly   checks for ._$useVal|.$useVal on val to overwrite default behaviour |
| [property] | <code>[Base](#Base)</code> | property if base[key] is already defined |
| [event] | <code>Event</code> | adds emiters to event if event is defined   when false event emiters are not added |

<a name="Base+convert"></a>
### base.convert([options]) ⇒ <code>object</code>
**Kind**: instance method of <code>[Base](#Base)</code>  

| Param | Type |
| --- | --- |
| [options] | <code>object</code> | 
| options.fnToString | <code>boolean</code> | 

<a name="Base+each"></a>
### base.each(fn) ⇒ <code>\*</code>
**Kind**: instance method of <code>[Base](#Base)</code>  

| Param | Type |
| --- | --- |
| fn | <code>function</code> | 

<a name="Base+filter"></a>
### base.filter(options) ⇒ <code>base</code>
**Kind**: instance method of <code>[Base](#Base)</code>  

| Param | Type |
| --- | --- |
| options | <code>\*</code> | 

<a name="Base+find"></a>
### base.find(path, [options]) ⇒ <code>array</code>
**Kind**: instance method of <code>[Base](#Base)</code>  
**Returns**: <code>array</code> - Array of results  

| Param | Type | Description |
| --- | --- | --- |
| path | <code>string</code> &#124; <code>Array.&lt;string&gt;</code> | Path or field to find |
| [options] | <code>\*</code> | {regexp} Results will be tested using rexexp <br>{base|string|boolean} Use options to compare with results <br>{function} Call for each result, with result as param <br>{object} Can contain the following: |
| options.cap | <code>number</code> | Will end search after x results |
| options.conditions | <code>object</code> | Results will be tested by these conditions |

<a name="Base+get"></a>
### base.get(path, [set]) ⇒ <code>base</code>
**Kind**: instance method of <code>[Base](#Base)</code>  

| Param | Type | Description |
| --- | --- | --- |
| path | <code>string</code> &#124; <code>Array.&lt;string&gt;</code> | Path or field to get and/or set |
| [set] | <code>\*</code> | Value to set on path |

<a name="Base+lookDown"></a>
### base.lookDown(path, [options]) ⇒ <code>object</code>
**Kind**: instance method of <code>[Base](#Base)</code>  
**Returns**: <code>object</code> - result  

| Param | Type | Description |
| --- | --- | --- |
| path | <code>string</code> &#124; <code>Array.&lt;string&gt;</code> | Path or field to find in children |
| [options] | <code>\*</code> | {regexp} Results will be tested using rexexp <br>{base|string|boolean} Use options to compare with results <br>{function} Call for each result, with result as param <br>{object} Can contain the following: |
| options.conditions | <code>object</code> | Results will be tested by these conditions |

<a name="Base+lookUp"></a>
### base.lookUp(path, [options]) ⇒ <code>object</code>
**Kind**: instance method of <code>[Base](#Base)</code>  
**Returns**: <code>object</code> - result  

| Param | Type | Description |
| --- | --- | --- |
| path | <code>string</code> &#124; <code>Array.&lt;string&gt;</code> | Path or field to find in parent tree |
| [options] | <code>\*</code> | {regexp} Results will be tested using rexexp <br>{base|string|boolean} Use options to compare with results <br>{function} Call for each result, with result as param <br>{object} Can contain the following: |
| options.conditions | <code>object</code> | Results will be tested by these conditions |

<a name="Base+map"></a>
### base.map(fn) ⇒ <code>\*</code>
**Kind**: instance method of <code>[Base](#Base)</code>  

| Param | Type |
| --- | --- |
| fn | <code>function</code> | 

<a name="Base+setWithPath"></a>
### base.setWithPath(path, [set]) ⇒ <code>base</code>
**Kind**: instance method of <code>[Base](#Base)</code>  

| Param | Type | Description |
| --- | --- | --- |
| path | <code>string</code> &#124; <code>Array.&lt;string&gt;</code> | Path or field to find |
| [set] | <code>\*</code> | Value to set on path end |

<a name="Base+toString"></a>
### base.toString() ⇒ <code>string</code>
**Kind**: instance method of <code>[Base](#Base)</code>  
**Returns**: <code>string</code> - String of the object, including stringified functions  
<a name="$origin"></a>
## $origin : <code>base</code>
**Kind**: global variable  
<a name="$val"></a>
## $val : <code>\*</code>
Returns the value of a base object

**Kind**: global variable  
