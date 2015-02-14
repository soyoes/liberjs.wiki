
LiberJS 2.0 ideas

# $conf

	redirect_ie9 		// -> redirect_unsupport_url
	query_all_layer // TODO, find better way
	preload_image_path
	liber_path
	****-log_url 
	****+log_path
	****-layout 		//overlay only
	modules
	preload_images
	****-layout_options
	default_view
	image_path
	****-layer_tag  //use article->header+section+footer
	http_host

# extentions

	String.prototype.ucfirst
	String.prototype.toHex
	String.prototype.getByte //return how many bytes in this str.
	String.prototype.trim
	String.prototype.CJKLength
	String.prototype.splice
	String.prototype.startsWith
	String.prototype.endsWith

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

	+?Array.prototype.range
	+?Array.prototype.unique
	+?Array.prototype.trim	
	
# modules

	db
	dataset
	net->socket
	oauth
	ui.calendar
	+ui.mobile.calendar
	+ui.form
	+ui.mobile.form
	-date
	-ie8
	-layout.grids
	-layout.overlay
	-layout.override
	-layout.tiles
	-mapkies
	-?safari
	-ui.ext
	-ui.froms
	-ui.slider

# $
	
	//var
	
	$.isArray	
	$.isFunc
	$.isBool
	$.isElement
	$.isNumber
	-$.empty  //-> isEmpty
	+$.isEmpty

	//Object

	$.keys		
	$.values
	$.serialize 		//obj -> str 
	$.clone 				//copy an object
	$.extend 				//override instance from another

	
	//Array : move to Array.prototype?
	
	-?$.unique
	-?$.trim	
	-?$.range		//get min, max value
	-$.sort //use official one

	//String
	
	$.unserialize 	//str -> obj => str.prototype

	//System

	$.getArguments 	//js file
	$.getCookie			//
	$.preload
	$.include 			//include another js file

	//Tools
	$.log
	$.rand
	$.keygen
	$.uuid

	//Event
	$.keyCode
	$.fire 					//move to Element

	//remove 

	-$.serializeForm //move to form view
	-$.archivePath


# -?$ui : merge with $?
	-?hide		//move to Element.prototype?
	-?show 		//move to Element.prototype?
	-?toggle 	//move to Element.prototype? OR remove
	-?height  //move to Element.prototype?
	-?width 	//move to Element.prototype?
	-?remove  //move to Element.prototype?
	-?insertBefore //move to Element.prototype?
	-?insertAfter  //move to Element.prototype?
	-?unselectable  //move to Element.prototype?

	documentHeight
	screenWidth
	screenHeight
	-?rect 			//move to Element.prototype?
	inRect 			
	cursor //get mouse position
	-title //set document title
	addLayer
	removeLayer
	showLastLayer
	bringLayerToFront
	-popup
	-popupClose
	-??uploadWindow

# Element

	+isSvg
	addClass
	removeClass
	css
	attr
	bind
	unbind 	//TODO
	clone   //clone a Node
	height
	width
	hide
	show
	unselectable
	animate
	hover
	+fire


# Render

	-$select
	-$slider
	-$autocomplete //update this later
	$sel
	$radio
	$checkbox
	$rules //add css declaration
	-?? do we need <datalist> ? not work in safari


# $app

	[properties]
	*views //array : all rendered views names
	*view  //str :current view name
	-?*lastView //remove this?
	-*layout //use overlay only
	*__included //@TODO naming rules
	*userId //@TODO naming rules
	*start_view
	
	+?*__packages //move __packages here
	+?*args //move __args to here
	+?*__runtimeIdx //move __runtimeIdx here
	+?*__layerIdx // move __layerIDX here
	+?*__layers // move __layers here
	+?*__eventMatchers // move __eventMatchers here
 	+?*__eventDefaultOptions // move __eventDefaultOptions here

	----
	[methods]
	start 
	loaded
	preloaded 
	handle
	trans
	loadView
	drawView
	closeView
	-----
	[delegates]
	onload 
	+onError
	drawHeader
	drawFooter
	-progressBar // change to onLoadProgress
	+onLoadProgress

# $controller

	loaded
	close
	redirect
	enhance	// extend xxx_view from $controller


# -??$history  //merge with $app.views?

	*views
	push
	init

# $browser