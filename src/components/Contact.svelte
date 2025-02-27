<script>
    let name = '';
    let email = '';
    let message = '';
  
    const handleSubmit = () => {
      // Handle form submission logic here
      console.log('Form submitted:', { name, email, message });
    };
  </script>
  
  <style>
    .contact-form {
      display: flex;
      flex-direction: column;
      gap: 10px;
      max-width: 400px;
      margin: 0 auto;
    }
  
    .contact-form input,
    .contact-form textarea {
      padding: 10px;
      border: 1px solid #ccc;
      border-radius: 5px;
    }
  
    .contact-form button {
      padding: 10px;
      background-color: #00ff9d;
      border: none;
      border-radius: 5px;
      color: white;
      cursor: pointer;
    }
  
    .contact-form button:hover {
      background-color: #00cc7a;
    }
  </style>
  
  <div class="contact-form">
    <input type="text" placeholder="Name" bind:value={name} />
    <input type="email" placeholder="Email" bind:value={email} />
    <textarea placeholder="Message" bind:value={message}></textarea>
    <button on:click={handleSubmit}>Submit</button>
  </div>