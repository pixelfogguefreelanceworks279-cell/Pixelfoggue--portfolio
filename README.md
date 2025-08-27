<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Pixelfoggue – Freelance Portfolio</title>
  <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">
  <style>
    /* Global Styles */
    body {
      margin: 0;
      font-family: 'Roboto', sans-serif;
      scroll-behavior: smooth;
      color: #333;
    }
    a {
      text-decoration: none;
      color: inherit;
    }
    section {
      padding: 80px 20px;
    }
    h1, h2, h3 {
      margin: 0 0 20px 0;
    }
    /* Navbar */
    nav {
      position: fixed;
      width: 100%;
      top: 0;
      left: 0;
      background: rgba(255,255,255,0.9);
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 15px 50px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
      z-index: 100;
    }
    nav a {
      margin-left: 20px;
      font-weight: 500;
    }
    /* Home Section */
    #home {
      background: linear-gradient(135deg, #89f7fe, #66a6ff);
      color: white;
      height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
    }
    #home h1 {
      font-size: 3rem;
    }
    #home p {
      font-size: 1.3rem;
      margin: 20px 0;
    }
    .cta-button {
      padding: 15px 30px;
      background-color: #ffd700;
      color: #333;
      font-weight: bold;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      transition: 0.3s;
    }
    .cta-button:hover {
      background-color: #e6c200;
    }
    /* About Section */
    #about {
      background: #f9f9f9;
      text-align: center;
    }
    #about img {
      width: 150px;
      height: 150px;
      border-radius: 50%;
      margin-bottom: 20px;
    }
    .skills {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 20px;
      margin-top: 30px;
    }
    .skill {
      width: 200px;
    }
    .skill span {
      display: block;
      font-weight: bold;
      margin-bottom: 5px;
    }
    .skill-bar {
      height: 10px;
      background: #ddd;
      border-radius: 5px;
      overflow: hidden;
    }
    .skill-bar div {
      height: 10px;
      background: #66a6ff;
    }
    /* Services Section */
    #services {
      text-align: center;
    }
    .service-cards {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 20px;
      margin-top: 40px;
    }
    .card {
      background: white;
      border-radius: 10px;
      padding: 20px;
      width: 250px;
      box-shadow: 0 2px 10px rgba(0,0,0,0.1);
      transition: transform 0.3s;
    }
    .card:hover {
      transform: translateY(-5px);
    }
    .card h3 {
      margin-top: 10px;
      color: #66a6ff;
    }
    /* Portfolio Section */
    #portfolio {
      text-align: center;
      background: #f9f9f9;
    }
    .portfolio-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
      margin-top: 40px;
    }
    .portfolio-item {
      position: relative;
      overflow: hidden;
      border-radius: 10px;
    }
    .portfolio-item img {
      width: 100%;
      display: block;
      transition: transform 0.3s;
    }
    .portfolio-item:hover img {
      transform: scale(1.1);
    }
    .overlay {
      position: absolute;
      top:0;
      left:0;
      width: 100%;
      height:100%;
      background: rgba(0,0,0,0.5);
      color: white;
      display: flex;
      justify-content: center;
      align-items: center;
      opacity: 0;
      transition: opacity 0.3s;
      font-weight: bold;
    }
    .portfolio-item:hover .overlay {
      opacity: 1;
    }
    /* Contact Section */
    #contact {
      text-align: center;
    }
    #contact form {
      display: flex;
      flex-direction: column;
      max-width: 400px;
      margin: 0 auto;
      gap: 15px;
    }
    #contact input, #contact textarea {
      padding: 10px;
      border-radius: 5px;
      border: 1px solid #ccc;
    }
    #contact button {
      padding: 12px;
      border: none;
      border-radius: 8px;
      background-color: #66a6ff;
      color: white;
      font-weight: bold;
      cursor: pointer;
      transition: 0.3s;
    }
    #contact button:hover {
      background-color: #3380ff;
    }
    /* Footer */
    footer {
      text-align: center;
      padding: 20px;
      background: #333;
      color: white;
    }
    /* Responsive */
    @media(max-width:768px){
      nav {
        padding: 10px 20px;
      }
      #home h1 {
        font-size: 2.2rem;
      }
      .service-cards {
        flex-direction: column;
        align-items: center;
      }
    }
  </style>
</head>
<body>

<!-- Navbar -->
<nav>
  <div><strong>Pixelfoggue</strong></div>
  <div>
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#services">Services</a>
    <a href="#portfolio">Portfolio</a>
    <a href="#contact">Contact</a>
  </div>
</nav>

<!-- Home Section -->
<section id="home">
  <h1>Welcome to Pixelfoggue – Your Creative Freelance Partner</h1>
  <p>Hi! I’m Mubeen Fatima, a professional freelancer, video editor & graphic designer. I bring your ideas to life with creativity and precision.</p>
  <a href="#contact"><button class="cta-button">Hire Me Now</button></a>
</section>

<!-- About Section -->
<section id="about">
  <h2>About Me – Creativity Meets Professionalism</h2>
  <img src="https://via.placeholder.com/150" alt="Profile Picture">
  <p>I am passionate about transforming ideas into visually stunning content. With years of experience in video editing and graphic design, I help brands & individuals shine online.</p>
  <div class="skills">
    <div class="skill">
      <span>Video Editing – 90%</span>
      <div class="skill-bar"><div style="width:90%"></div></div>
    </div>
    <div class="skill">
      <span>Graphic Design – 85%</span>
      <div class="skill-bar"><div style="width:85%"></div></div>
    </div>
    <div class="skill">
      <span>Freelancing Projects – 80%</span>
      <div class="skill-bar"><div style="width:80%"></div></div>
    </div>
  </div>
</section>

<!-- Services Section -->
<section id="services">
  <h2>What I Offer</h2>
  <div class="service-cards">
    <div class="card">
      <div>🎬</div>
      <h3>Video Editing</h3>
      <p>YouTube, Instagram, TikTok, promotional videos</p>
    </div>
    <div class="card">
      <div>🎨</div>
      <h3>Graphic Design</h3>
      <p>Logos, Banners, Social Media Content</p>
    </div>
    <div class="card">
      <div>💻</div>
      <h3>Freelancing Assistance</h3>
      <p>Project management, client communication</p>
    </div>
  </div>
</section>

<!-- Portfolio Section -->
<section id="portfolio">
  <h2>My Work – Creative Projects</h2>
  <div class="portfolio-grid">
    <div class="portfolio-item">
      <img src="https://via.placeholder.com/300x200" alt="Project 1">
      <div class="overlay">Video Editing</div>
    </div>
    <div class="portfolio-item">
      <img src="https://via.placeholder.com/300x200" alt="Project 2">
      <div class="overlay">Graphic Design</div>
    </div>
    <div class="portfolio-item">
      <img src="https://via.placeholder.com/300x200" alt="Project 3">
      <div class="overlay">Freelance Project</div>
    </div>
  </div>
</section>

<!-- Contact Section -->
<section id="contact">
  <h2>Get in Touch</h2>
  <form>
    <input type="text" placeholder="Your Name" required>
    <input type="email" placeholder="Your Email" required>
    <textarea placeholder="Your Message" rows="5" required></textarea>
    <button type="submit">Send Message</button>
  </form>
  <p>Email: pixelfogguefreelanceworks279@gmail.com | WhatsApp: +923107545122</p>
</section>

<!-- Footer -->
<footer>
  &copy; 2025 Pixelfoggue. All Rights Reserved.
</footer>

</body>
</html>
