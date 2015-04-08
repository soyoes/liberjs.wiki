# 1.HTML/Render

### 1.1 attr()
```Javascript
//BAD
$div({id:1},wrapper).attr({className:"my-class"});

//GOOD : use short name ("class") instead of longer name className
//GOOD : set attributes in 1 statement instead of 2.
$div({id:1,"class":"my-class"},wrapper);
```

### 1.2 css()
```Javascript
//BAD
$div({id:1},wrapper).css({color:"white",margin:"10px"});

//GOOD : set up styles in your CSS file, unless you are drawing graph
$div({id:1,"class":"my-class"},wrapper);
---
.my-class{color:white,margin:10px}
```

### 1.3 UL-LI
```Javascript
$ul([
   $li(),    //GOOD
   $li({className:"my-class"},w),    //BAD, this LI will be insert twice.
   $input(), //BAD, ul takes li as child.
])
```

### 1.4 innerHTML
```Javascript
//BAD
$div({html:"Hello world"});

//GOOD : if there is only innerHTML to set. use string instead of object as parameter
$div("Hello world");

```

### 1.5 Use simple TAGs instead of nested ones.

* BAD example

```Javascript
var bar = $div([
             $div({class:"inner"}).css({width:"70px"})
          ]).({class:"bar"});
```
```CSS
.bar {background-color:black;width:100px;}
.bar .inner{background-color:blue;}
```
* GOOD example : fast rendering, and easy to handle mouse events.

```Javascript
var bar = $div({class:"bar"}).css({"border-right-width":"70px"});
```
```CSS
.bar {box-sizing:border-box;width:100px;background-color:blue;border-style:solid;border-color:black;}
```

* Principle : use css to draw styles instead of using more tags.

### 1.6 set custom data
* Use prefix of "data-"
```Javascript
var bar = $div({"data-mykey":"myvalue"});//GOOD
var bar = $div({"mykey":"myvalue"});//BAD
```

### 1.7 CSS classname & id name 
* DO NOT use the same name with your $controller name as id or className !!!
```Javascript
var my_view = {
  name :"my_view",
  drawContent:function(w){
    $div({"class":"my_view"}); //BAD, has a same name with the view
    $div({"id":"my_view"}); //WORST, has a same id with the view
  }
}
```

# 2.Controller

### 2.1 Initialize.

```Javascript
//BAD example
//绘图的逻辑跟初始化的逻辑一定不要混。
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
//初始化一律用onLoad
//drawHeader, drawFooter, drawContent,就只负责画图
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

### 2.2 Header & Footer
```Javascript
//BAD
//drawHeader, drawContent, drawFooter原本就是分开的，
//目的是header和footer可能是共同的，而content肯定是各不相同的
var my_view = {
    name:"my_view",
    drawContent:function(w,l){
        var header = $div($h1("my title"),w).attr({id:"header"});//BAD
        var mylist = $ul({id:"some-list"},w);
        for(var i=0,d;d=$this.data[i];i++)
            $li(d.name,mylist);
        var footer = $div($label("Copyright @liberjs 2015"),w).attr({id:"footer"});//BAD
    }
};

//GOOD : DO NOT draw header/footer yourself. 
//whatever you use drawHeader/drawFooter it will be called anyway.
//let the right delegate do their right jobs. 
var my_view = {
    name:"my_view",
    drawHeader:function(header){
        $h1("my title",header);
    },
    drawContent:function(w,l){
        var mylist = $ul({id:"some-list"},w),
        for(var i=0,d;d=$this.data[i];i++)
            $li(d.name,mylist);
    },
    drawFooter:function(footer){
        $label("Copyright @liberjs 2015",footer);
    },
};

```

### Override reserved keywords
There are 4 reserved keywords in each $controller instance.
* layer : the outer tag of &lt;article&gt;
* header : the outer tag of &lt;header&gt;
* content : the outer tag of &lt;section&gt;
* footer : the outer tag of &lt;footer&gt;
```Javascript
//BAD
var my_view = {
    drawContent:function(w,l){
        $this.content = $div({id:"content"},w); //BAD, overriding an exist property may lead to unexpected errors.
    }
}

