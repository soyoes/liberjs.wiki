#HTML/Render

### attr()
```Javascript
//BAD
$div({id:1},wrapper).attr({className:"myClass"});

//GOOD : use short name ("class") instead of longer name className
//GOOD : set attributes in 1 statement instead of 2.
$div({id:1,"class":"myClass"},wrapper);
```

### css()
```Javascript
//BAD
$div({id:1},wrapper).css({color:"white",margin:"10px"});

//GOOD : set up styles in your CSS file, unless you are drawing graph
$div({id:1,"class":"myClass"},wrapper);
---
.myClass{color:white,margin:10px}
```

### UL-LI
```Javascript
$ul([
   $li(),    //GOOD
   $li({className:"myCls"},w),    //BAD, this LI will be insert twice.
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
var $my_radio = function(opts,target){
   opts.width=opts.width||100;
   return $div(opts,target);
}

$my_radio({width:120},document.body);

```