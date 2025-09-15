# Landing-page-
This is my Task 1 project – Landing Page from the Oasis Infobyte Web Development &amp; Designing Internship. Built using HTML and CSS, it focuses on creating a clean, responsive layout with header, footer, and multiple sections. I practiced alignment, spacing, and styling to design an attractive web page.
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Landing Page</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, sans-serif;
    }

    body {
      line-height: 1.6;
      color: #333;
    }

    /* Header */
    header {
      background: #0077b6;
      color: white;
      padding: 20px 0;
      text-align: center;
    }

    nav ul {
      list-style: none;
      display: flex;
      justify-content: center;
      gap: 20px;
    }

    nav ul li a {
      color: white;
      text-decoration: none;
      font-weight: bold;
    }

    /* Hero Section */
    .hero {
      background: url('https://picsum.photos/1600/500') no-repeat center center/cover;
      color: white;
      height: 80vh;
      display: flex;
      justify-content: center;
      align-items: center;
      text-align: center;
    }

    .hero h1 {
      font-size: 3rem;
      margin-bottom: 10px;
    }

    .hero p {
      font-size: 1.2rem;
      margin-bottom: 20px;
    }

    .hero button {
      padding: 10px 20px;
      font-size: 1rem;
      background: #ffb703;
      border: none;
      cursor: pointer;
      border-radius: 5px;
    }

    /* Features Section */
    .features {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 20px;
      padding: 40px;
      background: #f1f1f1;
    }

    .feature-box {
      background: white;
      padding: 20px;
      border-radius: 8px;
      text-align: center;
      box-shadow: 0 2px 6px rgba(0,0,0,0.1);
    }

    .feature-box h3 {
      margin-bottom: 10px;
      color: #0077b6;
    }

    /* Footer */
    footer {
      background: #333;
      color: white;
      text-align: center;
      padding: 15px 0;
    }
  </style>
</head>
<body>

  <!-- Header -->
  <header>
    <h1>My Landing Page</h1>
    <nav>
      <ul>
        <li><a href="#">Home</a></li>
        <li><a href="#">Features</a></li>
        <li><a href="#">About</a></li>
        <li><a href="#">Contact</a></li>
      </ul>
    </nav>
  </header>

  <!-- Hero Section -->
  <section class="hero">
    <div>
      <h1>Welcome to My Page</h1>
      <p>Create beautiful landing pages with HTML & CSS</p>
      <button>Get Started</button>
    </div>
  </section>

  <!-- Features Section -->
  <section class="features">
    <div class="feature-box">
      <h3>Fast</h3>
      <p>Our landing pages load quickly and smoothly.</p>
    </div>
    <div class="feature-box">
      <h3>Responsive</h3>
      <p>Looks perfect on all devices, from desktop to mobile.</p>
    </div>
    <div class="feature-box">
      <h3>Customizable</h3>
      <p>Easily change colors, fonts, and layout to your style.</p>
    </div>
  </section>

  <!-- Footer -->
  <footer>
    <p>&copy; 2025 My Landing Page | All rights reserved.</p>
  </footer>

</body>
</html>
