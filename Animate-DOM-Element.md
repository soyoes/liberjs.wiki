# Animation

## Syntax

* Here is an example of throwing a ball horizontally.

```Javascript

$("#ballImage").animate({
   delay : 0,          //[optional],start right now with no delay
   duration : 1000,    //animation length = 1000ms
   delta :"bounce",    //bounce motion
   style : "easeOut",  //strong at the beginning & fade out later
   frame : 50,         //the step function will be exec every 1000ms/50=20ms 
   step: function(el, delta){ 
      //a step function that be exec many times, depends on the "frame" option.
      //@param el : this Element.
      //@param delta : a float between 0~1, the value depends on both 'delta' & 'style'
       el.style.marginTop = delta*600 + "px";
}}).animate({
   delta :"quad",    //accelerative motion
   style :"easeOut", //strong at the beginning & fade out later
   step:function(el, delta){
      el.style.marginLeft = delta*600;
      el.style.width = delta*24*10; 
}});

```

## Available Options
| Name | Desc | Default value | Requried? |
|----|----|----|----|
| delay | time delay to start | 0 | NO |
| frame | frames per second.<br>which also means the how many times does the step func should be execed. | 60 | NO |
| duration | animation length in ms | 1000 | NO |
| delta | the progress function:<br>* linear:uniform motion<br>o > > > > ><br>* quad : acceleratorx2<br>o > >> >>> >>>> >>>>><br>* quad5:acceleratorx5<br>o > >>> >>>>> >>>>>>> >>>>>>>>>>><br>* linear<br>* circ:throwing<br>o >> > ... > >> >>> >>>><br>* back:bow - arrow<br><< < o > >> >>> >>>><br>* bounce:<br>< > < > < > o > >> >>> >>>><br>* elastic:<br>< > << >> <<< >>> o > >> >>> >>>> | linear | NO |
| style |  easeIn/easeOut/easeInOut |  | NO |
| step | step/frame function | - | YES |


