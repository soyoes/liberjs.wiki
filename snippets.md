```
{

	 // Place your snippets for JavaScript here. Each snippet is defined under a snippet name and has a prefix, body and 
	 // description. The prefix is what is used to trigger the snippet and the body will be expanded and inserted. Possible variables are:
	 // $1, $2 for tab stops, ${id} and ${id:label} and ${1:label} for variables. Variables with the same id are connected.
	 // Example:
	 "Print to console": {
		"prefix": "log",
		"body": [
			"console.log('$1');",
			"$2"
		],
		"description": "Log output to console"
	},
	"$div": {
		"prefix": "$d",
		"body": [
			"$div({$1},target);"
		],
		"description": ""
	},
	"$span": {
		"prefix": "$s",
		"body": [
			"$span('$1');"
		],
		"description": ""
	},
	"$label": {
		"prefix": "$l",
		"body": [
			"$label('$1');"
		],
		"description": ""
	},
	"$ul-li": {
		"prefix": "$u",
		"body": [
			"$ul([\n\t$li({$1}),\n\t$li({$1}),\n\t$li({$1})\n],target).attr({$2});"
		],
		"description": ""
	},
	"$nav-a": {
		"prefix": "$n",
		"body": [
			"$nav([\n\t$a({$1}),\n\t$a({$1}),\n\t$a({$1})\n],target).attr({$2});"
		],
		"description": ""
	},
	"$dl-dd": {
		"prefix": "$dl",
		"body": [
			"$dl([\n\t$dd({$1}),\n\t$dd({$1}),\n\t$dd({$1})\n],target).attr({$2});"
		],
		"description": ""
	},
	"$table-tr-dd": {
		"prefix": "$dl",
		"body": [
			"$table([\n\t$tr([\n\t\t$td({$1}),\n\t\t$td({$1}),\n\t\t$td({$1})\n\t])\n],target).attr({$2});"
		],
		"description": ""
	},
	"bind": {
		"prefix": "bin",
		"body": [
			"bind('$1',function(e){\n\t$2\n})"
		],
		"description": ""
	},
	"attr": {
		"prefix": "att",
		"body": [
			"attr({$1:$2})"
		],
		"description": ""
	},
	"for-i": {
		"prefix": "fi",
		"body": [
			"for(var $1=0,o;o=$2[$1];$1++){\n$3\n}"
		],
		"description": ""
	},
	"view": {
		"prefix": "vi",
		"body": [
			"var $1_view = {\n\tname : '$1_view',\n\tonLoad : function(p){\n\t\t$this.loaded();\n\t},\n\tdrawHeader : function(h){},\n\tdrawContent : function(w,h){\n\t\t$2\n\t},\n\tdrawFooter : function(f){}\n};"
		],
		"description": ""
	},
	"list-view": {
		"prefix": "lv",
		"body": [
			"var $1_list_view = {\n\tname : '$1_list_view',\n\tonLoad : function(p){\n\t\t$this.loaded();\n\t},\n\tdrawHeader : function(h){},\n\tdrawContent : function(w,h){\n\t\t$this.list=$list_view({\n\t\t\turl : '/api/$1s$2',\n\t\t\tquery : {limit:20},\n\t\t\tsortKey : 'id',\n\t\t\tsortOrder :'desc',\n\t\t\tfields : [\n\t\t\t\t{name:'id',wrapper:'checkbox',sortable:true},\n\t\t\t\t{name:'column',title:'title',sortable:true},\n\t\t\t],\n\t\t\tperpage : 20,\n\t\t\tdelegate : $app,\n\t\t});\n\t},\n\tdrawFooter : function(f){},\n\t/* ListView delegate methods */\n\tdrawListItem : function(row,o,i){},\n\tonListLoading : function(){},\n\tonListLoaded : function(r){},\n\tonListError : function(e){},\n\tonListEmpty : function(){},\n\tonListSelect : function(e,i){},\n\tonListChecked : function(e,i){}\n};"
		],
		"description": ""
	},
	"form-view": {
		"prefix": "fv",
		"body": [
			"var $1_edit_view = {\n\tname : '$1_edit_view',\n\tonLoad : function(p){\n\t\t$this.loaded();\n\t},\n\tdrawHeader : function(h){},\n\tdrawContent : function(w,h){\n\t\t$this.form=$form_view({\n\t\t\turl : '/api/$1$2',\n\t\t\tmethod : 'POST',\n\t\t\tdata : {},\n\t\t\titems : [\n\t\t\t\t{name:'',title:'',type:'text',validate:'email',placeHolder:'Your Email'},\n\t\t\t\t{name:'',title:'',type:'password',validate:'len:6',placeHolder:'Your Pass',required:true},\n\t\t\t\t{name:'',title:'',type:'radio',options:[{label:'Male',value:1},{label:'Female',value:2}],validate:'len:1'},\n\t\t\t\t{name:'',title:'',type:'datetime',format:'yymmdd',labelStyle:'cjk',fromYear:1970,toYear:1990},\n\t\t\t\t{name:'',title:'',type:'datetime',format:'hhii',labelStyle:'cjk',step:5,fromHour:9,toHour:18},\n\t\t\t\t{name:'',title:'',type:'select',options:['Bachelor','Master','PHD']},\n\t\t\t\t{name:'',title:'',type:'checkbox',options:[{label:'Apple',value:1},{label:'Pinapple',value:2},{label:'Banana',value:3}],validate:'len:1:2',},\n\t\t\t\t{name:'',title:'',type:'autocomplete',multiple:false,url:'/api/master/schools',},\n\t\t\t\t{name:'',title:'',type:'range',min:300,max:1500,step:50,from:300,to:450,unit:'万円'},\n\t\t\t\t{name:'',title:'',type:'file',size:1,amount:2},\n\t\t\t\t{name:'',title:'',type:'textarea'},\n\t\t\t\t{name:'',title:'',type:'switch'}\n\t\t\t],\n\t\t\tdelegate : $1_edit_view,\n\t\t});\n\t},\n\tdrawFooter : function(f){},\n\t/* FormView delegate methods */\n\tdrawFormItem : function(row,o){},\n\tonFormChange : function(k,v,changes){},\n\tonFormSubmit : function(data){\n\t\treturn true;\n\t},\n\tonFormSubmmited : function(r,e){},\n\tonFormError : function(e){}\n};"
		],
		"description": ""
	}

}
```