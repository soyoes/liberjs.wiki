### Vertical center (absolute)
```CSS
/*OK*/
.vc {top: 50%; margin-top:-100px; height:200px;}

/*BETTER*/
.vc {top: 50%; transform: translateY(-50%);}
```

### Switch button
```HTML
<label class="icheckbox">
  <div class="container">
    <input type="checkbox">
    <div class="button">
      <span class="off">笠間</span>
      <span class="on">井上</span>
    </div>
    <div class="text">
      <span class="off">ON11</span>
      <span class="on">OFF11</span>
    </div>
  </div>
</label>
```
```CSS
.icheckbox input[type=checkbox]:checked + .button { transform: translateX(60px); -webkit-transform: translateX(60px); }
.icheckbox input[type=checkbox]:checked + .button .off { opacity: 0 }
.icheckbox input[type=checkbox]:checked + .button .on { opacity: 1 }
.icheckbox input[type=checkbox]:checked + .button + .text:before { -webkit-transform: translateX(100%); transform: translateX(100%); }
.icheckbox input[type=checkbox]:checked + .button + .text:after { -webkit-transform: translateX(100%); transform: translateX(100%); }
.icheckbox input[type=checkbox]:checked + .button .on { opacity: 1 }
```