Codding time core have some function:

### Coddingtime.wait
```javascript
CT.wait('jQuery',function($){
    console.log($)
});
```
Wait `window.jQuery` exists and execute callback handler.
if time out, core will auto insert jQuery if `CT.wait._links['jQuery']` exists url when time out `CT.wait._delay`.

```javascript
CT.wait(['jQuery','CT.Watch'],function($,Wath){
    console.log($,Watch);
});
```
Wait `window.jQuery` and `window.CT.Watch` exits and execute callback handler.
if you want `CT.wait` auto insert script, please define:
```javascript
CT.wait.links['CT.Watch'] = 'https://cdn.rawgit.com/codingtimevn/jsexts/4f1282f2/src/watch.js';
```
if script in `src/` folder you can define:
```javascript
CT.wait.links['CT.Watch'] = 'watch.js';
```

### Coddingtime.require

```javascript
CT.require('jQuery','https://cdnjs.cloudflare.com/ajax/libs/jquery/3.1.0/jquery.min.js',function($){
    console.log($)
});
```
Check exists `window.jQuery` and execute callback handle.
if not exists `window.jQuery` core will insert url script and wait 'window.jQuery' loaded then execute callback handler.

```javascript
CT.require({
    'jQuery':'https://cdnjs.cloudflare.com/ajax/libs/jquery/3.1.0/jquery.min.js',
    'CT.Watch': 'watch.js'
},function($,Watch){
    console.log($,Watch);
});
```
Check exists `window.jQuery` and `window.CT.Watch`, if not exits core will insert file.