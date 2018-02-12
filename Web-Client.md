# Web
As of writing, the only class in the web client is the Alien class which generates a cube at the supplied location and of the supplied color. Here is how to use it:

To create:
```javascript
//x and y spawn locations as well as color
var x = 0;
var y = 0;
var c = 0x58D68D; //green

var myAlien = new alien(c, x, y);
```

To move:
```javascript
//supply two values, it will move this much, not go to this location, this may change later
myAlien.move(1,1);
```

To kill:
```javascript
//removes alien from scene
myAlien.kill();
```