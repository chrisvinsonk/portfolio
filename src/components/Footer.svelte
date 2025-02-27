<script>
    const currentYear = new Date().getFullYear();
  </script>
  
  <style>
    .footer {
      background-color: #333;
      color: #fff;
      text-align: center;
      padding: 20px;
      position: fixed;
      width: 100%;
      bottom: 0;
    }
  
    .footer a {
      color: #00ff9d;
      text-decoration: none;
    }
  
    .footer a:hover {
      text-decoration: underline;
    }
  </style>
  
  <footer class="footer">
    <p>&copy; {currentYear} Your Name. All rights reserved.</p>
    <p>
      <a href="https://github.com/yourusername" target="_blank" rel="noopener noreferrer">GitHub</a> |
      <a href="https://linkedin.com/in/yourusername" target="_blank" rel="noopener noreferrer">LinkedIn</a> |
      <a href="mailto:your.email@example.com">Email</a>
    </p>
  </footer>