```

# 3.CSS

### 3.1 ClassName
```CSS
.myClass{} //BAD
.MyClass{} //BAD
.my_class{} //BAD

.my-class{} //GOOD Convention
```

### 3.2 Image Path in CSS
```CSS
/*BAD*/
/*You don't know if images files is in the same server with css files*/
.my-class{background-image:url(../images/myimg.png);}

/*GOOD*/
.my-class{background-image:url(/images/myimg.png);}
```

### 3.3 TagName VS ClassName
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
----
/*CSS*/
.my-class{}
.my-class .sub-class1{}
.my-class .sub-class2{}
.my-class .sub-class3{}
.my-class .bar-class{}
.my-class .bar-class .bar-item-1{}
.my-class .bar-class .bar-item-2{}
.my-class .bar-class .bar-item-3{}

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
.my-class li{}/*sub-class*/
.my-class li:last-child{}/*bar-class*/
.my-class dl{}
.my-class dd{}/*bar-items*/
/*You only need to remember 1 class, that is "my-class"*/
```
* e.g. Labels you can use

| Name | Usage | Desc |
|----|----|----|
| &lt;aside&gt; | side menu |  |
| &lt;nav&gt; | tab menu of the whole view |  |
| &lt;header&gt; | common header | use in drawHeader |
| &lt;footer&gt; | common footer | use in drawFooter |
| &lt;dl&gt;&lt;dt&gt;&lt;dd&gt; | small tabmenu | inside a form or subview e.g. |
| &lt;form&gt; | can be use as outer frame of a form |  |
| &lt;button&gt; | all kinds of button |  |
| &lt;h1&gt;-&lt;h6&gt; | variable size of title/bold text |  |
| &lt;p&gt;&lt;b&gt;&lt;s&gt;&lt;u&gt;&lt;i&gt;&lt;mark&gt;&lt;sub&gt;&lt;small&gt;&lt;sup&gt; | variable size of label text |  |
| &lt;q&gt; | chat ballon |  |
| &lt;time&gt; | time label |  |

