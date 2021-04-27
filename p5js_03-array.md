### 배열 Array


```
var x = []; // 위치
var y = [];
var vx = []; // 속도 (velocity)
var vy = [];
var r = [];
var no = 100;
function setup() {
  createCanvas(400, 400);
  for (var i = 0; i < no; i++) {
    x[i] = 200;
    y[i] = 200;
    vx[i] = random(-2, 2);
    vy[i] = random(-2, 2);
    r[i] = random(10, 20);
  }
  background(0);
}
function draw() {
  noStroke();
  fill(0, 0, 0, 10);
  rect(0, 0, width, height);
  fill(255);
  for (var i = 0; i < no; i++) {
    x[i] = x[i] + vx[i]; // 위치 = 위치 + 속도 
    y[i] = y[i] + vy[i];
    if (x[i] > 400 - r[i]) {
      vx[i] = vx[i] * -1;
    }
    if (x[i] < 0 + r[i]) {
      vx[i] = vx[i] * -1;
    }
    if (y[i] > 400 - r[i]) {
      vy[i] = vy[i] * -1;
    }
    if (y[i] < 0 + r[i]) {
      vy[i] = vy[i] * -1;
    }
    ellipse(x[i], y[i], r[i] * 2, r[i] * 2);
  }
}
```