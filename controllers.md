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
  * views
  * last_view
  * start_view

### Method
  * start
  * stop
  * loaded
  * openView
  * closeView
  * bringViewToFront
  * hideOthers

### Delegate methods
  * onLoad
  * onLoadProgress
  * drawHeader
  * drawFooter
  * onError

### Reserved methods/property keywords
  handle, trans, preloaded, __included