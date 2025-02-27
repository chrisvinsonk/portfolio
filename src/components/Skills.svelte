<script>
  import { onMount } from 'svelte';
  import { fade, fly } from 'svelte/transition';
  
  let isVisible = false;
  let observer;
  let skillsSection;
  
  const languages = [
    { name: "Python", logo: "assets/img/python-logo.png" },
    { name: "Java", logo: "assets/img/java-logo.png" },
    { name: "C++", logo: "assets/img/c-logo.png" },
    { name: "SQL", logo: "assets/img/sql-logo.png" },
    { name: "HTML", logo: "assets/img/html-logo.png" },
    { name: "BASH scripting", logo: "assets/img/bash-logo.png" }
  ];
  
  const skills = [
    { name: "Machine Learning", logo: "assets/img/machine-learning-logo.png" },
    { name: "LLMs", logo: "assets/img/llm-logo.png" },
    { name: "Data Analysis", logo: "assets/img/data-analysis-logo.png" },
    { name: "Power BI", logo: "assets/img/power-bi-logo.png" },
    { name: "Cloud Computing", logo: "assets/img/cloud-logo.png" },
    { name: "Web Development", logo: "assets/img/web-development-logo.png" }
  ];
  
  onMount(() => {
    observer = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          isVisible = true;
          observer.unobserve(entry.target);
        }
      });
    }, { threshold: 0.2 });
    
    if (skillsSection) {
      observer.observe(skillsSection);
    }
    
    return () => {
      if (observer && skillsSection) {
        observer.unobserve(skillsSection);
      }
    };
  });
</script>

<section id="skills" class="skills" bind:this={skillsSection}>
  <div class="container">
    <div class="section-title" in:fade={{ duration: 800, delay: 200 }}>
      <h2>Skills</h2>
    </div>
    
    {#if isVisible}
      <div class="skills-container">
        <div class="skills-column" in:fly={{ y: 50, duration: 800, delay: 300 }}>
          <div class="skills-header">
            <div class="terminal-prompt">$</div>
            <h3>Languages</h3>
          </div>
          <ul class="skill-list">
            {#each languages as language, i}
              <li in:fly={{ y: 20, duration: 500, delay: 400 + i * 100 }}>
                <div class="skill-item">
                  <div class="skill-logo-container">
                    <img src={language.logo || "/placeholder.svg"} alt={`${language.name} logo`} class="skill-logo">
                    <div class="skill-logo-glow"></div>
                  </div>
                  <span class="skill-name">{language.name}</span>
                  <div class="skill-bar">
                    <div class="skill-progress" style="width: 100%"></div>
                  </div>
                </div>
              </li>
            {/each}
          </ul>
        </div>
        
        <div class="skills-column" in:fly={{ y: 50, duration: 800, delay: 500 }}>
          <div class="skills-header">
            <div class="terminal-prompt">$</div>
            <h3>Skills</h3>
          </div>
          <ul class="skill-list">
            {#each skills as skill, i}
              <li in:fly={{ y: 20, duration: 500, delay: 600 + i * 100 }}>
                <div class="skill-item">
                  <div class="skill-logo-container">
                    <img src={skill.logo || "/placeholder.svg"} alt={`${skill.name} logo`} class="skill-logo">
                    <div class="skill-logo-glow"></div>
                  </div>
                  <span class="skill-name">{skill.name}</span>
                  <div class="skill-bar">
                    <div class="skill-progress" style="width: 100%"></div>
                  </div>
                </div>
              </li>
            {/each}
          </ul>
        </div>
      </div>
    {/if}
  </div>
</section>

<style>
  .skills {
    padding: 80px 0;
    background-color: #0a0e17;
    position: relative;
  }
  
  .skills::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: radial-gradient(circle at center, rgba(0, 255, 157, 0.05) 0%, transparent 70%);
    pointer-events: none;
  }
  
  .container {
    max-width: 1140px;
    margin: 0 auto;
    padding: 0 15px;
  }
  
  .skills-container {
    display: flex;
    flex-wrap: wrap;
    margin: 0 -15px;
  }
  
  .skills-column {
    width: 50%;
    padding: 0 15px;
  }
  
  .skills-header {
    display: flex;
    align-items: center;
    margin-bottom: 20px;
  }
  
  .terminal-prompt {
    color: #00ff9d;
    font-size: 24px;
    margin-right: 10px;
    font-family: 'JetBrains Mono', monospace;
  }
  
  .skills-header h3 {
    color: #fff;
    font-size: 24px;
    margin: 0;
  }
  
  .skill-list {
    list-style: none;
    padding: 0;
    margin: 0;
  }
  
  .skill-item {
    display: flex;
    align-items: center;
    margin-bottom: 20px;
    padding: 15px;
    background: rgba(30, 30, 30, 0.5);
    border-radius: 8px;
    border: 1px solid rgba(0, 255, 157, 0.1);
    transition: all 0.3s;
  }
  
  .skill-item:hover {
    transform: translateY(-5px);
    box-shadow: 0 10px 20px rgba(0, 0, 0, 0.2);
    border-color: rgba(0, 255, 157, 0.3);
    background: rgba(30, 30, 30, 0.8);
  }
  
  .skill-logo-container {
    position: relative;
    width: 40px;
    height: 40px;
    margin-right: 15px;
    display: flex;
    align-items: center;
    justify-content: center;
  }
  
  .skill-logo {
    width: 100%;
    height: 100%;
    object-fit: contain;
    z-index: 1;
  }
  
  .skill-logo-glow {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: radial-gradient(circle, rgba(0, 255, 157, 0.3) 0%, transparent 70%);
    filter: blur(5px);
    opacity: 0;
    transition: opacity 0.3s;
    z-index: 0;
  }
  
  .skill-item:hover .skill-logo-glow {
    opacity: 1;
  }
  
  .skill-name {
    flex: 1;
    font-size: 16px;
    font-weight: 500;
    color: #fff;
  }
  
  .skill-bar {
    width: 100px;
    height: 6px;
    background: rgba(255, 255, 255, 0.1);
    border-radius: 3px;
    overflow: hidden;
    margin-left: 15px;
  }
  
  .skill-progress {
    height: 100%;
    background: linear-gradient(90deg, #00ff9d, #00b8ff);
    border-radius: 3px;
    position: relative;
    animation: fillBar 1.5s ease-out forwards;
  }
  
  @keyframes fillBar {
    0% { width: 0; }
  }
  
  @media (max-width: 992px) {
    .skills-column {
      width: 100%;
      margin-bottom: 30px;
    }
  }
</style>

