

```Javascript
//in your $conf
var $conf={
    ...
    modules : ["liber.views.formview"],
    ...
}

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
		$button("save", f).bind("click", $this.formSubmit);
		$button("clear", f).bind("click", $this.formReset);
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