* Examples
![sample2](https://cloud.githubusercontent.com/assets/1071779/6548379/d615fefc-c639-11e4-9a56-ced87c61cd06.png)



### 3.4 Controller's style

```CSS
/*GOOD example*/

/*Global styles*/
article{}
header{}
section{}
footer{}

/*Styles for each view*/
.my_view {} /*<article class="my_view"> */
.my_view header{}
.my_view section{}
.my_view footer{}
```
# 4.UI Parts

### 4.1 自定义部品
```Javascript
//BAD Example
var MyRadio = function(opts,target){
   this.dom = $div({},target);
   this.width = opts.width||100;
   var _this = this;
   this.dom.bind("click", function(e){
     console.log(_this.width); //BAD, you get error
   });
   this.dom.onclick = this.clickHandler;
   this.clickHandler=funciton(e){
     console.log(_this.width); //OK, but you did many inefficiency works
   }
   return this.dom;
}

var r = new MyRadio({width:120}, document.body);

//GOOD Example
//return DOMElement instead of your Classes.
//DOMElement works better with $e $div ....
var $my_radio = function(opts,target){
   opts.width=opts.width||100;
   var dom = $div(opts,target); //dom remembers all opts for you.
   dom.bind("click", function(e){
      console.log(this.width); //OK. this means dom.(the Element that be clicked)
   });
}

$my_radio({width:120},document.body);

```

### 4.2 Popup
```Javascript
//BAD :
//Hard to maintenance, other devs need to find & remember them.
//Works BAD with render functions like $div()...
//You have to write show()/close(), control history yourself.
//The "this" problem
//Waste more memory
var Popup=function(opts){
    this.opts = opts;
    this.id = opts.id;
    this.dom = $div({id:"popup-"+opts.id}).css({width:"100vw",height:"100vh"});
    this.show = function(){
        var _this = this;
        this.dom.bind('click',function(e){_this.close();});
    }
    this.close = function(){}
}
var popup = new Popup({id:1}); 
popup.show(); //You need to let someone remember this var(popup). Or you can not close it.

//GOOD
//Easy to maintenance, because all views has same delegates.
//Works GOOD with render functions like $div()... using my_view.layer , my_view.content, my_view.header ...
//You don't have to write show()/close(), control history yourself.
//NO this problem
//There is only 1 instance of this view in the world. so its save more memory.
var some_popup_view = {
    name : "some_popup_view",
    onLoad : function(params){
        $this.id = params.id; //"this" works also
        $this.loaded();
    },
    drawContent:function(w,l){}
}

$app.openView("some_popup_view?id=1",true); //open as popup.
//OR
$span({html:"Open Me", url:"some_popup_view@?id=1"})
----
/*CSS*/
.some_popup_view {width:100vw,height:100vh !important;}
.some_popup_view section{width:50vw,height:50vh !important;position:absolute;}

```

### 4.3 View Transition (画面遷移)
```Javascript
//BAD 
//Your have to control the history your self.
//.bind() changes the scope of "this"
//you can't send parameters anyway.
$div("TO SOME VIEW", wrapper).bind('click', some_view.show);

//GOOD
$div({html:"TO SOME VIEW",url:"some_view?param1=value1"}, wrapper);

```

### 4.4 Form
```Javascript
//BAD
my_view = {
    name:"my_view",
    drawContent:function(w){
        var form = $div([
            $div($input({id:"email", value:""})),
            $div($input({id:"pass", value:""})),
            $div($button({type:"submit", value:"submit"}).bind("click",function(e){
                 var data = {
                     email : $id("email").value(),
                     pass : $id("pass").value(),
                 };
            })),
        ],w);
    }
}

//GOOD 1 : use form instead of Query
my_view = {
    name:"my_view",
    drawContent:function(w){
        $this.form = $form([
            $div($input({name:"email", value:""})),
            $div($input({name:"pass", value:""})),
            $div($button({type:"submit", value:"submit"}).bind("click",function(e){
                 var data = {
                     email : $this.form.email.value(),
                     pass : $this.form.pass.value(),
                 };
            })),
        ],w);
    }
}

```

# 5.Events

### 5.1 send parameters.
```Javascript

```

# 6.Others

### Avoid [this] in most of the case.

there are only 2 places to use this safety.
* Element.prototype.myExt = function(){ /*here*/ }
* var MyClass = function(){ /*here*/ }
```Javascript
//BAD
my_view = {
  drawContent:function(w){
    this.id = 1; //OK, because all delegate methods is executed by call/apply
                 //BUT you are working inside a scope of object instance but not class declaration.
    var _this = this;
    this.div = $div("test me",w).bind('click', function(e){
       this.id="a" ; //OK bind is called with call/apply and this=the Element you clicked 
       _this.id = 2; //BAD
       $this.id = 3; //GOOD , $this always means current view.
    })
  }
}

//OK
Element.prototype.extfunc = function(){
  this.nickname = "test me"; //OK, you are working inside class declaration.
}

//OK
var MyClass = function(){
  this.nickname = "test me"; //OK, you are working inside class declaration.
  var _this = this;
  this.dom = $div().bind("click",function(e){
    console.log(this.nickname) //BAD, this means this.dom
    console.log(_this.nickname) //BAD, undefined, once bind func is called, you are working outside the declaration.
  });
}


```

### Timezone & date

Commit a timestamp instead of a date string to the server,

### Variable names

* DO NOT use the same name of your $controller name
```Javascript
var my_view = {
  name :"my_view" ,
  drawContent : function(w){
    var my_view = $div({},w); //BAD, conflict with view name
  }
}
```
