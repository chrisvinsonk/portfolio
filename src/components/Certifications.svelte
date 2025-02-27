<script>
  import { onMount } from 'svelte';
  import { fade, fly } from 'svelte/transition';
  
  let isVisible = false;
  let observer;
  let certificationsSection;
  
  const certifications = [
    {
      name: "Introduction to Cloud",
      org: "IBM",
      logo: "assets/img/ibm-logo.png",
      link: "https://courses.cognitiveclass.ai/certificates/5741e034af00409da58e5ce3d32f2a47"
    },
    {
      name: "Microsoft Azure Essentials",
      org: "Great Learning",
      logo: "assets/img/great-learning-logo.png",
      link: "https://olympus.mygreatlearning.com/courses/10922/certificate"
    },
    {
      name: "AWS Fundamentals",
      org: "Simplilearn",
      logo: "assets/img/simplilearn-logo.png",
      link: "https://www.simplilearn.com/skillup-certificate-landing?token=eyJjb3Vyc2VfaWQiOiIyMDA5IiwiY2VydGlmaWNhdGVfdXJsIjoiaHR0cHM6XC9cL2NlcnRpZmljYXRlcy5zaW1wbGljZG4ubmV0XC9zaGFyZVwvdGh1bWJfNzM1NDQxN18xNzI1NjQzMTA3LnBuZyIsInVzZXJuYW1lIjoiQ2hyaXMgVmluc29uIEt1bm5hbmthZGEifQ%3D%3D&referrer=https%3A%2F%2Flms.simplilearn.com%2Fcourses%2F4620%2FGetting-Started-with-AWS-Services-Fundamentals-for-Beginners%2Fcertificate%2Fdownload-skillup&%24web_only=true"
    },
    {
      name: "Introduction to Cybersecurity",
      org: "Cisco",
      logo: "assets/img/cisco-logo.png",
      link: "https://www.credly.com/badges/00b95329-f41f-4cbd-8aeb-8d8892834439/public_url"
    },
    {
      name: "Network Defense Essentials",
      org: "EC-Council",
      logo: "assets/img/ec-council-logo.png",
      link: "https://codered.eccouncil.org/certificate/c5f96eed-d8c6-468f-aad7-ca5dd11264f4?logged=false"
    },
    {
      name: "Introduction to Machine Learning",
      org: "NPTEL",
      logo: "assets/img/nptel-logo.png",
      link: "https://onlinecourses.nptel.ac.in/noc24_cs101/preview?user_email=chrisvinsonk@gmail.com"
    }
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
    
    if (certificationsSection) {
      observer.observe(certificationsSection);
    }
    
    return () => {
      if (observer && certificationsSection) {
        observer.unobserve(certificationsSection);
      }
    };
  });
</script>

<section id="certifications" class="certifications" bind:this={certificationsSection}>
  <div class="container">
    <div class="section-title" in:fade={{ duration: 800, delay: 200 }}>
      <h2>Certifications</h2>
    </div>
    
    {#if isVisible}
      <div class="terminal-frame" in:fade={{ duration: 800, delay: 300 }}>
        <div class="terminal-header">
          <div class="terminal-button red"></div>
          <div class="terminal-button yellow"></div>
          <div class="terminal-button green"></div>
          <div class="terminal-title">certifications.json</div>
        </div>
        <div class="terminal-body">
          <div class="certifications-grid">
            {#each certifications as cert, i}
              <div class="cert-card" in:fly={{ y: 20, duration: 500, delay: 400 + i * 100 }}>
                <div class="cert-logo-container">
                  <img src={cert.logo || "/placeholder.svg"} alt={`${cert.org} logo`} class="cert-logo">
                </div>
                <div class="cert-info">
                  <div class="cert-name">{cert.name}</div>
                  <div class="cert-org">{cert.org}</div>
                </div>
                <a href={cert.link} target="_blank" rel="noopener" class="cert-link" aria-label={`View ${cert.name} certificate`}>
                  <i class="bi bi-box-arrow-up-right"></i>
                </a>
                <div class="cert-glow"></div>
              </div>
            {/each}
          </div>
        </div>
      </div>
    {/if}
  </div>
</section>

<style>
  .certifications {
    padding: 80px 0;
    background-color: #0f1624;
    position: relative;
  }
  
  .container {
    max-width: 1140px;
    margin: 0 auto;
    padding: 0 15px;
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
  
  .certifications-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
    gap: 20px;
  }
  
  .cert-card {
    display: flex;
    align-items: center;
    padding: 15px;
    background: rgba(30, 30, 30, 0.5);
    border-radius: 8px;
    border: 1px solid rgba(0, 255, 157, 0.1);
    transition: all 0.3s;
    position: relative;
    overflow: hidden;
  }
  
  .cert-card:hover {
    transform: translateY(-5px);
    box-shadow: 0 10px 20px rgba(0, 0, 0, 0.2);
    border-color: rgba(0, 255, 157, 0.3);
    background: rgba(30, 30, 30, 0.8);
  }
  
  .cert-card:hover .cert-glow {
    opacity: 1;
  }
  
  .cert-logo-container {
    width: 40px;
    height: 40px;
    margin-right: 15px;
    display: flex;
    align-items: center;
    justify-content: center;
    background: rgba(255, 255, 255, 0.1);
    border-radius: 8px;
    padding: 5px;
  }
  
  .cert-logo {
    width: 100%;
    height: 100%;
    object-fit: contain;
  }
  
  .cert-info {
    flex: 1;
  }
  
  .cert-name {
    font-size: 16px;
    font-weight: 500;
    color: #fff;
    margin-bottom: 5px;
  }
  
  .cert-org {
    font-size: 14px;
    color: #aaa;
  }
  
  .cert-link {
    width: 30px;
    height: 30px;
    display: flex;
    align-items: center;
    justify-content: center;
    background: rgba(0, 255, 157, 0.1);
    border-radius: 50%;
    color: #00ff9d;
    transition: all 0.3s;
    margin-left: 10px;
  }
  
  .cert-link:hover {
    background: rgba(0, 255, 157, 0.3);
    transform: translateY(-3px);
  }
  
  .cert-glow {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: radial-gradient(circle at center, rgba(0, 255, 157, 0.1) 0%, transparent 70%);
    opacity: 0;
    transition: opacity 0.3s;
    pointer-events: none;
  }

  /* .cert-link:hover .cert-glow {
    opacity: 1;
  } */
</style>

