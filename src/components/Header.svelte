<script>
  import { onMount } from 'svelte';
  import { fly, fade } from 'svelte/transition';
  import { darkMode } from '../stores/theme';
  
  export let activeSection;
  export let handleNavClick;
  
  let mobileNavOpen = false;
  let profileLoaded = false;
  
  onMount(() => {
    setTimeout(() => {
      profileLoaded = true;
    }, 500);
  });
  
  function toggleMobileNav() {
    mobileNavOpen = !mobileNavOpen;
  }
  
  function scrollToSection(id) {
    const element = document.getElementById(id);
    if (element) {
      element.scrollIntoView({ behavior: 'smooth' });
      handleNavClick(id);
    }
    if (mobileNavOpen) {
      mobileNavOpen = false;
    }
  }
</script>

<header id="header">
  <div class="d-flex flex-column">
    <div class="profile" in:fade={{ duration: 800, delay: 300 }}>
      <div class="profile-img-container">
        {#if profileLoaded}
          <img src="assets/img/profile.jpg" alt="Chris Vinson" class="img-fluid rounded-circle" in:fade={{ duration: 500 }}>
          <div class="profile-scan-effect"></div>
        {:else}
          <div class="profile-placeholder"></div>
        {/if}
      </div>
      <h1 class="text-light"><a href="index.html">Chris Vinson</a></h1>
      <h1 class="text-light"><a href="index.html">Kunnankada</a></h1>
      <div class="social-links mt-3 text-center">
        <a href="https://www.linkedin.com/in/chris-vinson-kunnankada/" class="linkedin" target="_blank" rel="noopener">
          <i class="bx bxl-linkedin"></i>
          <span class="tooltip">LinkedIn</span>
        </a>
        <a href="https://github.com/chrisvinsonk" class="github" target="_blank" rel="noopener">
          <i class="bx bxl-github"></i>
          <span class="tooltip">GitHub</span>
        </a>
        <a href="mailto:chrisvinsonk@gmail.com" class="mail">
          <i class="bx bxl-gmail"></i>
          <span class="tooltip">Email</span>
        </a>
        <a href="tel:+917483188218" class="phone">
          <i class="bx bx-phone"></i>
          <span class="tooltip">Phone</span>
        </a>
        <a href="https://www.google.com/maps?q=bengaluru,+karnataka" target="_blank" class="location" rel="noopener">
          <i class="bx bx-map"></i>
          <span class="tooltip">Location</span>
        </a>
      </div>
    </div>

    <button class="mobile-nav-toggle" on:click={toggleMobileNav} aria-label="Toggle navigation">
      <i class="bi {mobileNavOpen ? 'bi-x' : 'bi-list'}"></i>
    </button>

    <nav id="navbar" class="nav-menu navbar {mobileNavOpen ? 'mobile-nav-active' : ''}">
      <ul>
        {#each [
          { id: 'hero', icon: 'bx-home', text: 'Home' },
          { id: 'about', icon: 'bx-user', text: 'About' },
          { id: 'skills', icon: 'bx-book-content', text: 'Skills' },
          { id: 'resume', icon: 'bx-file-blank', text: 'Education and Experience' },
          { id: 'Projects', icon: 'bx-server', text: 'Projects' },
          { id: 'certifications', icon: 'bx-award', text: 'Certifications' },
          { id: 'contact', icon: 'bx-envelope', text: 'Contact' }
        ] as item, i}
          <li in:fly={{ y: 20, delay: 300 + i * 100, duration: 500 }}>
            <a 
              href="#{item.id}" 
              class="nav-link {activeSection === item.id ? 'active' : ''}" 
              on:click|preventDefault={() => scrollToSection(item.id)}
            >
              <i class="bx {item.icon}"></i> <span>{item.text}</span>
              {#if activeSection === item.id}
                <span class="active-indicator"></span>
              {/if}
            </a>
          </li>
        {/each}
      </ul>
    </nav>
  </div>
</header>

<style>
  header {
    position: fixed;
    top: 0;
    left: 0;
    bottom: 0;
    width: 300px;
    transition: all ease-in-out 0.5s;
    z-index: 9997;
    padding: 0 15px;
    background: rgba(10, 14, 23, 0.9);
    backdrop-filter: blur(10px);
    overflow-y: auto;
    border-right: 1px solid rgba(0, 255, 157, 0.1);
  }
  
  .profile {
    padding: 30px 0;
    text-align: center;
  }
  
  .profile-img-container {
    position: relative;
    width: 120px;
    height: 120px;
    margin: 0 auto;
    overflow: hidden;
    border-radius: 50%;
    border: 4px solid rgba(0, 255, 157, 0.3);
  }
  
  .profile img {
    width: 100%;
    height: 100%;
    object-fit: cover;
  }
  
  .profile-placeholder {
    width: 100%;
    height: 100%;
    background: linear-gradient(45deg, #0a0e17, #1a2436);
    animation: pulse 1.5s infinite alternate;
  }
  
  .profile-scan-effect {
    position: absolute;
    top: 0;
    left: -100%;
    width: 100%;
    height: 100%;
    background: linear-gradient(
      90deg,
      transparent,
      rgba(0, 255, 157, 0.4),
      transparent
    );
    animation: scan 3s infinite;
  }
  
  .profile h1 {
    font-size: 24px;
    margin: 0;
    padding: 0;
    font-weight: 600;
    font-family: "Poppins", sans-serif;
    margin-top: 20px;
  }
  
  .profile h1 a {
    color: #fff;
    text-decoration: none;
    transition: 0.3s;
  }
  
  .profile h1 a:hover {
    color: #00ff9d;
  }
  
  .social-links {
    margin-top: 20px;
    display: flex;
    justify-content: center;
    gap: 10px;
  }
  
  .social-links a {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 36px;
    height: 36px;
    background: rgba(255, 255, 255, 0.1);
    color: #fff;
    border-radius: 50%;
    transition: 0.3s;
    position: relative;
  }
  
  .social-links a:hover {
    background: #00ff9d;
    color: #0a0e17;
    transform: translateY(-3px);
  }
  
  .social-links a .tooltip {
    position: absolute;
    top: -30px;
    left: 50%;
    transform: translateX(-50%);
    background: rgba(0, 0, 0, 0.8);
    color: #fff;
    padding: 4px 8px;
    border-radius: 4px;
    font-size: 12px;
    opacity: 0;
    visibility: hidden;
    transition: 0.3s;
    white-space: nowrap;
  }
  
  .social-links a:hover .tooltip {
    opacity: 1;
    visibility: visible;
  }
  
  .nav-menu {
    padding-top: 30px;
  }
  
  .nav-menu * {
    margin: 0;
    padding: 0;
    list-style: none;
  }
  
  .nav-menu ul {
    display: flex;
    flex-direction: column;
    gap: 10px;
  }
  
  .nav-menu a {
    display: flex;
    align-items: center;
    color: #a8a9b4;
    padding: 12px 15px;
    margin-bottom: 8px;
    transition: 0.3s;
    font-size: 15px;
    border-radius: 8px;
    position: relative;
    text-decoration: none;
  }
  
  .nav-menu a i {
    font-size: 20px;
    margin-right: 15px;
  }
  
  .nav-menu a:hover, .nav-menu .active {
    text-decoration: none;
    color: #fff;
    background: rgba(0, 255, 157, 0.1);
  }
  
  .nav-menu a:hover i, .nav-menu .active i {
    color: #00ff9d;
  }
  
  .active-indicator {
    position: absolute;
    right: 15px;
    width: 8px;
    height: 8px;
    background: #00ff9d;
    border-radius: 50%;
    box-shadow: 0 0 10px #00ff9d;
  }
  
  .mobile-nav-toggle {
    position: fixed;
    right: 15px;
    top: 15px;
    z-index: 9998;
    border: 0;
    background: none;
    font-size: 24px;
    transition: all 0.4s;
    outline: none;
    background-color: rgba(0, 255, 157, 0.8);
    color: #0a0e17;
    width: 40px;
    height: 40px;
    display: none;
    align-items: center;
    justify-content: center;
    border-radius: 50%;
    cursor: pointer;
  }
  
  @media (max-width: 1199px) {
    header {
      left: -300px;
    }
    
    .mobile-nav-toggle {
      display: flex;
    }
    
    .mobile-nav-active {
      left: 0;
    }
    
    /* header.mobile-nav-active {
      left: 0;
    } */
  }
  
  @keyframes pulse {
    0% { opacity: 0.6; }
    100% { opacity: 1; }
  }
  
  @keyframes scan {
    0% { left: -100%; }
    100% { left: 100%; }
  }
</style>

