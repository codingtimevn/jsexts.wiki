## Contents
1. [Some example](#some-example).
2. [Fist use](#fist-use).
3. [Default options](#default-options).
4. [Custom a effect.](#custom-a-effect).
5. [Static](#some-static-method-and-static-property).
6. [Events](#events).
7. [Import to shopify](#import-to-shopify).




###This Affix will run with a schedule. you can initialize multi affix, multi columns.
## Some example.
1. [Basic example](https://jsfiddle.net/coddingtime/nenk8obt/).
2. [Columns Example](https://jsfiddle.net/coddingtime/jpe03pp2/4/).
3. [Effects example](https://jsfiddle.net/coddingtime/6L3yaqt5/1/).
4. Master config.

### Fist use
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
### Custom a effect.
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
### Some static method and static property.
```javascript
CT.Affix.affixs // Instances of affix had initialize.
CT.Affix.hideEffects // All effect function of hide.
CT.Affix.reset() // method reset all affix.
CT.Affix.repairColumns() // method repair all columns.
CT.Affix.setAffix()
```
### Events.
### Import to shopify.