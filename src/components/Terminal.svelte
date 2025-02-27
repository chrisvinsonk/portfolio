<script>
  import { onMount } from 'svelte';
  import { fade } from 'svelte/transition';
  import { marked } from 'marked';
  
  export let title = "terminal.sh";
  export let content = "";
  export let showPrompt = false;
  
  let parsedContent = "";
  let displayedContent = "";
  let contentIndex = 0;
  let typingInterval;
  let isTyping = true;
  
  onMount(() => {
    parsedContent = marked(content);
    
    typingInterval = setInterval(() => {
      if (contentIndex < parsedContent.length) {
        displayedContent += parsedContent[contentIndex];
        contentIndex++;
      } else {
        clearInterval(typingInterval);
        isTyping = false;
      }
    }, 10);
    
    return () => {
      clearInterval(typingInterval);
    };
  });
</script>

<div class="terminal-container" in:fade={{ duration: 500 }}>
  <div class="terminal-header">
    <div class="terminal-button red"></div>
    <div class="terminal-button yellow"></div>
    <div class="terminal-button green"></div>
    <div class="terminal-title">{title}</div>
  </div>
  <div class="terminal-body">
    {#if showPrompt}
      <div class="terminal-line">
        <span class="terminal-prompt">$</span> <span class="terminal-command">cat {title}</span>
      </div>
    {/if}
    <div class="terminal-content">
      {@html displayedContent}
      {#if isTyping}
        <span class="terminal-cursor">|</span>
      {/if}
    </div>
  </div>
</div>

<style>
  .terminal-container {
    background-color: #1e1e1e;
    border-radius: 10px;
    overflow: hidden;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
    border: 1px solid rgba(0, 255, 157, 0.3);
    margin-bottom: 30px;
    height: 100%;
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
    height: calc(100% - 40px);
    overflow-y: auto;
  }
  
  .terminal-line {
    font-family: 'JetBrains Mono', monospace;
    font-size: 14px;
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
  
  .terminal-content {
    font-family: 'JetBrains Mono', monospace;
    font-size: 14px;
    line-height: 1.6;
    color: #ddd;
  }
  
  .terminal-content :global(h1),
  .terminal-content :global(h2),
  .terminal-content :global(h3) {
    color: #00ff9d;
    margin-top: 20px;
    margin-bottom: 10px;
  }
  
  .terminal-content :global(h1) {
    font-size: 24px;
  }
  
  .terminal-content :global(h2) {
    font-size: 20px;
  }
  
  .terminal-content :global(h3) {
    font-size: 18px;
  }
  
  .terminal-content :global(p) {
    margin-bottom: 15px;
  }
  
  .terminal-content :global(ul),
  .terminal-content :global(ol) {
    padding-left: 20px;
    margin-bottom: 15px;
  }
  
  .terminal-content :global(li) {
    margin-bottom: 5px;
  }
  
  .terminal-content :global(code) {
    background-color: rgba(255, 255, 255, 0.1);
    padding: 2px 5px;
    border-radius: 3px;
    font-family: 'JetBrains Mono', monospace;
  }
  
  .terminal-cursor {
    display: inline-block;
    width: 2px;
    background-color: #00ff9d;
    animation: blink 1s infinite;
    margin-left: 2px;
  }
  
  @keyframes blink {
    0%, 100% { opacity: 1; }
    50% { opacity: 0; }
  }
</style>

