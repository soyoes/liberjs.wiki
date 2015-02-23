
# View Transitions

1. Transition with URL
```Javascript
var first_view={
    name : "first_view",
    drawContent:function(wrapper){
        $h2("The 1st View",wrapper);
        $label({html:"GO TO 2nd View",url:'second_view?a=1&b=2'},wrapper);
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


2. Transition with click event.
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

var second_view={
    name : "second_view",
    drawContent:function(wrapper){
        h2("The 2nd View",wrapper);
        h4("a="+this.params.a,wrapper);
        h4("b="+this.params.b,wrapper);
    }
};
```