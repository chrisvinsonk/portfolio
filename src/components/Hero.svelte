<script>
  import { onMount } from 'svelte';
  import { fade, fly } from 'svelte/transition';
  import TypingEffect from './TypingEffect.svelte';
  import ParticleNetwork from './ParticleNetwork.svelte';
  
  let showScrollIndicator = false;
  
  onMount(() => {
    setTimeout(() => {
      showScrollIndicator = true;
    }, 2000);
  });
  
  function scrollToAbout() {
    const aboutSection = document.getElementById('about');
    if (aboutSection) {
      aboutSection.scrollIntoView({ behavior: 'smooth' });
    }
  }
</script>

<section id="hero" class="d-flex flex-column justify-content-center align-items-center">
  <ParticleNetwork />
  
  <div class="hero-container" in:fade={{ duration: 1000, delay: 500 }}>
    <div class="terminal-frame">
      <div class="terminal-header">
        <div class="terminal-button red"></div>
        <div class="terminal-button yellow"></div>
        <div class="terminal-button green"></div>
        <div class="terminal-title">chris_vinson.sh</div>
      </div>
      <div class="terminal-body">
        <div class="terminal-line">
          <span class="terminal-prompt">$</span> <span class="terminal-command">whoami</span>
        </div>
        <div class="terminal-response">
          <h1 in:fly={{ y: 20, duration: 800 }}>Chris Vinson Kunnankada</h1>
        </div>
        
        <div class="terminal-line">
          <span class="terminal-prompt">$</span> <span class="terminal-command">cat skills.txt</span>
        </div>
        <div class="terminal-response">
          <p><TypingEffect 
            phrases={[
              "I'm a Developer", 
              "I'm a Problem Solver", 
              "I'm a Machine Learning Enthusiast", 
              "I'm a Curious Learner"
            ]} 
            typeSpeed={100} 
            backSpeed={50} 
            backDelay={1000} 
            loop={true} 
          /></p>
        </div>
        
        <div class="terminal-line">
          <span class="terminal-prompt">$</span> <span class="terminal-command">cat resume.pdf</span>
        </div>
        <div class="terminal-response">
          <div class="mt-4">
            <a 
              href="https://github.com/chrisvinsonk/resume/blob/main/Chris_Resume.pdf" 
              target="_blank" 
              rel="noopener"
              download="Chris_Vinson_Resume.pdf" 
              class="btn-resume"
            >
              <span class="btn-text">Download Resume</span>
              <span class="btn-icon">
                <i class="bi bi-download"></i>
              </span>
            </a>
          </div>
        </div>
      </div>
    </div>
  </div>
  
  <!-- {#if showScrollIndicator}
    <button 
      id="scroll-indicator" 
      class="scroll-indicator" 
      aria-label="Scroll to next section"
      on:click={scrollToAbout}
      in:fade={{ duration: 500 }}
    >
      <div class="mouse">
        <div class="wheel"></div>
      </div>
      <div class="arrow">
        <span></span>
      </div>
    </button>
  {/if} -->
</section>

<style>
  #hero {
    width: 100%;
    height: 100vh;
    background: linear-gradient(rgba(5, 13, 24, 0.9), rgba(5, 13, 24, 0.9)), url("assets/img/hero-bg.jpg") center;
    background-size: cover;
    position: relative;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    padding: 0 30px;
    overflow: hidden;
  }
  
  .hero-container {
    position: relative;
    z-index: 2;
    max-width: 700px;
    width: 100%;
  }
  
  .terminal-frame {
    background-color: #1e1e1e;
    border-radius: 10px;
    overflow: hidden;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
    border: 1px solid rgba(0, 255, 157, 0.3);
  }
  
  .terminal-header {
    background-color: #323232;
    padding: 10px;
    display: flex;
    align-items: center;
  }
  
  .terminal-button {
    width: 12px;
    height: 12px;
    border-radius: 50%;
    margin-right: 8px;
  }
  
  .terminal-button.red { background-color: #ff5f56; }
  .terminal-button.yellow { background-color: #ffbd2e; }
  .terminal-button.green { background-color: #27c93f; }
  
  .terminal-title {
    margin-left: 10px;
    font-size: 14px;
    color: #ddd;
  }
  
  .terminal-body {
    padding: 20px;
  }
  
  .terminal-line {
    font-family: 'JetBrains Mono', monospace;
    font-size: 16px;
    margin-bottom: 10px;
    display: flex;
    align-items: center;
  }
  
  .terminal-prompt {
    color: #00ff9d;
    margin-right: 10px;
  }
  
  .terminal-command {
    color: #ddd;
  }
  
  .terminal-response {
    margin-bottom: 20px;
    padding-left: 25px;
  }
  
  .terminal-response h1 {
    font-size: 32px;
    font-weight: 700;
    color: #00ff9d;
    margin-bottom: 10px;
    font-family: "Poppins", sans-serif;
  }
  
  .terminal-response p {
    font-size: 20px;
    color: #fff;
    margin-bottom: 10px;
    display: flex;
    align-items: center;
  }
  
  .btn-resume {
    display: inline-flex;
    align-items: center;
    background: transparent;
    color: #00ff9d;
    border: 2px solid #00ff9d;
    padding: 10px 20px;
    border-radius: 50px;
    font-weight: 600;
    transition: all 0.3s;
    text-decoration: none;
    position: relative;
    overflow: hidden;
  }
  
  .btn-resume::before {
    content: '';
    position: absolute;
    top: 0;
    left: -100%;
    width: 100%;
    height: 100%;
    background: linear-gradient(90deg, transparent, rgba(0, 255, 157, 0.2), transparent);
    transition: 0.5s;
  }
  
  .btn-resume:hover {
    background: rgba(0, 255, 157, 0.1);
    box-shadow: 0 0 20px rgba(0, 255, 157, 0.5);
    transform: translateY(-3px);
  }
  
  .btn-resume:hover::before {
    left: 100%;
  }
  
  .btn-icon {
    margin-left: 10px;
  }
  
  /* .scroll-indicator {
    position: absolute;
    bottom: 30px;
    left: 50%;
    transform: translateX(-50%);
    display: flex;
    flex-direction: column;
    align-items: center;
    background: transparent;
    border: none;
    cursor: pointer;
    z-index: 2;
  }
  
  .mouse {
    width: 30px;
    height: 50px;
    border: 2px solid #00ff9d;
    border-radius: 20px;
    display: flex;
    justify-content: center;
    margin-bottom: 5px;
  }
  
  .wheel {
    width: 4px;
    height: 8px;
    background: #00ff9d;
    border-radius: 2px;
    margin-top: 10px;
    animation: scroll 1.5s infinite;
  }
  
  .arrow span {
    display: block;
    width: 10px;
    height: 10px;
    border-bottom: 2px solid #00ff9d;
    border-right: 2px solid #00ff9d;
    transform: rotate(45deg);
    margin: -5px;
    animation: arrow 1.5s infinite;
  } */
  
  @keyframes scroll {
    0% { transform: translateY(0); opacity: 1; }
    50% { transform: translateY(10px); opacity: 0.5; }
    100% { transform: translateY(0); opacity: 1; }
  }
  
  @keyframes arrow {
    0% { opacity: 0; }
    50% { opacity: 1; }
    100% { opacity: 0; }
  }
  
  @media (max-width: 768px) {
    .terminal-response h1 {
      font-size: 28px;
    }
    
    .terminal-response p {
      font-size: 18px;
    }
  }
</style>

