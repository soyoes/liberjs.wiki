
# View Transitions

* [Transition](#trans)
  * : @example : {url:"my_view?name=aaa&value=bbb"}
  * : @example : $app.openView("my_view?name=aaa&value=bbb");
* [Popup](#pop)
  * : @example : {url:"my_view@?name=aaa&value=bbb"}
  * : @example : $app.openView("my_view?name=aaa&value=bbb",true);
  * : @example : $app.openView("my_view@?name=aaa&value=bbb");
* [Call Function](#func)
  * : @example : {url:"~my_global_func"}
  * : @example : {url:"~my_view.my_method"}
* [Close view](#close)
  * : @example : {url:"~my_view.close"}
  * : @example : .bind('click',this.close)


## <a name="trans"></a>1. Transition (WILL update history)
```Javascript
var first_view={
    name : "first_view",
    drawContent:function(wrapper){
        $h2("The 1st View",wrapper);

        /* 1st way : Transition with URL 
            syntax : url : VIEW_NAME?PARAETER_LIST
        */
        $label({html:"Goto 2nd view with URL",url:'second_view?a=1&b=2'},wrapper);

        /* 2nd way : Transition with click event 
            syntax : $app.openView("VIEW_NAME?PARAMETER_LIST")
        */
        $label({html:"Goto 2nd view with click event"},wrapper).bind('click',function(e){
            $app.openView("second_view?a=1&b=2");
        });
    }
};

var second_view={
    name : "second_view",
    drawContent:function(wrapper){
        h2("The 2nd View",wrapper);
        h4("a="+this.params.a,wrapper);
        h4("b="+this.params.b,wrapper);
    }
};
```


## <a name="pop"></a>2. Popup (WILL NOT update history)
```Javascript 
var first_view={
    name : "first_view",
    drawContent:function(wrapper){
        $h2("The 1st View",wrapper);

        /* 1st way : Popup with URL 
            syntax : url : VIEW_NAME@?PARAETER_LIST
        */
        $label({html:"Popup with URL"},wrapper).bind('click',function(e){
            $app.openView("second_view@?a=1&b=2");
        });

        /* 2nd way : Popup with click event  
            syntax : $app.openView("VIEW_NAME?PARAETER_LIST",true);
            syntax : $app.openView("VIEW_NAME@?PARAETER_LIST");
        */
        $label({html:"Popup with click event"},wrapper).bind('click',function(e){
            $app.openView("second_view?a=1&b=2",true);
        });
    }
};

var pop_view={
    name : "pop_view",
    drawContent:function(wrapper){
        h2("Popup View",wrapper);
        h4("a="+this.params.a,wrapper);
        h4("b="+this.params.b,wrapper);
    }
};
```

## <a name="func"></a>3.Function URL
```Javascript 
var global_func_1 = function(){console.log("globel_func_1");}

var some_view={
    name : "some_view",
    drawContent:function(wrapper){
        $h2("The 1st View",wrapper);

        /* syntax : url : ~FUNCTION_NAME */
        $label({html:"Call global function with URL",url:"~global_func_1"},wrapper);

        /* syntax : url : ~OWNER_OBJECT_NAME.METHOD_NAME */
        $label({html:"Call method with URL",url:"~some_view.some_method"},wrapper);
    },
    some_method : function(){
       console.log("some_view.some_method");
    }
};
```

## <a name="close"></a>4.Close View
```Javascript 
var some_view={
    name : "some_view",
    drawContent:function(wrapper){
        $h2("The 1st View",wrapper);

        /* close with URL */
        $label({html:"Close me with URL",url:"~some_view.close"},wrapper);

        /* close with click event */
        $label({html:"Close me with click event"},wrapper).bind('click',this.close);
    }
};

```
