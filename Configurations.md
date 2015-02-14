## 1. In your HTML 
```HTML
<!DOCTYPE html>
<html>
<head>
    <title>LiberJS Examples</title>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8">
    <link rel="stylesheet" href="css/styles.css" type="text/css" />
    <script>
    var $conf={
        default_view : "top_view",
        modules     : ["liber.ui.forms","liber.db"],
        image_path  : "/images/",
        liber_path  : "/js/",
        query_all_layer : true,
        http_host   : "http://yourhost"
    };
    </script>
    <script src="/js/liber.js"></script>
</head>
<body>

</body>
</html>
```

## 2. The $conf Object

* All configurations is defined in your $conf object.

Name | Description | Default value | Required?
----|----|----|----
query_all_layer | TODO, find better way | true | NO
preload_image_path | a relative path of big images/fonts/css to load before rendering | | NO
preload_images | an array of images/fonts/css names | | NO
liber_path | extenions js files path | | NO
log_path | server url/relative path to log current actions | | NO
modules | extention names to load | | NO
default_view | 1st view | | NO
image_path | common image relative path, be used in $img/.css("background",) | | NO
http_host | server url for $http module. | | NO