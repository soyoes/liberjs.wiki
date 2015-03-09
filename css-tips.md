### Vertical center (absolute)
```CSS
/*OK*/
.vc {top: 50%; margin-top:-100px; height:200px;}

/*BETTER*/
.vc {top: 50%; transform: translateY(-50%);}
```