# Syntax

### The syntax is almost same with jQuery or document.querySelector.

```Javascript
/**
* @param QUERY : a XPath query statement.
* @param eachFunction : [Optional],this func will be exec on all query result.
* @param allLayers : default TRUE, will be changed later
*/
var res = $(QUERY, eachFunction, allLayers);
```

### Query by className
```Javascript
var els = $(".myClass");
```

### Query by TagName 
```Javascript
var els = $("div");
```

### Query and exec forEach
```Javascript
var els = $(".myClass",function(el, i){
   //el : forEach element.
   //i : index from 0 of current element.
   el.addClass("newClass");
});
```

### Query with XPath
```Javascript
var els = $(".outerFrame .myListClass > li",function(li, i){
   //el : forEach element.
   //i : index from 0 of current element.
   li.addClass("newRowClass");
});
```

### <a name="find"></a> Use .find()
```Javascript
var uls = $(".outerFrame ul.myListClass");
var lis = uls.find("li");
//find all rows under ul.myListClass
```

### <a name="find1"></a> Use .find1st()
```Javascript
var uls = $(".outerFrame ul.myListClass");
var lis = uls.find1st("li");
//find the first row
```
