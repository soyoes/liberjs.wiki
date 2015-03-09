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