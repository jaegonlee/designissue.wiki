```
var capture;

function setup() {
    capture = createCapture(VIDEO);
    createCanvas(640, 480);
    capture.hide();
}

function draw() {
    image(capture, 0, 0);
}
```
