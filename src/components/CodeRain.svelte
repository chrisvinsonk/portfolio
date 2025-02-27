<script>
  import { onMount, onDestroy } from 'svelte';
  
  let canvas;
  let ctx;
  let animationFrameId;
  let width, height;
  
  const characters = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789<>{}[]()=+-*/!@#$%^&*~`|\\;:,.?_';
  const fontSize = 14;
  let columns;
  let drops = [];
  
  function setup() {
    width = window.innerWidth;
    height = window.innerHeight;
    
    if (canvas) {
      canvas.width = width;
      canvas.height = height;
      
      columns = Math.floor(width / fontSize);
      drops = [];
      
      for (let i = 0; i < columns; i++) {
        drops[i] = Math.floor(Math.random() * -100);
      }
    }
  }
  
  function draw() {
    if (!ctx) return;
    
    // Add semi-transparent black rectangle on top of previous frame
    ctx.fillStyle = 'rgba(10, 14, 23, 0.05)';
    ctx.fillRect(0, 0, width, height);
    
    ctx.fillStyle = '#00ff9d';
    ctx.font = `${fontSize}px 'JetBrains Mono', monospace`;
    
    for (let i = 0; i < drops.length; i++) {
      // Random character
      const text = characters.charAt(Math.floor(Math.random() * characters.length));
      
      // x = i * fontSize, y = drops[i] * fontSize
      ctx.fillText(text, i * fontSize, drops[i] * fontSize);
      
      // Sending the drop back to the top randomly after it has crossed the screen
      if (drops[i] * fontSize > height && Math.random() > 0.975) {
        drops[i] = 0;
      }
      
      // Incrementing Y coordinate
      drops[i]++;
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

<canvas bind:this={canvas} class="code-rain"></canvas>

<style>
  .code-rain {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    z-index: 0;
    opacity: 0.3;
    pointer-events: none;
  }
</style>

