#HTML/Render

### attr()
```Javascript
//BAD
$div({id:1},wrapper).attr({className:"my-class"});

//GOOD : use short name ("class") instead of longer name className
//GOOD : set attributes in 1 statement instead of 2.
$div({id:1,"class":"my-class"},wrapper);
```

### css()
```Javascript
//BAD
$div({id:1},wrapper).css({color:"white",margin:"10px"});

//GOOD : set up styles in your CSS file, unless you are drawing graph
$div({id:1,"class":"my-class"},wrapper);
---
.my-class{color:white,margin:10px}
```

### UL-LI
```Javascript
$ul([
   $li(),    //GOOD
   $li({className:"my-class"},w),    //BAD, this LI will be insert twice.
   $input(), //BAD, ul takes li as child.
])
```


# Controller

### Initialize.

```Javascript
//BAD example
var my_view = {
    name : "my_view",
    drawContent: function(w,l){
        $http.get(URL,{},function(res){ //DO NOT Init inside drawing logic.
             $this._drawContent(res)
        });
    }
    _drawContent : function(datas){
        for(var i=0,d;d=datas[i];i++){
           $div(d,$this.wrapper);
        }
    }
};

//GOOD example
var my_view = {
    name : "my_view",
    onLoad : function(params){   //Init or load data here.
        $http.get(URL,params,function(res,err){ 
            if(res) 
               $this.data = res;
            $this.loaded();                
        });
    },
    drawContent: function(w,l){ //DO drawing logic only
        if($this.data)
        for(var i=0,d;d=$this.data[i];i++){
           $div(d,w);
        }
    }
};

```

# CSS

### ClassName
```CSS
.myClass{} //BAD
.MyClass{} //BAD
.my_class{} //BAD

.my-class{} //GOOD Convention
```

### TagName VS ClassName
```Javascript
//BAD : TOO many classes to maintenance
$div([
    $div({"class":"sub-class1"}),
    $div({"class":"sub-class2"}),
    $div({"class":"sub-class3"}),
    $div([
        $div({"class":"bar-item-1"}),
        $div({"class":"bar-item-2"}),
        $div({"class":"bar-item-3"}),
    ]).attr({"class":"bar-class"}),
],wrapper).attr({"class":"my-class"});

//GOOD : use more tagnames instead of DIV.classNames
//GOOD : other dev only needs to remenber the name of 'my-class'
//GOOD : reduce much more character numbers of your code. 
$ul([
    $li(),
    $li(),
    $li(),
    $li($dl([
       $dd(),
       $dd(),
       $dd(),
    ])),
],wrapper).attr({'class':'my-class'})
----
/*CSS*/
.my-class {}
.my-class li{}
.my-class li:last-child{}
.my-class dl{}
.my-class dd{}
```

# UI Parts

### 自定义部品
```Javascript
//BAD Example
var MyRadio = function(opts,target){
   this.dom = $div({},target);
   this.width = opts.width||100;
   return this.dom;
}

var r = new MyRadio({width:120}, document.body);

//GOOD Example
//return DOMElement instead of your Classes.
//DOMElement works better with $e $div ....
var $my_radio = function(opts,target){
   opts.width=opts.width||100;
   return $div(opts,target);
}

$my_radio({width:120},document.body);

```

# Events

### send parameters.
```Javascript

```