<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>JITRADERS | Scrap Dealer in Kota</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;700&display=swap" rel="stylesheet">

<style>
html { scroll-behavior:smooth; }

body {
  margin:0;
  font-family:'Poppins',sans-serif;
  background:#f5f7fa;
  color:#333;
}

/* HEADER */
header {
  background:white;
  padding:15px 30px;
  display:flex;
  justify-content:space-between;
  align-items:center;
  box-shadow:0 2px 10px rgba(0,0,0,0.1);
  position:sticky;
  top:0;
}

.logo {
  display:flex;
  align-items:center;
  gap:10px;
}

.logo-box {
  width:45px;
  height:45px;
  background:#2ecc71;
  color:white;
  display:flex;
  justify-content:center;
  align-items:center;
  border-radius:10px;
}

nav a {
  margin-left:20px;
  text-decoration:none;
  color:#333;
  font-weight:500;
}

/* HERO */
.hero {
  background:linear-gradient(rgba(0,0,0,0.6),rgba(0,0,0,0.6)),
  url('https://images.unsplash.com/photo-1604186838309-c6715f0d3b03') no-repeat center;
  background-size:cover;
  color:white;
  text-align:center;
  padding:100px 20px;
}

.btn {
  padding:12px 25px;
  border-radius:30px;
  color:white;
  text-decoration:none;
  margin:5px;
  display:inline-block;
}

.call { background:#27ae60; }
.whatsapp { background:#25D366; }

/* SECTION */
section {
  padding:60px 20px;
  max-width:1100px;
  margin:auto;
}

/* SERVICES */
.services {
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
  gap:20px;
}

.card {
  background:white;
  padding:30px;
  border-radius:10px;
  box-shadow:0 5px 15px rgba(0,0,0,0.1);
  text-align:center;
}

/* CONTACT */
.contact-box {
  background:white;
  padding:30px;
  border-radius:10px;
  box-shadow:0 5px 15px rgba(0,0,0,0.1);
}

iframe {
  width:100%;
  height:300px;
  border:0;
  border-radius:10px;
  margin-top:10px;
}

/* FOOTER */
footer {
  background:#111;
  color:#ccc;
  text-align:center;
  padding:20px;
}
</style>
</head>

<body>

<header>
  <div class="logo">
    <div class="logo-box">JT</div>
    <strong>JITRADERS</strong>
  </div>

  <nav>
    <a href="#">Home</a>
    <a href="#services">Services</a>
    <a href="#contact">Contact</a>
  </nav>
</header>

<section class="hero">
  <h1>Best Scrap Dealer in Kota</h1>
  <p>हम देते हैं सबसे अच्छा दाम | Doorstep Pickup Available</p>

  <a class="btn call" href="tel:9982697865">📞 Call Now</a>
  <a class="btn whatsapp" href="https://wa.me/919982697865">💬 WhatsApp</a>
</section>

<section id="services">
  <h2 style="text-align:center;">Our Services</h2>

  <div class="services">
    <div class="card">
      <h3>Metal Scrap</h3>
      <p>Iron, Copper, Aluminium</p>
    </div>

    <div class="card">
      <h3>Plastic Scrap</h3>
      <p>All plastic recycling</p>
    </div>

    <div class="card">
      <h3>E-Waste</h3>
      <p>TV, wires, batteries</p>
    </div>

    <div class="card">
      <h3>Door Pickup</h3>
      <p>घर से scrap उठाया जाएगा</p>
    </div>
  </div>
</section>

<section id="contact">
  <h2 style="text-align:center;">Contact Us</h2>

  <div class="contact-box">
    <p><strong>Owner:</strong> Mohd. Zakir Qureshi</p>

    <p><strong>Phone:</strong> 
      <a href="tel:9982697865">📞 9982697865</a>
    </p>

    <p><strong>Address:</strong><br>
      <a href="https://www.google.com/maps/search/?api=1&query=New+Railway+Colony+Kota+Rajasthan" target="_blank">
        📍 New Railway Colony, Kota, Rajasthan
      </a>
    </p>

    <!-- Detect Location -->
    <button onclick="getLocation()" style="margin-top:10px;padding:10px 20px;border:none;background:#2ecc71;color:white;border-radius:8px;">
      📍 Detect My Location
    </button>

    <p id="locationText"></p>

    <iframe src="https://www.google.com/maps?q=New%20Railway%20Colony%20Kota%20Rajasthan&output=embed"></iframe>
  </div>
</section>

<footer>
  <p>© 2026 JITRADERS | All Rights Reserved</p>
</footer>

<!-- LOCATION SCRIPT -->
<script>
function getLocation() {
  var x = document.getElementById("locationText");

  if (navigator.geolocation) {
    navigator.geolocation.getCurrentPosition(showPosition, showError);
  } else {
    x.innerHTML = "Geolocation not supported";
  }
}

function showPosition(position) {
  var lat = position.coords.latitude;
  var lon = position.coords.longitude;

  document.getElementById("locationText").innerHTML =
    "📍 Your Location: " + lat + ", " + lon +
    "<br><a target='_blank' href='https://www.google.com/maps?q=" + lat + "," + lon + "'>Open in Google Maps</a>";
}

function showError(error) {
  document.getElementById("locationText").innerHTML = "Location access denied ❌";
}
</script>

</body>
</html>
