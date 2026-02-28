<html lang="en">
<head>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.4.0/p5.js"></script>
    <style>
        body { margin: 0; overflow: hidden; background: #f0f0f0; }
        canvas { display: block; }
    </style>
</head>
<body>
<script>
let particles = [];
let colors = ['#FF1493', '#00BFFF', '#FFD700', '#ADFF2F', '#FF4500'];

function setup() {
  createCanvas(windowWidth, windowHeight);
  noStroke();
}

function draw() {
  // A light gray "ground" that gets stained over time
  background(240, 20); 

  // 1. Draw the Girl (Simplified Artistic Style)
  drawGirl(mouseX, mouseY);

  // 2. Handle Particle Physics
  for (let i = particles.length - 1; i >= 0; i--) {
    particles[i].update();
    particles[i].show();
    if (particles[i].finished()) {
      particles.splice(i, 1);
    }
  }

  // 3. Spray logic: Only when mouse is pressed
  if (mouseIsPressed) {
    for (let i = 0; i < 8; i++) {
      // Particles start at the nozzle of the pichkari
      particles.push(new Particle(mouseX + 60, mouseY - 45));
    }
  }

  // UI Instructions
  fill(50);
  textSize(18);
  textAlign(CENTER);
  text("Press and Hold to Spray the Pichkari!", width/2, 50);
}

function drawGirl(x, y) {
  push();
  translate(x, y);
  
  // Body (Dress)
  fill('#FF69B4');
  triangle(-20, 50, 20, 50, 0, -10);
  
  // Head
  fill('#FFE4C4');
  ellipse(0, -25, 30, 35);
  
  // Hair
  fill('#2F4F4F');
  arc(0, -30, 40, 45, PI, TWO_PI);
  
  // The Pichkari (Sprinkler)
  stroke(100);
  strokeWeight(8);
  line(0, 0, 60, -40); // The barrel
  
  // Nozzle tip
  fill(200, 0, 0);
  noStroke();
  ellipse(60, -45, 10, 10);
  
  // Hand holding it
  fill('#FFE4C4');
  ellipse(10, -5, 12, 12);
  pop();
}

class Particle {
  constructor(x, y) {
    this.x = x;
    this.y = y;
    // Directional spray: mainly shooting right and slightly up
    this.vx = random(5, 12); 
    this.vy = random(-5, 2);
    this.alpha = 255;
    this.color = color(random(colors));
    this.d = random(6, 15);
  }

  finished() {
    return this.alpha < 0;
  }

  update() {
    this.x += this.vx;
    this.y += this.vy;
    this.vy += 0.2; // Gravity makes the water arc down
    this.vx *= 0.99; // Air resistance
    this.alpha -= 4; // Fades out as it "dries"
  }

  show() {
    fill(red(this.color), green(this.color), blue(this.color), this.alpha);
    ellipse(this.x, this.y, this.d);
    
    // Add a tiny "highlight" to make particles look like wet droplets
    fill(255, this.alpha * 0.5);
    ellipse(this.x - 2, this.y - 2, this.d/3);
  }
}

function windowResized() {
  resizeCanvas(windowWidth, windowHeight);
}
</script>
</body>
</html>
