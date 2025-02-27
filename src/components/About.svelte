<script>
  import { onMount } from 'svelte';
  import { fade, fly } from 'svelte/transition';
  import Terminal from './Terminal.svelte';
  
  let isVisible = false;
  let observer;
  let aboutSection;
  
  onMount(() => {
    observer = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          isVisible = true;
          observer.unobserve(entry.target);
        }
      });
    }, { threshold: 0.2 });
    
    if (aboutSection) {
      observer.observe(aboutSection);
    }
    
    return () => {
      if (observer && aboutSection) {
        observer.unobserve(aboutSection);
      }
    };
  });
</script>

<section id="about" class="about" bind:this={aboutSection}>
  <div class="container">
    <div class="section-title" in:fade={{ duration: 800, delay: 200 }}>
      <h2>About</h2>
    </div>
    
    {#if isVisible}
      <div class="row">
        <div class="col-lg-6" in:fly={{ x: -50, duration: 800, delay: 300 }}>
          <div class="about-img-container">
            <img src="assets/img/about.jpg" class="about-img" alt="Chris Vinson Kunnankada">
            <div class="scan-line"></div>
            <div class="corner-tl"></div>
            <div class="corner-tr"></div>
            <div class="corner-bl"></div>
            <div class="corner-br"></div>
          </div>
        </div>
        
        <div class="col-lg-6" in:fly={{ x: 50, duration: 800, delay: 500 }}>
          <Terminal 
            title="about.md" 
            content={`
# Profile

Chris Vinson Kunnankada here! I'm a recent Artificial Intelligence and Machine Learning graduate with expertise in Python, Java, SQL, and AWS. 

## Experience

I've worked on innovative projects, while leveraging my software development, machine learning and deep learning skills. 

## Passion

Passionate about tech, I'm always eager to take on new challenges.

Let's connect!
            `}
          />
        </div>
      </div>
    {/if}
  </div>
</section>

<style>
  .about {
    padding: 80px 0;
    background-color: #0f1624;
  }
  
  .container {
    max-width: 1140px;
    margin: 0 auto;
    padding: 0 15px;
  }
  
  .row {
    display: flex;
    flex-wrap: wrap;
    margin: 0 -15px;
  }
  
  .col-lg-6 {
    width: 50%;
    padding: 0 15px;
  }
  
  .about-img-container {
    position: relative;
    border: 2px solid #00ff9d;
    padding: 10px;
    border-radius: 5px;
    overflow: hidden;
    margin-bottom: 30px;
  }
  
  .about-img {
    width: 100%;
    height: auto;
    display: block;
    border-radius: 3px;
    filter: brightness(0.9) contrast(1.1);
  }
  
  .scan-line {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 2px;
    background-color: rgba(0, 255, 157, 0.5);
    box-shadow: 0 0 10px rgba(0, 255, 157, 0.8);
    animation: scan 3s linear infinite;
  }
  
  .corner-tl, .corner-tr, .corner-bl, .corner-br {
    position: absolute;
    width: 20px;
    height: 20px;
    border-color: #00ff9d;
    border-style: solid;
  }
  
  .corner-tl {
    top: 0;
    left: 0;
    border-width: 2px 0 0 2px;
  }
  
  .corner-tr {
    top: 0;
    right: 0;
    border-width: 2px 2px 0 0;
  }
  
  .corner-bl {
    bottom: 0;
    left: 0;
    border-width: 0 0 2px 2px;
  }
  
  .corner-br {
    bottom: 0;
    right: 0;
    border-width: 0 2px 2px 0;
  }
  
  @keyframes scan {
    0% { top: 0; }
    100% { top: 100%; }
  }
  
  @media (max-width: 992px) {
    .col-lg-6 {
      width: 100%;
    }
  }
</style>

