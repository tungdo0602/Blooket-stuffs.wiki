# Welcome to the Blooket-stuffs wiki!

## How to debug function
### To find some hack (like swap,...), you need to find it's set value and things. So you can do it by patch the function and force it log value.
#### Example
```js
if(!typeof oldsv){
    const oldsv = getStateNode().props.liveGameController.setVal;
}
getStateNode().props.liveGameController.setVal = function(e,t){
    console.log(e)
    console.log(t)
    return oldsv.apply(this, arguments)
}
```