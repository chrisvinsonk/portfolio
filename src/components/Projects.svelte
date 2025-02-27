<script>
  import { onMount } from 'svelte';
  import { fade, fly } from 'svelte/transition';
  
  let isVisible = false;
  let observer;
  let projectsSection;
  
  const projects = [
    {
      title: "RAG Based Document Query",
      github: "https://github.com/chrisvinsonk/rag-document-query",
      demo: "https://rag-document-query.streamlit.app/",
      description: [
        "Developed a Document Q&A system utilizing Retrieval Augmented Generation (RAG) to enable users to upload PDF documents and ask questions, with AI-generated answers based on document content.",
        "Integrated FAISS for similarity search and Google's Gemini AI for question answering, providing a seamless user experience through a Streamlit-based interface.",
        "Technologies used: Streamlit, FAISS, Google's Gemini AI, PyPDF2, langchain, sentence-transformers, torch, and reportlab."
      ],
      icon: "bi-github"
    },
    {
      title: "AI Based Resume ATS Analyser",
      github: "https://github.com/chrisvinsonk/resume-ats-analyser",
      demo: "https://resume-ats-analyser.vercel.app/",
      description: [
        "Developed a web-based ATS Resume Analyzer that evaluates resume content against job descriptions using AI to provide a percentage match, highlight missing keywords, and generate profile summaries for optimization.",
        "Implemented PDF resume parsing and real-time AI analysis through Google Gemini API, allowing users to upload resumes and receive actionable feedback to improve their chances of passing ATS filters.",
        "Technologies used: Python, Flask, PyPDF2, Google Gemini API, HTML, TailwindCSS, Vercel for deployment."
      ],
      icon: "bi-github"
    },
    {
      title: "Communication Platform with Enhanced Accessibility Features",
      github: "https://github.com/chrisvinsonk/meeting-env/tree/main",
      description: [
        "Developed a communication platform with features such as real-time sign language detection, AAC board functionality and video color correction to improve accessibility for users with disabilities.",
        "Utilized various open source machine learning models to implement the functionalities of the accessibility features. For example, BERT was leveraged to implement the various text generation functionalities needed for the sign language detection and AAC board.",
        "Libraries and tools used: TensorFlow, Keras, NumPy, OpenCV"
      ],
      icon: "bi-github"
    },
    {
      title: "Music Generation using LSTM",
      github: "https://github.com/chrisvinsonk/Generative-Music-Therapy-with-LSTM",
      description: [
        "Developed an LSTM deep learning model to generate original music sequences based on selected mood values.",
        "Utilized the Lakh Midi open source dataset for training the model on musical sequences.",
        "Used various musical characteristics such as pitch, step and duration as parameters for the model to make predictions. Mood based music characteristics such as pitch bias, duration scale and tempo were incorporated into the predictions.",
        "Libraries used : Keras Tensorflow, NumPy, Pandas, pretty_midi"
      ],
      icon: "bi-github"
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
    
    if (projectsSection) {
      observer.observe(projectsSection);
    }
    
    return () => {
      if (observer && projectsSection) {
        observer.unobserve(projectsSection);
      }
    };
  });
</script>

<section id="Projects" class="projects" bind:this={projectsSection}>
  <div class="container">
    <div class="section-title" in:fade={{ duration: 800, delay: 200 }}>
      <h2>Projects</h2>
    </div>
    
    {#if isVisible}
      <div class="projects-grid">
        {#each projects as project, i}
          <div class="project-card" in:fly={{ y: 50, duration: 800, delay: 300 + i * 100 }}>
            <div class="project-header">
              <div class="project-icon">
                <a href={project.github} target="_blank" rel="noopener">
                  <i class={`bi ${project.icon}`}></i>
                </a>
              </div>
              <h4 class="project-title">
                <a href={project.github} target="_blank" rel="noopener">{project.title}</a>
              </h4>
            </div>
            <div class="project-body">
              <ul class="project-description">
                {#each project.description as item}
                  <li>{item}</li>
                {/each}
              </ul>
              {#if project.demo}
                <a href={project.demo} target="_blank" rel="noopener" class="btn-demo">
                  <span class="btn-text">Live Demo</span>
                  <span class="btn-icon">
                    <i class="bi bi-box-arrow-up-right"></i>
                  </span>
                </a>
              {/if}
            </div>
            <div class="project-glow"></div>
          </div>
        {/each}
      </div>
    {/if}
  </div>
</section>

<style>
  .projects {
    padding: 80px 0;
    background-color: #0a0e17;
    position: relative;
  }
  
  .projects::before {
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
  
  .projects-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
    gap: 30px;
  }
  
  .project-card {
    background: rgba(30, 30, 30, 0.5);
    border-radius: 10px;
    overflow: hidden;
    border: 1px solid rgba(0, 255, 157, 0.1);
    transition: all 0.3s;
    position: relative;
    z-index: 1;
  }
  
  .project-card:hover {
    transform: translateY(-10px);
    border-color: rgba(0, 255, 157, 0.3);
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
  }
  
  .project-card:hover .project-glow {
    opacity: 1;
  }
  
  .project-header {
    padding: 20px;
    display: flex;
    align-items: center;
    border-bottom: 1px solid rgba(255, 255, 255, 0.1);
  }
  
  .project-icon {
    width: 40px;
    height: 40px;
    display: flex;
    align-items: center;
    justify-content: center;
    background: rgba(0, 255, 157, 0.1);
    border-radius: 50%;
    margin-right: 15px;
  }
  
  .project-icon i {
    font-size: 20px;
    color: #00ff9d;
  }
  
  .project-title {
    margin: 0;
    font-size: 18px;
    font-weight: 600;
  }
  
  .project-title a {
    color: #fff;
    text-decoration: none;
    transition: color 0.3s;
  }
  
  .project-title a:hover {
    color: #00ff9d;
  }
  
  .project-body {
    padding: 20px;
  }
  
  .project-description {
    list-style: none;
    padding: 0;
    margin: 0 0 20px;
  }
  
  .project-description li {
    margin-bottom: 10px;
    position: relative;
    padding-left: 20px;
    font-size: 14px;
    line-height: 1.6;
  }
  
  .project-description li::before {
    content: '>';
    position: absolute;
    left: 0;
    color: #00ff9d;
    font-family: 'JetBrains Mono', monospace;
  }
  
  .btn-demo {
    display: inline-flex;
    align-items: center;
    background: transparent;
    color: #00ff9d;
    border: 1px solid #00ff9d;
    padding: 8px 16px;
    border-radius: 4px;
    font-weight: 500;
    font-size: 14px;
    transition: all 0.3s;
    text-decoration: none;
  }
  
  .btn-demo:hover {
    background: rgba(0, 255, 157, 0.1);
    box-shadow: 0 0 10px rgba(0, 255, 157, 0.3);
  }
  
  .btn-icon {
    margin-left: 8px;
  }
  
  .project-glow {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: radial-gradient(circle at center, rgba(0, 255, 157, 0.2) 0%, transparent 70%);
    opacity: 0;
    transition: opacity 0.3s;
    z-index: -1;
    pointer-events: none;
  }
  
  @media (max-width: 768px) {
    .projects-grid {
      grid-template-columns: 1fr;
    }
  }
</style>

