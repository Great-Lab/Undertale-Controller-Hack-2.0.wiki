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
**onmistake**
```js
console.menucontroller.onmistake = function() {
   console.log("There's an error!");
}
```
**color**
```js
console.log(console.menucontroller.color('Hello!', 'red'));
```
**bold**
```js
console.log(console.menucontroller.bold("Hello!"));
```
**onkeydown**
```js
console.menucontroller.onkeydown(function() {
console.log("Hello!");
});
```
**addCommand**
```js
console.menucontroller.addCommand("command", function() {
   console.log("Hello World!");
});
```
**backHome**
```js
console.menucontroller.backHome();
```
**createSection**
```js
console.menucontroller.createSection("Section_Name");
```
**getFileData**
```js
console.log(console.menucontroller.getFileData('text.txt');
```