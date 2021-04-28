```
import gab.opencv.*;
import processing.video.*;

OpenCV opencv;
Movie movie;

void setup() {
  size(640, 480);
  opencv = new OpenCV(this, 320, 240);
  movie = new Movie(this, "fingers.mov");
  movie.loop();
}

void movieEvent(Movie m) {
  m.read();
}

void draw() {
  background(0);
  if (movie.width > 0) opencv.loadImage(movie);
  opencv.calculateOpticalFlow();

  scale(2);
  image(movie, 0, 0);

  stroke(255);
  opencv.drawOpticalFlow();
}
```