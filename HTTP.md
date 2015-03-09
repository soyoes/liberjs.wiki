### $.ajax
* syntax : $.ajax(opts)
```Javascript
$.ajax({
  url : "http://myserver.com", //required
  method : "get", //optional, default = get
  params : {}, //optional, params or data list to post to the server.
  callback : function(res, err){ //optional , the callback function
    //res is object if format=json, while its string while format=text|html
    if(!err) $this.data = res; 

    //also, you can use $app.onError to handle these
    else {console.log("errors",err);}
  },
  format : "json" // optional, default=json, json|text|html
  onprogress : function(progress){console.log("current progress:"+progress)} // optional, for file upload
});
```

### $.get
* send request with GET method.
* syntax : $.get(url, params, callback, format)
```Javascript
$.get("http://myserver.com", {name:1}, function(res,err){
  console.log("res", res);
}, "json"); //default format = "json"
```

### $.post
* send request with POST method.
* syntax : $.post(url, params, callback, format)
```Javascript
$.post("http://myserver.com", {name:1}, function(res,err){
  console.log("res", res);
}, "json"); //default format = "json"
```

### $.put
* send request with PUT method.
* syntax : $.put(url, params, callback, format)
```Javascript
$.put("http://myserver.com", {name:1}, function(res,err){
  console.log("res", res);
}, "json"); //default format = "json"
```

### $.del
* send request with DELETE method.
* syntax : $.del(url, params, callback, format)
```Javascript
$.del("http://myserver.com", {name:1}, function(res,err){
  console.log("res", res);
}, "json"); //default format = "json"
```