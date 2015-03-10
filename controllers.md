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
  * extend : parent view name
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

### Inherent (継承)
```Javascript
var parent_view = {
  name : "parent_view",
  title : "parent title",
  parentMethod:function(){
    console.log("parent");
  }
};

var child_view = {
  name : "child_view",
  extend : "parent_view", //specify the parent view 's name.
  drawContent:function(){
    $this.title = "child title";   //get|set parent property with $this
    $this.parentMethod($this.title); //call parent methods with $this
  }
};

```