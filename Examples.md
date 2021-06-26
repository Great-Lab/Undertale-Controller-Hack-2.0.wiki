# Main example
```js
console.log("Hello World! Gold: "+console.UndertaleController.undertale.gold) // Prints gold

console.menucontroller.createSection(console.menucontroller.bold(console.menucontroller.color("red", "Example Menu\n")+console.menucontroller.color("darkred", "close")+console.menucontroller.color("yellow", " Closes application")));
console.menucontroller.addCommand('close', function() {
    console.menucontroller.exit();
});

console.menucontroller.onkeydown(function() {
   console.log("Hello!");
});
```