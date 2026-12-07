# EX 05 - Restaurant Website
# Date: 06/12/2026
# AIM:
To develop a static Restaurant website to display the food items and services provided by them.

# DESIGN STEPS:
## Step 1:
Requirement collection.

## Step 2:
Creating the layout using HTML and CSS.

## Step 3:
Updating the sample content.

## Step 4:
Choose the appropriate style and color scheme.

## Step 5:
Validate the layout in various browsers.

## Step 6:
Validate the HTML code.

## Step 7:
Publish the website in the given URL.

# PROGRAM:
```
//home.html

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Saveetha Unavagam - Home</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

  <header>
    <img src="logo.jpeg" alt="Logo">
    <h1>SAVEETHA UNAVAGAM</h1>
  </header>

  <nav>
    <a href="home.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="admin.html">Administration</a>
    <a href="contact.html">Contact Us</a>
  </nav>

  <div class="container">
    <section class="banner">
      <h2>30% Off This Weekend</h2>
      <p>Enjoy authentic South Indian meals, biriyani, and snacks freshly prepared every day. Visit Saveetha Unavagam this weekend to enjoy a flat 30% discount on all combos.</p>
    </section>

    <section class="grid-3">
      <div class="card home-card">
        <h3>Our New Menu</h3>
        <img src="biriyani.jpg" alt="Our New Menu">
        <p>Explore our freshly updated menu featuring traditional biriyani, crispy dosai, parotta, chicken 65, and refreshing ice creams made with quality ingredients.</p>
        <a href="menu.html">See our new menu</a>
      </div>

      <div class="card home-card">
        <h3>Book a table</h3>
        <img src="book.jpg" alt="Book a table">
        <p>Reserve your table in advance for family lunches, student gatherings, or quick evening dinners without waiting during peak hours.</p>
        <a href="contact.html">Book your table now</a>
      </div>

      <div class="card home-card">
        <h3>Opening Hours</h3>
        <img src="chef.jpg" alt="Opening Hours">
        <p>We serve hot breakfast, lunch, and dinner throughout the week.</p>
        <p>
          Mon - Fri: 8AM - 8PM<br>
          Sat: 10AM - 8PM<br>
          Sun: 12PM - 3PM
        </p>
      </div>
    </section>
  </div>

  <footer>
    <img src="logo.jpeg" alt="Footer Logo">
    <p>Designed and Developed by <strong>Pukazh Gnana Vaendhar J</strong></p>
  </footer>

</body>
</html>
```
```
//menu.html

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Saveetha Unavagam - Menu</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

  <header>
    <h1>SAVEETHA UNAVAGAM</h1>
  </header>

  <nav>
    <a href="home.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="admin.html">Administration</a>
    <a href="contact.html">Contact Us</a>
  </nav>

  <div class="container">
    <h2 class="page-title">Our Menu</h2>

    <section class="grid-4">
      <div class="card">
        <img src="icecream.jpg" alt="Ice Creams">
        <h3>ICE CREAMS</h3>
        <p class="price">100</p>
      </div>

      <div class="card">
        <img src="chickenrice.jpg" alt="Chicken Rice">
        <h3>CHICKEN RICE</h3>
        <p class="price">180</p>
      </div>

      <div class="card">
        <img src="biriyani.jpg" alt="Biriyani">
        <h3>BIRIYANI</h3>
        <p class="price">230</p>
      </div>

      <div class="card">
        <img src="chapathi.jpg" alt="Chapati">
        <h3>CHAPATI</h3>
        <p class="price">200</p>
      </div>

      <div class="card">
        <img src="chicken65.jpg" alt="Chicken 65">
        <h3>CHICKEN 65</h3>
        <p class="price">150</p>
      </div>

      <div class="card">
        <img src="mioamore.jpg" alt="Mio Amore">
        <h3>HONEY BEE CAKE</h3>
        <p class="price">250</p>
      </div>

      <div class="card">
        <img src="mandibiriyani.jpg" alt="Mandhi Rice">
        <h3>MANDHI RICE</h3>
        <p class="price">1200</p>
      </div>

      <div class="card">
        <img src="parotta.jpg" alt="Parotta">
        <h3>PAROTTA</h3>
        <p class="price">160</p>
      </div>

      <div class="card">
        <img src="idly.jpg" alt="Idly">
        <h3>IDLY</h3>
        <p class="price">100</p>
      </div>

      <div class="card">
        <img src="dosa.jpg" alt="Dosai">
        <h3>DOSAI</h3>
        <p class="price">120</p>
      </div>

      <div class="card">
        <img src="poori.jpg" alt="Poori Masala">
        <h3>POORI MASALA</h3>
        <p class="price">130</p>
      </div>

      <div class="card">
        <img src="coffee.jpg" alt="Filter Coffee">
        <h3>FILTER COFFEE</h3>
        <p class="price">60</p>
      </div>
    </section>
  </div>

  <footer>
    <img src="logo.jpeg" alt="Footer Logo">
    <p>Designed and Developed by <strong>Pukazh Gnana Vaendhar J</strong></p>
  </footer>

</body>
</html>
```
```
//admin.html

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Saveetha Unavagam - Administration</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

  <header>
    <h1>SAVEETHA UNAVAGAM</h1>
  </header>

  <nav>
    <a href="home.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="admin.html">Administration</a>
    <a href="contact.html">Contact Us</a>
  </nav>

  <div class="container">
    <h2 class="page-title">Administration Team</h2>

    <section class="grid-3">
      <div class="card">
        <img src="p1.jpg" alt="Founder">
        <h3>BARATH BARANI</h3>
        <p class="price">Founder & Managing Director</p>
      </div>

      <div class="card">
        <img src="p2.jpg" alt="Head Chef">
        <h3>ARJUN MENON</h3>
        <p class="price">Executive Head Chef</p>
      </div>

      <div class="card">
        <img src="p3.jpg" alt="Manager">
        <h3>SHARINIKA CB</h3>
        <p class="price">Operations Manager</p>
      </div>

      <div class="card">
        <img src="p4.jpg" alt="Sous Chef">
        <h3>KARTHIK RAJA</h3>
        <p class="price">Senior Sous Chef</p>
      </div>

      <div class="card">
        <img src="p5.jpg" alt="Guest Relations">
        <h3>DIVYA KRISHNAN</h3>
        <p class="price">Guest Relations Manager</p>
      </div>

      <div class="card">
        <img src="p6.jpg" alt="Quality Officer">
        <h3>SURESH KUMAR</h3>
        <p class="price">Food Safety & Quality Officer</p>
      </div>
    </section>
  </div>

  <footer>
    <img src="logo.jpeg" alt="Footer Logo">
    <p>Designed and Developed by <strong>Pukazh Gnana Vaendhar J</strong></p>
  </footer>

</body>
</html>
```
```
//contact.html

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Saveetha Unavagam - Contact Us</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

  <header>
    <h1>SAVEETHA UNAVAGAM</h1>
  </header>

  <nav>
    <a href="home.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="admin.html">Administration</a>
    <a href="contact.html">Contact Us</a>
  </nav>

  <div class="container">
    <h2 class="page-title">Contact Us</h2>

    <div class="contact-box">
      <p><strong>Address:</strong> Saveetha Nagar, Thandalam, Chennai, Tamil Nadu - 602105</p>
      <p><strong>Phone:</strong> +91 98765 43210</p>
      <p><strong>Email:</strong> saveethaunavagam@gmail.com</p>
      <p><strong>Opening Hours:</strong> Mon - Fri: 8AM - 10PM | Sat: 10AM - 8PM | Sun: 12PM - 3PM</p>
    </div>
  </div>

  <footer>
    <img src="logo.jpeg" alt="Footer Logo">
    <p>Designed and Developed by <strong>Pukazh Gnana Vaendhar J</strong></p>
  </footer>

</body>
</html>
```
```
//style.css

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
  font-family: Arial, sans-serif;
}

body {
  background-color: #e6d819;
  color: #1f1f1f;
}

/* Header */
header {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 15px;
  padding: 22px 15px;
}

header img {
  height: 55px;
}

header h1 {
  font-size: 2rem;
  letter-spacing: 2px;
  color: #1f1f1f;
}

/* Full-width Dark Navigation Bar */
nav {
  background-color: #333333;
  padding: 15px;
  display: flex;
  justify-content: center;
  gap: 35px;
}

nav a {
  color: #ffffff;
  text-decoration: none;
  font-weight: bold;
  font-size: 1rem;
}

nav a:hover {
  color: #e6d819;
}

/* Main Container */
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 25px 20px;
}

.page-title {
  text-align: center;
  font-size: 1.5rem;
  margin-bottom: 25px;
  color: #1f1f1f;
}

/* Home Banner */
.banner {
  background: linear-gradient(rgba(0, 0, 0, 0.55), rgba(0, 0, 0, 0.55)), url("mandibiriyani.jpg") center/cover;
  color: #ffffff;
  padding: 40px 30px;
  border-radius: 12px;
  margin-bottom: 25px;
}

.banner h2 {
  font-size: 2rem;
  margin-bottom: 10px;
}

/* Grids */
.grid-3 {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 22px;
}

.grid-4 {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 20px;
}

/* Cards matching reference screenshot */
.card {
  background-color: #f4f4ee;
  border: 1px solid #c9c9be;
  border-radius: 6px;
  padding: 14px;
  text-align: center;
}

.card img {
  width: 100%;
  aspect-ratio: 1 / 1;
  object-fit: cover;
  object-position: top center;
  border-radius: 4px;
  margin-bottom: 12px;
}

.card h3 {
  font-size: 1rem;
  margin-bottom: 8px;
  color: #1f1f1f;
}

.card p {
  font-size: 0.92rem;
  line-height: 1.45;
  margin-bottom: 8px;
}

.price {
  font-weight: bold;
  font-size: 0.95rem;
}

.home-card {
  text-align: left;
  padding: 18px;
}

.home-card h3 {
  font-size: 1.25rem;
  margin-bottom: 12px;
}

.home-card a {
  color: #1a4d8f;
  font-weight: bold;
}

/* Contact Box */
.contact-box {
  background-color: #f4f4ee;
  border: 1px solid #c9c9be;
  border-radius: 6px;
  padding: 30px;
  max-width: 650px;
  margin: 0 auto;
  line-height: 2;
}

/* Footer */
footer {
  background-color: #333333;
  color: #ffffff;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 40px;
  margin-top: 35px;
  font-size: 0.95rem;
}

footer img {
  height: 40px;
  background-color: #ffffff;
  padding: 3px;
  border-radius: 4px;
}
```
# OUTPUT:

<img width="1920" height="1080" alt="Screenshot (66)" src="https://github.com/user-attachments/assets/2b80bae4-78a1-47bf-8ac8-ffda0022d1ef" />

<img width="1920" height="1080" alt="Screenshot (67)" src="https://github.com/user-attachments/assets/b43d7db0-7608-4402-9be4-e87013c9b61c" />

<img width="1920" height="1080" alt="Screenshot (68)" src="https://github.com/user-attachments/assets/c63577fd-ff3b-4f72-9119-91f31029d9d6" />

<img width="1920" height="1080" alt="Screenshot (69)" src="https://github.com/user-attachments/assets/0182837f-17a3-461e-9d6f-55ed7c8286cc" />

# RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
