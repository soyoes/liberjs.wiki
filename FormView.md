### About
  * $form_view is just a super view of your xxx_view.
  * $form_view provides features to submit/validate/auto drawing a form.
  * $form_view supports variable customise as your wish

### Delegate Properties
  * formURL : server url of string
  * formMethod	: get|post|put|delete
  * formData 	: userdata of this form, values to fill in the form
  * formItems   : @see example. structure of the form

### Method
  * drawForm(target)
  * submitForm()
  * resetForm()

### Delegate methods
  * onFormError(err)
  * onFormSubmitted(res, err) 

### Example

```Javascript
//in your $conf
var $conf={
    ...
    modules : ["liber.views.formview"],
    ...
}

/**
* custom radio box. 
* this function has to obey the rules of function(options, attrs, target)
*   @param options : an array of data.
*            [{label:"label1", value:"value1"},{label:"label2", value:"value2"}, ]
*   @param attrs : form item properties.
*            name:xxxx, //required name of form item
*   @param target : where to insert this dom element.
*/
var $custom_radio = function(opts, attrs, target){
	return $sel(opts, $.extend({
		drawOption:function(el, i){
			var o = opts[i];
			el.innerHTML = "";
			$input({type:"checkbox",name:attrs.name},el);
			$div([
				$span({class:"off",html:o.label}),
				$span({class:"on",html:o.label}),
			],el).attr({class:"button"});
  			$div({class:"knob"},el);

		}
	},attrs),target);
};


var form_view = {

	name : "form_view",

	extend : "$form_view", //required! this view is extends from $form_view

	formURL		:".", //server url
	formMethod	:"POST", //how to send request to server
	formData 	:null, //userdata of this form
	formItems	:[ //delegate property, tells formview what to draw
		{
			name 	: "email",
			type 	: 'text',
			title 	: "Email:",
			validate: 'email',
		},
		{
			name 	: "pass",
			type 	: 'password',
			title 	: "Password:",
			validate: 'len:5',
		},
		{
			name 	: "gender",
			type 	: 'radio',
			title 	: "Gender:",
			options : [{label:"Male",value:1},{label:"Female",value:2}],
			validate: 'len:1',
		},
		{
			name 	: "favorite",
			type 	: 'checkbox',
			title 	: "Favorite:",
			options : [{label:"Apple",value:1},{label:"Pinapple",value:2},{label:"Banana",value:3},{label:"Kiwi",value:4}],
			validate: 'len:1:2',
		},
		{
			name 	: "country",
			type 	: 'custom_radio',
			title 	: "Country:",
			options : [{label:"Japan",value:1},{label:"China",value:2},{label:"France",value:3},{label:"America",value:4}],
		},
		{
			name 	: "desc", 
			type 	: 'textarea',
			title 	: "Description:",
		}
	],
	
	drawHeader : function(h){
		$h1("FormView example",h);
	},

	drawContent : function(wrapper, layer){
		$this.drawForm(wrapper);
	},

	drawFooter : function(f){
		$button("save", f).bind("click", $this.submitForm);
		$button("clear", f).bind("click", $this.resetForm);
	},

	/**
	* delegate method after form submited, optional
	*/
	onFormSubmited : function(res,err){

        },

    /**
    * delegate method while formview has error, optional
    */
    onFormError : function(err){

    }
}
```