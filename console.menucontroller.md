# console.menucontroller
**oncommand**
```js
console.menucontroller.oncommand // A function that runs everytime a message is sent

// Example:
var commandsSent = [];
console.menucontroller.oncommand = function() {
   commandsSent.push(console.cmd);
   console.log(commandsSent);
}
```