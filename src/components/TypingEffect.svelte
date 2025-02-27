<script>
  import { onMount, onDestroy } from 'svelte';
  
  export let phrases = [];
  export let typeSpeed = 100;
  export let backSpeed = 50;
  export let backDelay = 1000;
  export let loop = true;
  
  let currentText = '';
  let currentPhraseIndex = 0;
  let isDeleting = false;
  let typingTimeout;
  
  function type() {
    const currentPhrase = phrases[currentPhraseIndex];
    
    if (isDeleting) {
      currentText = currentPhrase.substring(0, currentText.length - 1);
    } else {
      currentText = currentPhrase.substring(0, currentText.length + 1);
    }
    
    let typingDelay = isDeleting ? backSpeed : typeSpeed;
    
    if (!isDeleting && currentText === currentPhrase) {
      // Pause at end of typing
      typingDelay = backDelay;
      isDeleting = true;
    } else if (isDeleting && currentText === '') {
      isDeleting = false;
      currentPhraseIndex = (currentPhraseIndex + 1) % phrases.length;
      
      if (!loop && currentPhraseIndex === 0) {
        return;
      }
    }
    
    typingTimeout = setTimeout(type, typingDelay);
  }
  
  onMount(() => {
    if (phrases.length > 0) {
      type();
    }
  });
  
  onDestroy(() => {
    clearTimeout(typingTimeout);
  });
</script>

<span class="typing-text">{currentText}<span class="cursor">|</span></span>

<style>
  .typing-text {
    display: inline-block;
    color: #00ff9d;
    font-weight: 600;
  }
  
  .cursor {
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

