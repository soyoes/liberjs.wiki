
# View Transitions

## 1. Transition (WILL update history)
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


## 2. Popup (WILL NOT update history)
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