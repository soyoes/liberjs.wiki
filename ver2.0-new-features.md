
LiberJS 2.0 ideas

# New features

### Element
* SVG support.
* .bind() supports [this] now. [#4](../issues/4)
* .bind() supports arguments now. [#43](../issues/43)
* .unbind() works now. [#5](../issues/5)
* .show(), .hide() support time parameter now. [#2](../issues/2)
* .hover() is refined. [#7](../issues/7)
* .hasClass() is added. [#15](../issues/15)
* [.find()](./Query-DOM-Element#-use-find) is added. [#36](../issues/36) 
* [.find1st()](./Query-DOM-Element#-use-find1) is added. 
* .show() is added. 
* .hide() is added. 
* .toggle() is added. 
* .rect() is added. 
* .fire() is added. 

### $
* $.isObject() is added
* $.isString() is added
* $.keygen() is added
* $.uuid() is added
* $.fire() is added, $ui.fire is removed
* $.rect() is added, $ui.rect is removed
* $.inRect() is added, $ui.inRect is removed
* $.cursor() is added, $ui.cursor is removed
* $.show() is added, $ui.show is removed
* $.hide() is added, $ui.hide is removed
* $.fire() is added, $ui.fire is removed
* $.screenHeight() is added, $ui.screenHeight is removed
* $.screenWidth() is added, $ui.screenWidth is removed
* $.documentHeight() is added, $ui.documentHeight is removed
* $.uploadWindow() is added, $ui.uploadWindow is removed

### $app
* .openView() is added. .loadView() is removed
* .stop() is added. 
* .bringViewToFront() is added. 
* .hideOthers() is added. 
* new [view transition logic](./viewtrans) with history support

### $controller
* .extend() is added [#45](../issues/45)
* .reload() is added [#39](../issues/39)
* .onActive() .onInactive delegate methods are added [#38](../issues/38)
* .reusable property works now [#37](../issues/37)
* .bringToFront() is added
* All delegate methods support [this] now [#34](../issues/34)

### $http
* [.ajax()](./HTTP) supports object arguments now like jQuery [#42](../issues/42)

### FromView 
* a new [FormView](./FormView)

# Changes 
* remove IE8~IE9 support
* remove $history, merged with $app.views [#22](../issues/22)
* remove $html, merged with String.prototype [#19](../issues/19)
* remove $ui.layout.xxx, overlay is the only layout now [#18](../issues/18)
* merge $ui.xxx to Element.prototype
* refine $conf

# Change logs

### $conf
-- redirect_ie9 	    // use $app.onUnsupported delegate method instead :+1 
-- query_all_layer     // Element.prototype.find 
-- log_url
++ log_path					//server url/relative path to log current actions
-- layout 					//overlay only
-- layout_options
-- layer_tag  //use article->header+section+footer

### extentions
```diff
++ String.prototype.unserialize //$.unserialize, url str to obj
++ String.prototype.format
++ String.prototype.sprintf
++ String.prototype.escape
++ String.prototype.unescape
   https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/startsWith
```

### modules
```diff
++ ui.mobile.calendar 		//Mobile calendar
++ ui.form 			//PC FormView for render/validate/submit ...
++ ui.mobile.form 		//Mobile FormView for render/validate/submit ...
        @+ Need example & document.
-- date
-- ie8
-- layout.grids
-- layout.overlay
-- layout.override
-- layout.tiles
-- mapkies
-- ?safari 					
-- ui.ext
-- ui.forms
-- ui.slider
```

### $
	
```diff
[Var]

-- $.empty  
++ $.isEmpty
++ $.isString
++ $.isObject

[Array]
-- $.sort     //use official one

[Tools]
-- $.serializeForm //move to form view
-- $.archivePath

[Event]
-- $.keyCode 			//get keycode, use e.keyCode||e.which instead?

```

### $ui : merge with $?
```diff
-- $ui.*
-- $ui.hide		//move to Element.prototype?
-- $ui.show 		//move to Element.prototype?
-- $ui.toggle 	//move to Element.prototype? OR remove
-- $ui.height        //move to Element.prototype?
-- $ui.width 	//move to Element.prototype?
-- $ui.remove        //move to Element.prototype?
-- $ui.insertBefore  //move to Element.prototype?
-- $ui.insertAfter   //move to Element.prototype?
-- $ui.unselectable  //move to Element.prototype?

-- $ui.documentHeight //move to $.documentHeight
-- $ui.screenWidth	 //move to $.screenWidth
-- $ui.screenHeight  //move to $.screenHeight
-- $ui.rect 		//move to Element.prototype & $.rect
-- $ui.inRect 		//check if point in rect, move to $.inRect
-- $ui.cursor 		//get mouse position, move to $.cursor

-- title 			//set document title
-- addLayer		//add a layer(<article>) for xxx_view
-- removeLayer 	//remove a layer(<article>)
-- showLastLayer //show the lastLayer, exec by sys.
-- bringLayerToFront //bring a view's layer to front.
-- popup
-- popupClose
-- uploadWindow //move to $.uploadWindow
```

### Element

```diff
++ isSvg 			//check if this tag is SVG tag
++ hasClass: function (cls) { return (' ' + this.className + ' ').indexOf(' ' + cls + ' ') > -1; },
-- clone   	//get a clone of this Element, or append a clone to somewhere
-- unselectable //disable mouse selection, use .selectable instead
++ selectable(value) //value = true="all"|false="none|"text"|"element"
++ fire     //trigger an event
++ before //insertBefore
++ after //insertAfter
```

### Render
```diff
-- $select
-- $slider
-- $autocomplete //update this later
-- $rules    //add css declaration to DOM, move to $styles
++ $styles
```

### $app
```diff
[properties]
-- *lastView 	//remove this?
-- *layout 			//use overlay only
-- *userId 			//@TODO naming rules
++ *__packages 		//move __packages here, all packages to preload
++ *args 	        //move __args to here, js arguments
++ *__runtimeIdx 	//move __runtimeIdx here, runtime Element idx
++ *__layerIdx 		//move __layerIDX here, runtime layer index counter.
++ *__layers 		//move __layers here, runtime all layers. merge to $app.layers?
++ *__eventMatchers 	// move __eventMatchers here, supported eventtypes. move to $.fire?
++ *__eventDefaultOptions // move __eventDefaultOptions here, default event options, move to $.fire or $?

[methods]
++ stop          //stop load process and remove all views
-- loadView 	//change to openView
++ openView		//

[delegates]
++ onError  	//optional, to handle common errors for this $app, such as unsupported, view_not_exists
        @handle, viewNotExists, HTTPerror, onUnsupported...
            *invalid_child_error : failed to insert child using $e
            *http_parse_error : response data cannot parse to json
            *http_server_error : response code from server is not 200
            *unsupported_error : browser is not supported.
            *app_include_error : failed to load modules using $.include.
            *event_fire_error : failed to fire event
            *view_not_exists_error : failed to init view($controller) object
            *no_start_view_error : no $app.start_view & $conf.default_view
            *unsupported_url_type_error : wrong params sent to $app.loadView
            *wrong_func_url_error : call url of ~func_name, while func_name not exists
-- progressBar    //change to onLoadProgress
++ onLoadProgress //optional, if there is preload contents, and your want to show progress, then implement this method
```

### $controller

```diff
[attrs]
-- wrapper //remove view.wrapper, use view.content instead

[method]
-- redirect // redirect to other view

[delegate]
-- onload
++ onLoad
-- onclose
++ onClose
++ onActive //work with view.reusable
++ onInactive //work with view.reusable
```

### $history  //merge with $app.views? to handle back button of browser.
```diff
-- $history
```