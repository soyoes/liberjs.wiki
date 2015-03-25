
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
	-redirect_ie9 	    // use $app.onUnsupported delegate method instead :+1 
	query_all_layer     // TODO, find better way, 
            @+==> Element.prototype.find 
	preload_image_path  // a relative path of big images/fonts/css to load before rendering
	preload_images			// an array of images/fonts/css names
	liber_path				//extenions js files path
	-log_url
	+log_path					//server url/relative path to log current actions
	-layout 					//overlay only
	modules						//extention names to load
	
	-layout_options
	default_view			//1st view
	image_path 				//common image relative path, be used in $img/.css("background",)
	-layer_tag  //use article->header+section+footer
	http_host 				//server url for $http module.

### extentions

	String.prototype.ucfirst //=php ucfirst
	String.prototype.toHex   //str to hex string
	String.prototype.getByte //return how many bytes in this str.
	String.prototype.trim    //trim 
	String.prototype.CJKLength 
	String.prototype.splice  //insert str into str
	String.prototype.startsWith 
	String.prototype.endsWith
	+?String.prototype.unserialize //$.unserialize, url str to obj
        @+String.prototype.format
        @+String.prototype.sprintf
        @+String.prototype.escape
        @+String.prototype.unescape
        https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/startsWith

	NodeList.prototype.each  
	NodeList.prototype.callfunc //private
	NodeList.prototype.attr
	NodeList.prototype.css
	NodeList.prototype.bind
	NodeList.prototype.unbind //TODO
	NodeList.prototype.hide
	NodeList.prototype.show
	NodeList.prototype.addClass
	NodeList.prototype.removeClass

