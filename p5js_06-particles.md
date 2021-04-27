```
var b = [];

function setup() {
  createCanvas(600, 600);
}

function draw() {
  background(0);
  noStroke();

  b.push(new Particle(mouseX, mouseY));
  //print(b.length);
  for (var i = 0; i < b.length; i++) {
    if (b[i].isAlive() == false) {
      b.splice(i, 1);
    }
  }

  for (var i = 0; i < b.length; i++) {
    b[i].move();
    b[i].draw();
  }
}

function add(a, b) {
  var c = a + b;
  return c;
}


class Particle {
  constructor(posX, posY) { // 생성자 함수
    this.x = posX; // property, 속성 
    this.y = posY;
    this.vx = random(-1, 1);
    this.vy = random(-1, 1);
    this.ay = -0.01;
    this.r = random(5, 10);
    this.life = 255;
  }
  move() { // 메서드 (함수)
    this.vy = this.vy + this.ay; // 속도 = 속도 + 가속도
    this.x = this.x + this.vx;
    this.y = this.y + this.vy;
    this.life = this.life - 1;
  }

  draw() { // 메서드
    fill(255, this.life);
    ellipse(this.x, this.y, this.r * 2, this.r * 2);
  }

  isAlive() { // 
    if (this.life > 0) {
      return true;
    } else {
      return false;
    }
  }
}
```