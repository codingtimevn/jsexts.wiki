## Some example.
1. Basic example.
2. Multi affix example.
3. Columns Example.
4. Effects example.
5. Master config.

### Fist use
1. [Insert core](../wiki/)
2. Load `affix.js`:
```javascript
CT.require('CT.Affix','affix.js',function(Affix){
   new CT.Affix(selector,[options]);
});
```
3. Default options:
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
                                 paralax"
                             */
}
```
`asdfgasdfasd`