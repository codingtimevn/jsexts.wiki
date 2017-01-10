## Contents
1. [Some example](#some-example).
2. [First use](#first-use).
3. [Default options](#default-options).
4. [Custom an effect.](#custom-an-effect).
5. [Some static and public](#some-static-and-public).
6. [Events and data](#events-and-data).
7. [Import to shopify](#import-to-shopify).




###This Affix will run with a schedule. you can initialize multi affix, multi columns.
## Some example.
1. [Basic example](https://jsfiddle.net/coddingtime/nenk8obt/3/).
2. [Columns and effect Example](https://jsfiddle.net/coddingtime/6L3yaqt5/2/).
3. Master config.

### First use
1. [Insert core](../wiki/)
2. Load `affix.js`:
```javascript
CT.require('CT.Affix','affix.js',function(Affix){
   new CT.Affix(selector,[options]);
});
```
### Default options:
```javascript
CT.Affix.options = {
	hideAfter: false, //this affix will hide if have a another affix at bottom push it.
	space: 0, //Space top of this affix and top affix.
	hideParent: {}, // {selector: 'div', space: 10} find first parent and if it out of top, affix will hide at a space
	hides: [], /* example
		[
			{selector: '#id_section_1', at: 'top', space: 10},
			// hide when top of '#id_section_1' push this affix.
			{selector: '.class_section_2', at: 'bottom', space: 10}
			// hide when bottom of elements have class 'class_section_2' push this affix.
		]
		*/
	push: undefined, // selector off top affix have not hide, this affix will push selector when it begin hide.
	watch: false, // if this affix have size change anytime, set 'true' to affix working properly.
			//**** it can make your site slow.****//
	mobile: false, // Enable support affix on mobile.
	tablet: true, // Enable support affix on tablet.
	initCss: '', // Custom css will apply to element when first initialize.
	startCss: '', // Custom css will apply to element when affix begin. clear when affix end.
	hideEffect: 'slideUp' /* run Effect when this affix hide.
			slideUp
			dropUp
			dropLeft
			dropRight
			scale
			scaleDrop
			scaleY
			scaleYDrop
			paralax
			*/
}
```
### Custom an effect.
```javascript
CT.Affix.hideEffects['effectname'] = function(i){
	// this: affix instace.
	// i = 0: begin hide.
	// i = 0.5: affix is hide 50%.
	// i = 1: end hide out.
	this.element.css({
		transform: 'translateY(-'+(i*(this.rect.height + this.options.space))+'px)',
		opacity: 1 - i
	});
}
```
### Some static and public.
```javascript
//static
CT.Affix.affixs // Instances of affix had initialize.
CT.Affix.hideEffects // All effect function of hide.
CT.Affix.reset() // method reset all affix.
CT.Affix.repairColumns() // method repair all columns.
CT.Affix.setAffix()


//public of instance.
var instance = new CT.Affix([selector]);

instance.options // options of affix.
instance.rect // offset and size element.
instance.active // affix is runing.
instance.space // calculated space top affix.
instance.hides // all element will push affix.
instance.beforeAffixs // all top elements comparison this column of affix.
instance.afterAffixs // all bottom elements comparison this column of affix.
instance.element // element of affix.
instance.style // default style of element.
instance.holder // holder of affix.

instance.enable(enable) // set enable/disable (true/false) affix. return boolean.
instance.remove() // remove affix.
instance.setOption(options) // set option and refresh affix. options: object options. ex: {space: 10}
instance.reset() // clear all calculated and calculate affix.
```
### Events and data.
```javascript
//Get instance of affix from element.
var instance = jQuery([selector]).data('ctAffixInstance');
instance.setOption({space:10});

//bind event to an instance.
jQuery([selector]).bind('ct-affix-start',function(e,affix){ //affix is instance.
	console.log(affix)
});
/***** Events *****
ct-affix-start: trigger on element start fixed.
ct-affix-stop: triggler on element end fixed.
ct-affix-in: trigger on element from invisible to visible. on show
ct-affix-out: trigger on element from visible to invisible. on hide
ct-affix-remove: trigger on remove affix. return false if you want cancel remove.
*/
jQuery([selector]).bind('ct-affix-effect',function(e,affix,i){
	//trigger by step set effect.
	//i: percent of hide/show status. from 0 -> 1
	console.log(i)
});

//bind globall event
jQuery(CT.Affix).bind('add',function(e,selector,options){
	//trigger on add new affix.
	console.log(selector,options);
	// return false if you don't want add this affix.
});
jQuery(CT.Affix).bind('added',function(e,affix){
	//trigger on added new affix. affix: instance of affix.
	console.log(affix);
});
jQuery(CT.Affix).bind('remove',function(e,affix){
	//trigger on remove an affix.
	console.log(affix);
	//return false if you want cancel remove.
});
```





### Import to shopify.
This code is example import to debut theme shopify.
Create a new section with name: "coddingtime-affix.liquid".

`coddingtime-affix.liquid`
```html
{% if section.blocks.size > 0 %}
  <script type="text/javascript" src="//cdn.rawgit.com/codingtimevn/jsexts/master/src/core.js"></script>
  <script type="text/javascript">
    CT.require._rootUrl = "//cdn.rawgit.com/codingtimevn/jsexts/master/src/";
    CT.require('CT.Affix', 'affix.js', function(Affix){
        var getHides = function(s){
              s=s.split('\n');
              var hides = [];
              s.forEach(function(s){
                s = s.split(':');
                s[0] && hides.push({
                  selector: s[0],
                  space: s[1],
                  at: s[2]
                })
              });
              return hides; 
            },
            getHideParent = function(s){
              s = s.split(':');
              return {selector: s[0],space:s[1]}
            }
        ;
      {% for block in section.blocks %}
      	new Affix("{{block.settings.selector}}", {
                     hideAfter: Boolean({{block.settings.hideAfter}}),
					 hideParent: getHideParent('{{block.settings.hideParent}}'),
                     hides: getHides('{{block.settings.hides}}'),
                     push: '{{block.settings.push}}',
                     space: Number('{{block.settings.space}}'),
                     watch: Boolean({{block.settings.watch}}),
                     initCss: '{{block.settings.initCss}}',
                     startCss: '{{block.settings.startCss}}',
                     hideEffect: '{{block.settings.hideEffect}}' || 'slideUp'
        });
      {% endfor %}
    });
  </script>
<style>
  .page-container{
    -ms-transform: none;
    -webkit-transform: none;
    transform: none;
  }
</style>
{% endif %}
{% schema %}
  {
    "name": "Coddingtime Affix",
    "settings": [],
    "blocks": [ 
      {
        "type": "image",
        "name": "Assign setting",
        "settings": [
          {
            "type": "text",
            "id": "selector",
            "label": "Assign (#id,.class ...)"
          },
          {
            "type": "text",
            "id": "space",
            "label": "Space top(int)"
          },
          {
            "type": "select",
            "id": "hideEffect",
            "label": "Hide effect",
			"options":[
              {
                "label": "Slide up",
                "value": "slideUp"
              },
              {
                "label": "drop up",
                "value": "dropUp"
              },
              {
                "label": "Drop left",
                "value": "dropLeft"
              },
              {
                "label": "Drop right",
                "value": "dropRight"
              },
              {
                "label": "Scale",
                "value": "scale"
              },
              {
                "label": "Scale drop",
                "value": "scaleDrop"
              },
              {
                "label": "Scale Y",
                "value": "scaleY"
              },
              {
                "label": "Scale Y Drop",
                "value": "scaleYDrop"
              },
              {
                "label": "Paralax",
                "value": "paralax"
              }
			]
          },
          {
            "type": "text",
            "id": "push",
            "label": "When hide will push (#id,.class ...)"
          },
          {
            "type": "text",
            "id": "hideParent",
            "label": "Hide on parent (#id,.class:int)"
          },
          {
            "type": "checkbox",
            "id": "hideAfter",
            "label": "Hide on bottom"
          },
          {
            "type": "textarea",
            "id": "hides",
            "label": "Hide on settings",
			"info": "Ex: #id,.class:10 (hide on selector with 10px, breakline to add new hide selector)"
          },
          {
            "type": "textarea",
            "id": "initCss",
            "label": "Initialize css"
          },
          {
            "type": "textarea",
            "id": "startCss",
            "label": "Start fixed css"
          },
          {
            "type": "checkbox",
            "id": "watch",
            "label": "Watch size change"
          },
          {
            "type": "checkbox",
            "id": "mobile",
            "label": "Mobile suport"
          },
          {
            "type": "checkbox",
            "id": "tablet",
            "label": "Tablet suport"
          }
        ]
      }
	]
  }
{% endschema %}
```
Include this section to your layout `theme.liquid` with code `{% section 'coddingtime-affix' %}`.

Custom theme to configs affix. See [Default options](#default-options) or [Some example](#some-example).

