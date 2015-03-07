#HTML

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

