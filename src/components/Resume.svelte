<script>
  import { onMount } from 'svelte';
  import { fade, fly } from 'svelte/transition';
  
  let isVisible = false;
  let observer;
  let resumeSection;
  
  onMount(() => {
    observer = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          isVisible = true;
          observer.unobserve(entry.target);
        }
      });
    }, { threshold: 0.2 });
    
    if (resumeSection) {
      observer.observe(resumeSection);
    }
    
    return () => {
      if (observer && resumeSection) {
        observer.unobserve(resumeSection);
      }
    };
  });
</script>

<section id="resume" class="resume" bind:this={resumeSection}>
  <div class="container">
    <div class="section-title" in:fade={{ duration: 800, delay: 200 }}>
      <h2>Education and Experience</h2>
    </div>
    
    {#if isVisible}
      <div class="resume-container">
        <div class="resume-column" in:fly={{ x: -50, duration: 800, delay: 300 }}>
          <div class="resume-header">
            <div class="terminal-prompt">$</div>
            <h3>Education</h3>
          </div>
          
          <div class="timeline">
            <div class="timeline-item" in:fly={{ y: 20, duration: 500, delay: 400 }}>
              <div class="timeline-dot"></div>
              <div class="timeline-content">
                <div class="timeline-header">
                  <h4>Bachelor of Engineering - Artificial Intelligence and Machine Learning</h4>
                  <div class="timeline-date">2020 - 2024</div>
                </div>
                <div class="timeline-body">
                  <p><em>New Horizon College of Engineering, Bengaluru</em></p>
                  <p>CGPA : 9.41 / 10</p>
                </div>
              </div>
            </div>
            
            <div class="timeline-item" in:fly={{ y: 20, duration: 500, delay: 500 }}>
              <div class="timeline-dot"></div>
              <div class="timeline-content">
                <div class="timeline-header">
                  <h4>Pre - University Course</h4>
                  <div class="timeline-date">2018 - 2020</div>
                </div>
                <div class="timeline-body">
                  <p><em>BASE PU College, Bengaluru</em></p>
                  <p>Percentage : 83.83 %</p>
                </div>
              </div>
            </div>
            
            <div class="timeline-item" in:fly={{ y: 20, duration: 500, delay: 600 }}>
              <div class="timeline-dot"></div>
              <div class="timeline-content">
                <div class="timeline-header">
                  <h4>Schooling</h4>
                  <div class="timeline-date">2006 - 2018</div>
                </div>
                <div class="timeline-body">
                  <p><em>Ryan International School, Bengaluru</em></p>
                  <p>Percentage : 94 %</p>
                </div>
              </div>
            </div>
          </div>
        </div>
        
        <div class="resume-column" in:fly={{ x: 50, duration: 800, delay: 500 }}>
          <div class="resume-header">
            <div class="terminal-prompt">$</div>
            <h3>Professional Experience</h3>
          </div>
          
          <div class="timeline">
            <div class="timeline-item" in:fly={{ y: 20, duration: 500, delay: 700 }}>
              <div class="timeline-dot"></div>
              <div class="timeline-content">
                <div class="timeline-header">
                  <h4>Senior Executive SAP/BI/Enterprise IT</h4>
                  <div class="timeline-subtitle">Full Time</div>
                  <div class="timeline-date">June 2025 - Present</div>
                </div>
                <div class="timeline-body">
                  <p><em>LEAP India Pvt. Ltd.</em></p>
                  <!-- <ul>
                    <li>Played a pivotal role in deploying SAC (SAP Analytics Cloud) reports during the migration from Tableau to SAC, managing reporting and KPI accrual across departments such as Warehouse, Repairs, Finance, CRT, and Sales to ensure effective adoption by end users.</li>
                    <li>Contributed to the SAC deployment by aligning reports with SAP S4 HANA, gaining valuable exposure to the company’s ERP migration from SAP B1 to SAP S4 HANA, driven by the acquisition of its major competitor and the need for a robust IT infrastructure to support the M&A.</li>
                    <li>Executed the deployment of a sales forecasting model for the Planning department, incorporating ensemble methods like ARIMA, SARIMAX, exponential smoothing, and autoregression to enable accurate warehouse-level sales predictions based on historical data.</li>
                  </ul> -->
                </div>
              </div>
            </div>
          </div>

          <div class="timeline">
            <div class="timeline-item" in:fly={{ y: 20, duration: 500, delay: 700 }}>
              <div class="timeline-dot"></div>
              <div class="timeline-content">
                <div class="timeline-header">
                  <h4>Graduate Engineer Trainee</h4>
                  <div class="timeline-subtitle">Full Time</div>
                  <div class="timeline-date">December 2024 - June 2025</div>
                </div>
                <div class="timeline-body">
                  <p><em>LEAP India Pvt. Ltd.</em></p>
                  <ul>
                    <li>Played a pivotal role in deploying SAC (SAP Analytics Cloud) reports during the migration from Tableau to SAC, managing reporting and KPI accrual across departments such as Warehouse, Repairs, Finance, CRT, and Sales to ensure effective adoption by end users.</li>
                    <li>Contributed to the SAC deployment by aligning reports with SAP S4 HANA, gaining valuable exposure to the company’s ERP migration from SAP B1 to SAP S4 HANA, driven by the acquisition of its major competitor and the need for a robust IT infrastructure to support the M&A.</li>
                    <li>Executed the deployment of a sales forecasting model for the Planning department, incorporating ensemble methods like ARIMA, SARIMAX, exponential smoothing, and autoregression to enable accurate warehouse-level sales predictions based on historical data.</li>
                  </ul>
                </div>
              </div>
            </div>
          </div>

          <div class="timeline">
            <div class="timeline-item" in:fly={{ y: 20, duration: 500, delay: 700 }}>
              <div class="timeline-dot"></div>
              <div class="timeline-content">
                <div class="timeline-header">
                  <h4>Associate Programmer - Data and Modelling Products</h4>
                  <div class="timeline-subtitle">Internship</div>
                  <div class="timeline-date">February 2024 - June 2024</div>
                </div>
                <div class="timeline-body">
                  <p><em>Xceedance Inc.</em></p>
                  <ul>
                    <li>Develop and refine scripts to generate dummy exposure data consisting of vulnerability data and risk profiling of a given number of location points extracted based on distribution entered by the user.</li>
                    <li>Ensure efficiency of script to generate portfolio of exposure data of the magnitude of 5 to 10 GB in reasonable time frames.</li>
                    <li>Develop front end interface to allow easier dynamic generation of exposure data portfolio from input distribution.</li>
                    <li>Technologies and libraries used : Python, risk profiling APIs, GeoJSON, GeoPandas, Matplotlib</li>
                  </ul>
                </div>
              </div>
            </div>
          </div>

        </div>
      </div>
    {/if}
  </div>
</section>

<style>
  .resume {
    padding: 80px 0;
    background-color: #0f1624;
    position: relative;
  }
  
  .container {
    max-width: 1140px;
    margin: 0 auto;
    padding: 0 15px;
  }
  
  .resume-container {
    display: flex;
    flex-wrap: wrap;
    margin: 0 -15px;
  }
  
  .resume-column {
    width: 50%;
    padding: 0 15px;
  }
  
  .resume-header {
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
  
  .resume-header h3 {
    color: #fff;
    font-size: 24px;
    margin: 0;
  }
  
  .timeline {
    position: relative;
    padding-left: 30px;
  }
  
  .timeline::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    width: 2px;
    height: 100%;
    background: linear-gradient(to bottom, #00ff9d, transparent);
  }
  
  .timeline-item {
    position: relative;
    margin-bottom: 30px;
  }
  
  .timeline-dot {
    position: absolute;
    left: -34px;
    width: 10px;
    height: 10px;
    background: #00ff9d;
    border-radius: 50%;
    box-shadow: 0 0 10px rgba(0, 255, 157, 0.8);
  }
  
  .timeline-content {
    background: rgba(30, 30, 30, 0.5);
    border-radius: 8px;
    padding: 20px;
    border: 1px solid rgba(0, 255, 157, 0.1);
    transition: all 0.3s;
  }
  
  .timeline-content:hover {
    transform: translateY(-5px);
    box-shadow: 0 10px 20px rgba(0, 0, 0, 0.2);
    border-color: rgba(0, 255, 157, 0.3);
    background: rgba(30, 30, 30, 0.8);
  }
  
  .timeline-header {
    margin-bottom: 15px;
  }
  
  .timeline-header h4 {
    color: #00ff9d;
    font-size: 18px;
    margin: 0 0 5px;
  }
  
  .timeline-subtitle {
    color: #fff;
    font-size: 16px;
    margin-bottom: 5px;
  }
  
  .timeline-date {
    color: #aaa;
    font-size: 14px;
    font-style: italic;
  }
  
  .timeline-body p {
    margin-bottom: 10px;
  }
  
  .timeline-body em {
    color: #ddd;
    font-style: italic;
  }
  
  .timeline-body ul {
    padding-left: 20px;
    margin-top: 10px;
  }
  
  .timeline-body li {
    margin-bottom: 8px;
    position: relative;
    padding-left: 15px;
  }
  
  .timeline-body li::before {
    content: '>';
    position: absolute;
    left: 0;
    color: #00ff9d;
    font-family: 'JetBrains Mono', monospace;
  }
  
  @media (max-width: 992px) {
    .resume-column {
      width: 100%;
      margin-bottom: 30px;
    }
  }
</style>

