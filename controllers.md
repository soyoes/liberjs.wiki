# $controller

### About

#### A controller = a view with delegate methods.

```Javascript
var my_view = {
    name : "my_view",
    drawContent : function(wrapper, layer){
        $h3("Hello world",wrapper);
    },
}
```

### Properties
  * name
  * extend : extend from some view
  * noHeader
  * noFooter
  * reusable
  * params
  * layer
  * header
  * content
  * footer

### Method
  * close
  * loaded
  * clear(TODO)
  * bringToFront

### Delegate methods
  * onLoad
  * onClose
  * onActive
  * onInactive
  * drawHeader
  * drawContent
  * drawFooter

