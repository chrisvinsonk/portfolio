<script>
	import { onMount } from 'svelte';
	import { fade, fly } from 'svelte/transition';
	import Header from './components/Header.svelte';
	import Hero from './components/Hero.svelte';
	import About from './components/About.svelte';
	import Skills from './components/Skills.svelte';
	import Resume from './components/Resume.svelte';
	import Projects from './components/Projects.svelte';
	import Certifications from './components/Certifications.svelte';
	import Footer from './components/Footer.svelte';
	import CodeRain from './components/CodeRain.svelte';
	import { darkMode } from './stores/theme';
	
	let loaded = false;
	let activeSection = 'hero';
	
	// Simulate terminal loading
	let loadingProgress = 0;
	let loadingText = '';
	let loadingComplete = false;
	
	const loadingMessages = [
	  'Initializing system...',
	  'Loading neural networks...',
	  'Configuring AI modules...',
	  'Establishing secure connection...',
	  'Optimizing machine learning algorithms...',
	  'Rendering portfolio interface...',
	  'System ready.'
	];
	
	onMount(() => {
	  const loadingInterval = setInterval(() => {
		if (loadingProgress < loadingMessages.length) {
		  loadingText = loadingMessages[loadingProgress];
		  loadingProgress++;
		} else {
		  clearInterval(loadingInterval);
		  setTimeout(() => {
			loadingComplete = true;
			setTimeout(() => {
			  loaded = true;
			}, 500);
		  }, 1000);
		}
	  }, 500);
	  
	  // Update active section on scroll
	  const sections = ['hero', 'about', 'skills', 'resume', 'Projects', 'certifications'];
	  window.addEventListener('scroll', () => {
		const scrollPosition = window.scrollY + 200;
		
		for (const section of sections) {
		  const element = document.getElementById(section);
		  if (element) {
			const offsetTop = element.offsetTop;
			const height = element.offsetHeight;
			
			if (scrollPosition >= offsetTop && scrollPosition < offsetTop + height) {
			  activeSection = section;
			  break;
			}
		  }
		}
	  });
	});
	
	function handleNavClick(section) {
	  activeSection = section;
	}
  </script>
  
  <svelte:head>
	<title>Chris Vinson</title>
	<link href="https://fonts.googleapis.com/css?family=JetBrains+Mono:300,400,600,700&display=swap" rel="stylesheet">
	<link href="https://fonts.googleapis.com/css?family=Open+Sans:300,300i,400,400i,600,600i,700,700i|Raleway:300,300i,400,400i,500,500i,600,600i,700,700i|Poppins:300,300i,400,400i,500,500i,600,600i,700,700i" rel="stylesheet">
	<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.10.5/font/bootstrap-icons.css">
	<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/boxicons/2.1.4/css/boxicons.min.css">
  </svelte:head>
  
  <div class="app-container {$darkMode ? 'dark-mode' : ''}">
	{#if !loadingComplete}
	  <div class="terminal-loading" in:fade={{ duration: 300 }} out:fade={{ duration: 300 }}>
		<div class="terminal-window">
		  <div class="terminal-header">
			<div class="terminal-button red"></div>
			<div class="terminal-button yellow"></div>
			<div class="terminal-button green"></div>
			<div class="terminal-title">portfolio.exe</div>
		  </div>
		  <div class="terminal-body">
			<div class="terminal-content">
			  {#each loadingMessages.slice(0, loadingProgress) as message, i}
				<div class="terminal-line" in:fade={{ delay: i * 100 }}>
				  <span class="terminal-prompt">$</span> {message}
				  {#if i === loadingProgress - 1 && i !== loadingMessages.length - 1}
					<span class="terminal-cursor">_</span>
				  {/if}
				</div>
			  {/each}
			  {#if loadingProgress === loadingMessages.length}
				<div class="terminal-line success" in:fade>
				  <span class="terminal-prompt">$</span> Portfolio loaded successfully. Launching interface...
				</div>
				<div class="progress-bar">
				  <div class="progress-fill"></div>
				</div>
			  {/if}
			</div>
		  </div>
		</div>
	  </div>
	{:else if !loaded}
	  <div class="full-screen-transition" in:fade={{ duration: 300 }} out:fade={{ duration: 300 }}>
		<div class="loader"></div>
	  </div>
	{:else}
	  <CodeRain />
	  
	  <div class="layout-container" in:fade={{ duration: 800, delay: 300 }}>
		<div class="sidebar-container">
		  <div class="sidebar-content">
			<Header {activeSection} {handleNavClick} />
		  </div>
		  <!-- <div class="footer-wrapper">
			<Footer />
		  </div> -->
		</div>
		
		<div class="main-content">
		  <main id="main">
			<Hero />
			<About />
			<Skills />
			<Resume />
			<Projects />
			<Certifications />
		  </main>
		</div>
	  </div>
	{/if}
  </div>
  
  <style>
	:global(body) {
	  margin: 0;
	  padding: 0;
	  font-family: 'JetBrains Mono', monospace;
	  background-color: #0a0e17;
	  color: #e0e0e0;
	  overflow-x: hidden;
	}
	
	:global(*) {
	  box-sizing: border-box;
	}
	
	:global(section) {
	  padding: 60px 0;
	  overflow: hidden;
	}
	
	:global(.section-title) {
	  padding-bottom: 30px;
	  position: relative;
	}
	
	:global(.section-title h2) {
	  font-size: 32px;
	  font-weight: bold;
	  margin-bottom: 20px;
	  padding-bottom: 20px;
	  position: relative;
	  color: #00ff9d;
	  text-align: center;
	}
	
	:global(.section-title h2::after) {
	  content: '';
	  position: absolute;
	  display: block;
	  width: 50px;
	  height: 3px;
	  background: #00ff9d;
	  bottom: 0;
	  left: 50%;
	  transform: translateX(-50%);
	}
	
	.app-container {
	  min-height: 100vh;
	  position: relative;
	}
	
	.app-container.dark-mode {
	  background-color: #0a0e17;
	  color: #e0e0e0;
	}
	
	.layout-container {
	  display: flex;
	  min-height: 100vh;
	  position: relative;
	  z-index: 1;
	}
	
	.sidebar-container {
	  position: fixed;
	  top: 0;
	  left: 0;
	  bottom: 0;
	  width: 300px; /* Adjust based on your sidebar width */
	  display: flex;
	  flex-direction: column;
	  justify-content: space-between;
	  z-index: 2;
	  height: 100vh;
	}
	
	.sidebar-content {
	  flex-grow: 1;
	  overflow-y: auto;
	}
	
	/* .footer-wrapper {
	  margin-top: auto;
	  flex-shrink: 0;
	} */
	
	.main-content {
	  flex: 1;
	  margin-left: 300px; /* Should match sidebar width */
	  width: calc(100% - 300px); /* Full width minus sidebar */
	  min-height: 100vh;
	}
	
	.terminal-loading {
	  display: flex;
	  justify-content: center;
	  align-items: center;
	  height: 100vh;
	  width: 100%;
	  background-color: #0a0e17;
	}
	
	.terminal-window {
	  width: 600px;
	  max-width: 90%;
	  background-color: #1e1e1e;
	  border-radius: 6px;
	  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
	  overflow: hidden;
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
	  height: 300px;
	  overflow-y: auto;
	}
	
	.terminal-content {
	  font-family: 'JetBrains Mono', monospace;
	  font-size: 14px;
	  line-height: 1.6;
	  color: #ddd;
	}
	
	.terminal-line {
	  margin-bottom: 10px;
	}
	
	.terminal-prompt {
	  color: #00ff9d;
	  margin-right: 10px;
	}
	
	.terminal-cursor {
	  animation: blink 1s infinite;
	}
	
	.terminal-line.success {
	  color: #00ff9d;
	}
	
	.progress-bar {
	  height: 4px;
	  background-color: #333;
	  border-radius: 2px;
	  margin-top: 20px;
	  overflow: hidden;
	}
	
	.progress-fill {
	  height: 100%;
	  background-color: #00ff9d;
	  animation: fill 2s forwards;
	}
	
	.full-screen-transition {
	  position: fixed;
	  top: 0;
	  left: 0;
	  width: 100%;
	  height: 100%;
	  background-color: #0a0e17;
	  display: flex;
	  justify-content: center;
	  align-items: center;
	  z-index: 9999;
	}
	
	.loader {
	  border: 4px solid rgba(0, 255, 157, 0.1);
	  border-radius: 50%;
	  border-top: 4px solid #00ff9d;
	  width: 50px;
	  height: 50px;
	  animation: spin 1s linear infinite;
	}
	
	@keyframes blink {
	  0%, 100% { opacity: 1; }
	  50% { opacity: 0; }
	}
	
	@keyframes fill {
	  0% { width: 0; }
	  100% { width: 100%; }
	}
	
	@keyframes spin {
	  0% { transform: rotate(0deg); }
	  100% { transform: rotate(360deg); }
	}
	
	/* Media query for responsive layout */
	@media (max-width: 991px) {
	  .sidebar-container {
		position: static;
		width: 100%;
		height: auto;
		min-height: unset;
	  }
	  
	  .main-content {
		margin-left: 0;
		width: 100%;
	  }
	  
	  .layout-container {
		flex-direction: column;
	  }
	  
	  .sidebar-content {
		overflow-y: visible;
	  }
	  
	  /* .footer-wrapper {
		position: relative;
		margin-top: 20px;
	  } */
	}
  </style>