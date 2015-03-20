## Installation Guide

* download or checkout all js files from here 

* put them in your WEBROOT/JS_DIR


----

## 1 Minute Guide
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

## 5 Minutes Guide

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
  </script>
</body>
</html>

```

2) In your views.js

```javascript

var my_view = {
    name : "my_view",
    drawContent : function(wrapper, layer){ //implement the delegate method
        $table([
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
        ], wrapper);
    }
};
```

3) Check the result on your browser
