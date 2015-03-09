# Element extensions

| Method | Params | Return | Example | Desc |
|----|----|----|----|----|
| attr | string:property_name,<br>mixed:value | this |``` el.attr('name','MyName') ``` |  |
|  | object:attributes | this | ```el.attr({'name':'MyName',id:"MyID"})``` |  |
|  | string:attr_name | value | ```el.attr('data')``` |  |
| css | string:style_name,<br>mixed:value | this | ```el.css('width','100px')``` |  |
|  | object:styles | this | ```el.css({width:'100px',height:"20px"})``` |  |
| addClass | string:className | this | ```el.addClass("newClass")``` |  |
| removeClass | string:className| this | ```el.removeClass("someClass")``` |  |
| isSvg | - | bool | ```el.isSvg()``` | tell if its SVG tag  |
| bind | string:event_name,<br>function:value,<br>other params | this | ```el.bind('click',function(e,a,b){console.log(a,b)},1,2)``` |  |
|  | object:events | this | ```el.bind({click:func1, dblclick:func2})``` |  |
| unbind |  |  | TODO |
| hide | - | this | ```el.hide()``` |  |
| show | - | this | ```el.show()``` |  |
| width | - | int | ```el.width()``` |  |
| height | - | int | ```el.height()``` |  |
| clone | Element:target[optional] | new Element | ```el.clone(document.body);//clone and append to body``` | get a clone of this Element, or append a clone to somewhere |
| selectable | bool | this | ```el.selectable(false)``` | disable text selection of this element.true means selectable |
| animate | @See:[Animation](https://github.com/soyoes/liberjs/wiki/Animate-DOM-Element/) |  |  | |
| hover | function:over<br>function:out | this | ```l.hover(overFunc,outFunc)``` |  |
| fire | string:eventName | this | ```el.fire("click")``` | TODO |

```Javascript
var els = $(".myClass",function(el, i){
   //el : forEach element.
   //i : index from 0 of current element.
   el.addClass("newClass");
});
```