### modules
```diff
	db				//WebSQL & localStorage
	dataset				//JS data array toolkit, to search, sort ...
	net 				//common WebSocket client
	oauth  				//common OAuth client
	ui.calendar 			//PC calendar
	++ui.mobile.calendar 		//Mobile calendar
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
	
	[Var]
	
	$.isArray	
	$.isFunc
	$.isBool
	$.isElement
	$.isNumber
	-$.empty  			//-> isEmpty
	+$.isEmpty
        @+$.isString
        @+$.isObject

	[Object]

	$.keys					//=php array_keys
	$.values				//=php array_keys
	$.serialize 		//obj/hash -> url str 
	$.clone 				//copy an object
        @=> JSON.stringify -> JSON.parse
	$.extend 				//override instance from another
	
	[Array]
	
	$.unique
	$.trim	
	$.range		//get min, max value
	-$.sort     //use official one

	[String]
	
	$.unserialize 	//str -> obj => str.prototype

	[System]

	$.getArguments 	//js file arguments, e.g. <script src="liber.js?v=1234"/>, args={v:1234}
	$.getCookie	//
	$.preload 	//load js modules, images, css, fonts specified in $conf.
	$.include 	//include another js file manually

	[Tools]
	$.log 					//log action to server 
	$.rand 					//=php rand
	$.keygen 				//generate a password or random key string
	$.uuid  				//generate uuid (for smartphone)
	-$.serializeForm //move to form view
	-$.archivePath

	[Event]
	-?$.keyCode 			//get keycode, use e.keyCode||e.which instead?
	$.fire 			     

### -?$ui : merge with $?
	-?hide		//move to Element.prototype?
	-?show 		//move to Element.prototype?
	-?toggle 	//move to Element.prototype? OR remove
	-?height        //move to Element.prototype?
	-?width 	//move to Element.prototype?
	-?remove        //move to Element.prototype?
	-?insertBefore  //move to Element.prototype?
	-?insertAfter   //move to Element.prototype?
	-?unselectable  //move to Element.prototype?

	documentHeight
	screenWidth
	screenHeight 
	-?rect 			//move to Element.prototype?
	inRect 			//check if point in rect
	cursor 			//get mouse position
        @+pageOffset
        @+$.scroll_to_visible

	-title 			//set document title
	addLayer		//add a layer(<article>) for xxx_view
	removeLayer //remove a layer(<article>)
	showLastLayer //show the lastLayer, exec by sys.
	bringLayerToFront //bring a view's layer to front.
	-popup
	-popupClose
	uploadWindow

### Element

	+isSvg 			//check if this tag is SVG tag
	addClass
	removeClass
        @+hasClass: function (cls) { return (' ' + this.className + ' ').indexOf(' ' + cls + ' ') > -1; },
	css
	attr
	bind: 
	unbind 		//TODO:
	-clone   	//get a clone of this Element, or append a clone to somewhere
	height
	width
	hide
	show
        rect 
	-unselectable //disable mouse selection, use .selectable instead
        +selectable(value) //value = true="all"|false="none|"text"|"element"
	animate
	hover
	+fire     //trigger an event
	+before //insertBefore
	+after //insertAfter

### Render

	-$select
	-$slider
	-$autocomplete //update this later
	$sel      //common select->option/radio/checkbox function
	$radio    
	$checkbox
	$rules    //add css declaration to DOM
          @ => $styles
	-?? do we need <datalist> ? not work in safari

### $app

	[properties]

	*views 				//array : all rendered views names
	*view  				//str :current view name
	-?*lastView 	//remove this?
	-*layout 			//use overlay only
	*__included 	//@TODO naming rules
	@-*userId 			//@TODO naming rules
	*start_view 	//1st view
	
	+?*__packages 		//move __packages here, all packages to preload
	+?*args 	        //move __args to here, js arguments
	+?*__runtimeIdx 	//move __runtimeIdx here, runtime Element idx
	+?*__layerIdx 		//move __layerIDX here, runtime layer index counter.
	+?*__layers 		//move __layers here, runtime all layers. merge to $app.layers?
	+?*__eventMatchers 	// move __eventMatchers here, supported eventtypes. move to $.fire?
 	+?*__eventDefaultOptions // move __eventDefaultOptions here, default event options, move to $.fire or $?


	[methods]

	start 		//start an app
	+stop          //stop load process and remove all views
	loaded 	        //if there is $app.onload you have to exec this manualy
	preloaded     	//auto, after all contents preloaded
	handle 		//handle messages from view, and decide what to do next, the core feature of $app.
	trans		//view transition
	loadView 	//load a view
	drawView 	//draw a view after loaded
	closeView 	//close a view.
        +showView      //#9
	
	[delegates]
	
	onload  	//optional, if view need read its url arguments.
	onStop          //optional, be triggered after $app.stop called
	+onError  	//optional, to handle common errors for this $app, such as unsupported, view_not_exists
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
	drawHeader 	//optional, draw common header
	drawFooter 	//optional, draw common footer
	-progressBar    //change to onLoadProgress
	+onLoadProgress //optional, if there is preload contents, and your want to show progress, then implement this method

### $controller
	
	[attrs]
	layer // the <article> tag
	name // required, name of the controller.
	params // parameters from url
	noHeader //0|1 
	noFooter //0|1
	header //the <header> tag
	content //the <section> tag
	footer //the <footer> tag
	-wrapper //remove view.wrapper, use view.content instead
	reusable //if this view should be rendered(drawContent|drawHeader|drawFooter) every time. 
	__enhanced // weather this view object is extend from $controller.
	
	[method]
	loaded  // if there is xxx_view.onload , you need to exec this inside onload after loading.
	close   // close itself
	@-redirect // redirect to other view
	enhance  // extend xxx_view from $controller, NEVER DO this yourself.
	clear(header=1,content=1,footer=1) //clear contents

	[delegate]
	drawHeader
	drawContent
	drawFooter
	-onload
	+onLoad
	-onclose
	+onClose
	+onActive //work with view.reusable
	+onInactive //work with view.reusable
	
### -?$history  //merge with $app.views? to handle back button of browser.

	*views  
	push
	init

### $browser