# Syntax

**1. $TAG_TAME(attributes, target);**

a TAG_NAME can be either HTML(5) tag or a SVG tag.
```Javascript
/** 
* @param attributes: string or object
*                    string means innerHTML
*                    object means attribute list
* @param target: where to append this element to.
* @return : a DOMElement with extensions                       
*/
var list = $div({id:"myDiv"} , document.body);
var svg_graph = $svg({},document.body);
```
the first result will be
```HTML
<body> 
  ...
  <div id="myDiv"></div>
</body>
```

**2. $TAG_TAME(CHILD_LIST, target);**

```Javascript
/** 
* @param child: a DOMElement or a list of DOMElements
* @param target: where to append this element to.
* @return : DOMElement with extensions                       
*/
var list = $ul([
              $li("New York"),
              $li("Paris"),
              $li("Tokyo"),
              $li("London"),
           ] , document.body).attr('id','cities');
```
the result will be
```HTML
<body> 
  ...
  <ul id="cities">
    <li>New York</li>
    <li>Paris</li>
    <li>Tokyo</li>
    <li>London</li>
  </ul>
</body>
```

**3. $TAG_TAME(child_function, target);**

The last case(NO 2.) can be also written into this way.
```Javascript
/** 
* @param child_function: a function to create child Node or a list of child nodes.
*                        this function MUST return DOMElement or an array of DOMElements.   
* @param target: where to append this element to.
* @return : DOMElement with extensions                       
*/
var list = $ul(function(){
   var els = [],
       cities = ["New York","Paris","Tokyo","London"];
   for(var i=0;i<cities.length;i++)
      els.push($li(cities[i]));
   return els;
} , document.body).attr('id','cities');
```

## Supported tags
* Most of the HTML and SVG tags are supported, except for the following ones.

## Unsupported tags
* These TAGs are <b>NOT</b> supported.
```
[Page level]
html, script, link, title, style(use $rules() instead), iframe, head, body, meta

[Deprecated]
acronym, applet, basefont, big, center, dir, 
font, frame, frameset, noframes, strike, tt

[Non-standard]
details-summary, dialog, bdi, command, menu, track, wbr, datalist

[Others]
rp-rt-ruby, object-param, noscript

[Duplicated]
del->s, blockquote->q, ins->u
```

**4. Other examples**

* Create Element .
```Javascript
//create an element only, myEl will not be appended to anywhere 
var myEl = $div({id:"myDiv"});

```

