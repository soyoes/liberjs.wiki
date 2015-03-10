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

### CSS

#### Common styles.

```CSS

/*The outer frame of the form*/
form {}
form *{position:relative;}

/*The inner frame of the form*/
form ul{width:600px;margin:auto;position:relative;display:table;}

/*Rows of the form*/
form li{width:100%;height:44px;line-height:44px;display:table-row;position:relative;}
form li>*{display:table-cell;height:100%;line-height:44px;position:relative;}

/*Label box*/
form h4{margin:0;clear:none;width:120px;text-align:right;padding:0;padding-right:20px;background-color:transparent;vertical-align:top;}
/*Label box with required mark*/
form .required h4:before{content:"*",color:red;}

/*Value box*/
form li > div{width:340px;} 

/*Input tags*/
form input[type="text"],form input[type="password"]{height:36px;outline:none;line-height:36px;width:300px;background-color:#EEF1F3;margin:0;border:0;padding-left:10px;}

/*select tags*/
form select{height:36px;outline:none;}

/*textarea tags*/
form textarea{outline:none;background-color:#EEF1F3;width:300px;min-height:80px;margin-top:10px;}

/*Error messages : we use <i> to show messages*/
form i{color:red;width:100px;line-height:20px;text-align:left;}

/*Error message rows, if there is error in a row, the row(<li>) becomes to li.error */
form .error {}
form .error input[type="text"],
form .error input[type="password"],
form .error textarea{border:1px solid red;}
form .error select{}
form .error[type="checkbox"] div,
form .error[type="radio"] div{outline:1px dashed red;}
```

#### Custom tags / form items.
```CSS
form li[type="custom_radio"] label {width:120px;height:36px;position:relative;display:inline-block;padding:0 !important;overflow:hidden;
		margin-left:10px;margin-right:10px;border-radius:18px;border:1px solid #CCC;}
form li[type="custom_radio"] label input{display:block;position:absolute;z-index:0;opacity:0;margin:0;}
form li[type="custom_radio"] label .button{position:absolute;width:240px;height:100%;z-index:1;margin:0;padding:0;}
form li[type="custom_radio"] label span{line-height:36px;height:36px;margin:0;padding:0;width:50%;display:block;float:left;background-color:gray;text-align:right;padding-right:20px;box-sizing:border-box;}
form li[type="custom_radio"] label span.on{width:50%;display:inline-block;background-color:green;text-align:left;padding-left:20px;color:white;}
form li[type="custom_radio"] label .knob{position:absolute;width:20px;height:20px;background-color:white;border-radius:10px;
		z-index:2;top:8px;left:8px;}	
form li[type="custom_radio"] input:checked + .button { transform: translateX(-120px); -webkit-transform: translateX(-120px); }

form li[type="custom_radio"] input:checked + .button + .knob{transform: translateX(84px); -webkit-transform: translateX(86px);}

```