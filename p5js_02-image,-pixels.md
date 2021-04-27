### Images

```
let img;

function setup() {
  createCanvas(720, 400);
  img = loadImage('assets/moonwalk.jpg');
}

function draw() {
  image(img, 0, 0);
  image(img, 0, height / 2, img.width / 2, img.height / 2);
}
```


```
let img;

function setup() {
  createCanvas(600, 600);
  img = loadImage("pearl.jpg");
}

function draw() {
  noStroke();
  for (let y = 0; y < 60; y++) {
    for (let x = 0; x < 60; x++) {
      let c = img.get(x * 10, y * 10);
      fill(c);
      rect(x * 10, y * 10, 10, 10);
    }
  }
}
```

```
let img;

function setup() {
  createCanvas(600, 600);
  img = loadImage("pearl.jpg");
  ellipseMode(CORNER);
}

function draw() {
  background(0);
  noStroke();
  for (let y = 0; y < 60; y++) {
    for (let x = 0; x < 60; x++) {
      let c = img.get(x * 10, y * 10);
      let size = red(c) / 25.5; // 0~255 -> 0~10
      fill(255);
      ellipse(x * 10, y * 10, size, size); // 10 x 10
    }
  }
}
```