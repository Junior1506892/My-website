<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Mugabe | Web Developer & IT Specialist</title>
  <link rel="icon" href="images/favicon.png" />
  <style>
    /* =====================
       GLOBAL STYLES
    ====================== */
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body {
      font-family: 'Segoe UI', Arial, sans-serif;
      line-height: 1.6;
      background: #f4f6f8;
      color: #222;
    }
    a { text-decoration: none; color: inherit; }
    img { max-width: 100%; display: block; }

    /* =====================
       HEADER & NAVIGATION
    ====================== */
    header {
      background: #0a1f44;
      color: #fff;
      padding: 20px;
    }
    .nav-container {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
    }
    .logo {
      font-size: 24px;
      font-weight: bold;
      letter-spacing: 1px;
    }
    nav ul {
      list-style: none;
      display: flex;
      gap: 20px;
    }
    nav a {
      color: #fff;
      font-weight: 500;
      transition: color 0.3s;
    }
    nav a:hover { color: #4dd0e1; }

    /* =====================
       HERO SECTION
    ====================== */
    .hero {
      background: linear-gradient(rgba(10,31,68,0.7), rgba(10,31,68,0.7)), url('images/hero.jpg') center/cover;
      color: #fff;
      padding: 100px 20px;
      text-align: center;
    }
    .hero h1 { font-size: 48px; margin-bottom: 20px; }
    .hero p { font-size: 20px; margin-bottom: 30px; }
    .btn {
      background: #4dd0e1;
      color: #000;
      padding: 12px 25px;
      border-radius: 5px;
      font-weight: bold;
      transition: background 0.3s, transform 0.3s;
    }
    .btn:hover { background: #26c6da; transform: scale(1.05); }

    /* =====================
       SECTIONS
    ====================== */
    section { padding: 60px 20px; }
    .container { max-width: 1100px; margin: auto; }
    .section-title {
      text-align: center;
      margin-bottom: 40px;
    }
    .section-title h2 { font-size: 32px; color: #0a1f44; }

    /* =====================
       SERVICES (CARDS)
    ====================== */
    .services {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
    }
    .card {
      background: #fff;
      padding: 25px;
      border-radius: 10px;
      box-shadow: 0 5px 15px rgba(0,0,0,0.1);
      transition: transform 0.3s;
    }
    .card:hover { transform: translateY(-5px); }
    .card h3 { margin-bottom: 10px; color: #0a1f44; }

    /* =====================
       TABLE (PRICING)
    ====================== */
    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 20px;
    }
    th, td {
      border: 1px solid #ccc;
      padding: 12px;
      text-align: center;
    }
    th { background: #0a1f44; color: #fff; }

    /* =====================
       CONTACT FORM
    ====================== */
    form {
      background: #fff;
      padding: 30px;
      border-radius: 10px;
      max-width: 600px;
      margin: auto;
      box-shadow: 0 5px 15px rgba(0,0,0,0.1);
    }
    form label { display: block; margin: 15px 0 5px; }
    form input, form textarea {
      width: 100%;
      padding: 10px;
      border-radius: 5px;
      border: 1px solid #ccc;
    }
    form button {
      margin-top: 20px;
      width: 100%;
      border: none;
      cursor: pointer;
    }

    /* =====================
       FOOTER
    ====================== */
    footer {
      background: #0a1f44;
      color: #fff;
      text-align: center;
      padding: 20px;
      margin-top: 40px;
    }

    /* =====================
       RESPONSIVE
    ====================== */
    @media (max-width: 768px) {
      .hero h1 { font-size: 34px; }
      nav ul { flex-direction: column; gap: 10px; }
    }
  </style>
</head>
<body>

  <!-- HEADER -->
  <header>
    <div class="nav-container container">
      <div class="logo">Mugabe</div>
      <nav>
        <ul>
          <li><a href="#home">Home</a></li>
          <li><a href="#about">About</a></li>
          <li><a href="#services">Services</a></li>
          <li><a href="#contact">Contact</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <!-- HOME -->
  <section class="hero" id="home">
    <h1>Design. Develop. Deliver.</h1>
    <p>I build modern websites and provide reliable IT solutions.</p>
    <a href="#contact" class="btn">Hire Me</a>
  </section>

  <!-- ABOUT -->
  <section id="about">
    <div class="container">
      <div class="section-title">
        <h2>About Me</h2>
      <p>
        I am Mugabe, a passionate Web Developer and IT Specialist. I design and develop modern, responsive websites and provide reliable IT support services to individuals and small businesses. My goal is to help clients grow through technology, creativity, and professional digital solutions.
      </p>
    </div>
  </section>

  <!-- SERVICES -->
  <section id="services">
    <div class="container">
      <div class="section-title">
        <h2>My Services</h2>
      </div>
      <div class="services">
        <article class="card">
          <h3>Website Development</h3>
          <p>Design and development of modern, responsive, and user-friendly websites.</p>
        </article>
        <article class="card">
          <h3>IT Support</h3>
          <p>System setup, troubleshooting, and general technical support.</p>
        </article>
        <article class="card">
          <h3>Digital Consulting</h3>
          <p>Advice on online presence, digital tools, and technology solutions.</p>
        </article>
      </div>

      <table>
        <tr>
          <th>Package</th>
          <th>Duration</th>
          <th>Price</th>
        </tr>
        <tr>
          <td>Basic</td>
          <td>1 Month</td>
          <td>$30</td>
        </tr>
        <tr>
          <td>Standard</td>
          <td>3 Months</td>
          <td>$80</td>
        </tr>
        <tr>
          <td>Premium</td>
          <td>6 Months</td>
          <td>$150</td>
        </tr>
      </table>
    </div>
  </section>

  <!-- CONTACT -->
  <section id="contact">
    <div class="container">
      <div class="section-title">
        <h2>Contact Us</h2>
      </div>
      <form onsubmit="return validateForm()">
        <label>Name</label>
        <input type="text" id="name" />

        <label>Email</label>
        <input type="email" id="email" />

        <label>Message</label>
        <textarea id="message" rows="5"></textarea>

        <button class="btn" type="submit">Send Message</button>
      </form>
    </div>
  </section>

  <!-- FOOTER -->
  <footer>
    <p>&copy; 2026 Mugabe | Designed by Mugabe – King David Academy Project</p>
  </footer>

  <!-- JAVASCRIPT -->
  <script>
    function validateForm() {
      let name = document.getElementById('name').value;
      let email = document.getElementById('email').value;
      let message = document.getElementById('message').value;

      if (name === '' || email === '' || message === '') {
        alert('Please fill in all fields before submitting');
        return false;
      }
      alert('Thank you for contacting Mugabe!');
      return true;
    }
  </script>

</body>
</html>
