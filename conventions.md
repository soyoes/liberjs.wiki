

```Javascript
$ul([
   $li(),    //GOOD
   $li({className:"myCls"},w),    //BAD, this LI will be insert twice.
   $input(), //BAD, ul takes li as child.
])

```