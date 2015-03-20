## Installation Guide

* download or checkout all js files from here 

* put them in your WEBROOT/JS_DIR


----

## 1 Minute Guide

#### Using Render Only

After the [Installation Guide](#installation-guide).

1) In your HTML. 

```html
<!DOCTYPE html>
<html>
<head>
  <meta http-equiv="Content-Type" content="text/html; charset=utf-8"></meta>
  <script src="YOUR_JS_PATH/liber.js"></script>  
</head>
<body>
  <script>
    window.onload = function(){
      TABLE([
        TR([
          TH("ColHeader1"),
          TH("ColHeader2"),
          TH("ColHeader3")
        ]),
        TR([
          TD("ColValue1"),
          TD("ColValue2"),
          TD("ColValue3")
        ]),
      ], document.body);
    }
  </script>
</body>
</html>

```

2) Check the result on your browser

## 3 Minutes Guide

#### Using App & ViewController

1) In your HTML. 

```html
<!DOCTYPE html>
<html>
<head>
  <meta http-equiv="Content-Type" content="text/html; charset=utf-8"></meta>
  <script>
    var $conf = {
      default_view : "my_view"
    }
  </script>
  <script src="YOUR_JS_PATH/liber.js"></script>
  <script src="YOUR_JS_PATH/views.js"></script>     
</head>
<body>
  <script>
    window.onload = $app.start;
    //this will load $conf.default_view as the first controller
  </script>
</body>
</html>

```

2) In your views.js

```Javascript

//declaration of my_view ($conf.default_view)

var my_view = {

    //has to have a same name of this view object.
    name : "my_view", 

    //implement the delegate method to draw the view
    drawContent : function(wrapper, layer){ 
        $table([
            $tr([
                $th("ColHeader1"),
                $th("ColHeader2"),
                $th("ColHeader3")
            ]),
            $tr([
                $td("ColValue1"),
                $td("ColValue2"),
                $td("ColValue3")
            ]).attr({url:"detailed_view"}),
            $tr([
              $td("Footer of the table")
                .attr({colspan:3})
                .css({textAlign:'center'})
              //LiberJS supports most of the Element manipulate methods like jQuery
            ])
        ], wrapper);
    }
};

```

3) Check the result on your browser
