<script>
  import { onMount, onDestroy } from 'svelte';
  
  let canvas;
  let ctx;
  let animationFrameId;
  let width, height;
  
  let particles = [];
  const particleCount = 50;
  const connectionDistance = 150;
  const particleSize = 2;
  
  class Particle {
    constructor(x, y) {
      this.x = x;
      this.y = y;
      this.vx = (Math.random() - 0.5) * 0.5;
      this.vy = (Math.random() - 0.5) * 0.5;
      this.size = Math.random() * particleSize + 1;
    }
    
    update() {
      this.x += this.vx;
      this.y += this.vy;
      
      if (this.x < 0 || this.x > width) this.vx = -this.vx;
      if (this.y < 0 || this.y > height) this.vy = -this.vy;
    }
    
    draw() {
      ctx.beginPath();
      ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2);
      ctx.fillStyle = '#00ff9d';
      ctx.fill();
    }
  }
  
  function setup() {
    width = window.innerWidth;
    height = window.innerHeight;
    
    if (canvas) {
      canvas.width = width;
      canvas.height = height;
      
      particles = [];
      for (let i = 0; i < particleCount; i++) {
        const x = Math.random() * width;
        const y = Math.random() * height;
        particles.push(new Particle(x, y));
      }
    }
  }
  
  function draw() {
    if (!ctx) return;
    
    ctx.clearRect(0, 0, width, height);
    
    // Update and draw particles
    particles.forEach(particle => {
      particle.update();
      particle.draw();
    });
    
    // Draw connections
    ctx.strokeStyle = 'rgba(0, 255, 157, 0.1)';
    ctx.lineWidth = 0.5;
    
    for (let i = 0; i < particles.length; i++) {
      for (let j = i + 1; j < particles.length; j++) {
        const dx = particles[i].x - particles[j].x;
        const dy = particles[i].y - particles[j].y;
        const distance = Math.sqrt(dx * dx + dy * dy);
        
        if (distance < connectionDistance) {
          ctx.beginPath();
          ctx.moveTo(particles[i].x, particles[i].y);
          ctx.lineTo(particles[j].x, particles[j].y);
          ctx.stroke();
        }
      }
    }
    
    animationFrameId = requestAnimationFrame(draw);
  }
  
  onMount(() => {
    if (canvas) {
      ctx = canvas.getContext('2d');
      setup();
      
      window.addEventListener('resize', setup);
      animationFrameId = requestAnimationFrame(draw);
    }
  });
  
  onDestroy(() => {
    window.removeEventListener('resize', setup);
    cancelAnimationFrame(animationFrameId);
  });
</script>

<canvas bind:this={canvas} class="particle-network"></canvas>

<style>
  .particle-network {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    z-index: 1;
  }
</style>

