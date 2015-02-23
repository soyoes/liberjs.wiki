
# View Transitions

## 1. Transition
```Javascript
var first_view={
    name : "first_view",
    drawContent:function(wrapper){
        $h2("The 1st View",wrapper);

        /* Transition with URL */
        $label({html:"Goto 2nd view with URL",url:'second_view?a=1&b=2'},wrapper);

        /* Transition with click event */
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


## 2. Popup
```Javascript 
var first_view={
    name : "first_view",
    drawContent:function(wrapper){
        $h2("The 1st View",wrapper);
        $label({html:"GO TO 2nd View"},wrapper).bind('click',function(e){
            $app.openView("second_view?a=1&b=2");
        });
    }
};

var pop_view={
    name : "pop_view",
    drawContent:function(wrapper){
        h2("The 2nd View",wrapper);
        h4("a="+this.params.a,wrapper);
        h4("b="+this.params.b,wrapper);
    }
};
```