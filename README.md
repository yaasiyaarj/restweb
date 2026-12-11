# Ex.07 Restaurant Website
## Date:

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in the given URL.

## PROGRAM:

<!DOCTYPE html>
<html lang="en"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width, initial-scale=1.0"><title>Royal Spice | Contact Us</title><link rel="stylesheet" href="style.css"></head><body>
<header class="site-header"><a class="brand" href="index.html"><span class="brand-mark">✦</span><span>ROYAL <b>SPICE</b><small>AUTHENTIC INDIAN CUISINE</small></span></a></header>
<nav class="navbar"><a href="index.html">Home</a><a href="menu.html">Menu</a><a href="administration.html">Administration</a><a class="active" href="contact.html">Contact Us</a></nav>
<main class="container"><section class="page-heading"><p class="eyebrow">WE WOULD LOVE TO HEAR FROM YOU</p><h1>Contact Us</h1><p>Visit us, call us or send us an email.</p></section>
<section class="contact-layout"><div class="contact-panel"><h2>Get in Touch</h2><div class="contact-item"><span>⌖</span><div><h3>Address</h3><p>12, Grand Spice Avenue,<br>Anna Nagar, Chennai, Tamil Nadu 600040, India</p></div></div><div class="contact-item"><span>☎</span><div><h3>Phone</h3><p>+91 98765 43210</p></div></div><div class="contact-item"><span>✉</span><div><h3>Email</h3><p>hello@royalspice.example</p></div></div><div class="contact-item"><span>◷</span><div><h3>Opening Hours</h3><p>Monday – Sunday: 11:00 AM – 10:30 PM</p></div></div></div>
<div class="contact-note"><h2>Come hungry. Leave happy.</h2><p>Whether you are planning a family lunch, a casual dinner or a special celebration, our team is ready to welcome you.</p><div class="map-placeholder">ROYAL SPICE<br><small>Anna Nagar · Chennai</small></div></div></section></main><footer class="footer"><p>© 2026 Royal Spice Restaurant · Designed by <strong>Kisothkumar E</strong></p></footer></body></html>
index.html  
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><meta name="viewport" content="width=device-width, initial-scale=1.0"><title>Royal Spice | Home</title><link rel="stylesheet" href="style.css"></head>
<body>
<header class="site-header"><a class="brand" href="index.html"><span class="brand-mark">✦</span><span>ROYAL <b>SPICE</b><small>AUTHENTIC INDIAN CUISINE</small></span></a></header>
<nav class="navbar"><a class="active" href="index.html">Home</a><a href="menu.html">Menu</a><a href="administration.html">Administration</a><a href="contact.html">Contact Us</a></nav>
<main class="container">
<section class="hero"><div class="hero-content"><p class="eyebrow">A TASTE OF TRADITION</p><h1>Celebrate Flavours.<br>Share Happiness.</h1><p>Discover authentic Indian recipes, freshly prepared with aromatic spices and the finest ingredients. Make every meal a royal experience.</p><a class="button" href="menu.html">EXPLORE OUR MENU</a></div></section>
<section class="home-cards">
<article class="feature-card"><h2>Our Special Menu</h2><img src="https://images.unsplash.com/photo-1565557623262-b51c2513a641?auto=format&fit=crop&w=900&q=85" alt="Indian curry"><p>Traditional favourites and chef's specials, prepared fresh every day.</p><a href="menu.html" class="text-link">View all dishes →</a></article>
<article class="feature-card"><h2>Gather Around</h2><img src="https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?auto=format&fit=crop&w=900&q=85" alt="Restaurant dining area"><p>A warm, welcoming place for family dinners, celebrations and friends.</p><a href="contact.html" class="text-link">Plan your visit →</a></article>
<article class="feature-card"><h2>Meet Our Team</h2><img src="https://images.unsplash.com/photo-1577219491135-ce391730fb2c?auto=format&fit=crop&w=900&q=85" alt="Chef preparing food"><p>Our passionate team brings care, creativity and hospitality to your table.</p><a href="administration.html" class="text-link">Meet the team →</a></article>
</section>
<section class="welcome"><h2>Welcome to Royal Spice</h2><p>From comforting classics to celebratory feasts, every plate is made to bring people together. We believe great food begins with quality ingredients, careful preparation and a generous serving of hospitality.</p></section>
</main>
<footer class="footer"><p>© 2026 Royal Spice Restaurant · Designed by <strong>Kisothkumar E</strong></p></footer>
</body></html>

menu.html  
<!DOCTYPE html>
<html lang="en"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width, initial-scale=1.0"><title>Royal Spice | Menu</title><link rel="stylesheet" href="style.css"></head><body>
<header class="site-header"><a class="brand" href="index.html"><span class="brand-mark">✦</span><span>ROYAL <b>SPICE</b><small>AUTHENTIC INDIAN CUISINE</small></span></a></header>
<nav class="navbar"><a href="index.html">Home</a><a class="active" href="menu.html">Menu</a><a href="administration.html">Administration</a><a href="contact.html">Contact Us</a></nav>
<main class="container"><section class="page-heading"><p class="eyebrow">FRESHLY PREPARED FOR YOU</p><h1>Our Menu</h1><p>Explore a selection of our most-loved dishes.</p></section>
<div class="menu-grid">
<article class="food-card"><img src="https://images.unsplash.com/photo-1565557623262-b51c2513a641?auto=format&fit=crop&w=700&q=80" alt="Paneer butter masala"><div><h3>Paneer Butter Masala</h3><p>Cottage cheese in a creamy tomato gravy.</p><b>₹240</b></div></article>
<article class="food-card"><img src="https://images.unsplash.com/photo-1589302168068-964664d93dc0?auto=format&fit=crop&w=700&q=80" alt="Chicken biryani"><div><h3>Chicken Biryani</h3><p>Fragrant basmati rice with spiced chicken.</p><b>₹280</b></div></article>
<article class="food-card"><img src="https://images.unsplash.com/photo-1603894584373-5ac82b2ae398?auto=format&fit=crop&w=700&q=80" alt="Butter chicken"><div><h3>Butter Chicken</h3><p>Tender chicken in a rich buttery sauce.</p><b>₹290</b></div></article>
<article class="food-card"><img src="https://images.unsplash.com/photo-1625944525533-473f1a3d54e7?auto=format&fit=crop&w=700&q=80" alt="Masala dosa"><div><h3>Masala Dosa</h3><p>Crisp dosa served with potato masala.</p><b>₹110</b></div></article>
<article class="food-card"><img src="https://images.unsplash.com/photo-1631452180519-c014fe946bc7?auto=format&fit=crop&w=700&q=80" alt="Chole bhature"><div><h3>Chole Bhature</h3><p>Spiced chickpeas with fluffy fried bread.</p><b>₹160</b></div></article>
<article class="food-card"><img src="https://images.unsplash.com/photo-1574653853027-5d3ac2f7e9a3?auto=format&fit=crop&w=700&q=80" alt="Tandoori chicken"><div><h3>Tandoori Chicken</h3><p>Yoghurt-marinated chicken roasted in a tandoor.</p><b>₹320</b></div></article>
<article class="food-card"><img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?auto=format&fit=crop&w=700&q=80" alt="Vegetable pizza"><div><h3>Garden Veg Pizza</h3><p>Cheese, garden vegetables and herbs.</p><b>₹220</b></div></article>
<article class="food-card"><img src="https://images.unsplash.com/photo-1555949963-ff9fe0c870eb?auto=format&fit=crop&w=700&q=80" alt="Pasta"><div><h3>Masala Pasta</h3><p>Pasta tossed in a lightly spiced sauce.</p><b>₹190</b></div></article>
<article class="food-card"><img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?auto=format&fit=crop&w=700&q=80" alt="Burger"><div><h3>Classic Veg Burger</h3><p>Vegetable patty, lettuce and house sauce.</p><b>₹150</b></div></article>
<article class="food-card"><img src="https://images.unsplash.com/photo-1587314168485-3236d6710814?auto=format&fit=crop&w=700&q=80" alt="Gulab jamun"><div><h3>Gulab Jamun</h3><p>Soft milk dumplings in cardamom syrup.</p><b>₹90</b></div></article>
<article class="food-card"><img src="https://images.unsplash.com/photo-1488477181946-6428a0291777?auto=format&fit=crop&w=700&q=80" alt="Ice cream dessert"><div><h3>Vanilla Sundae</h3><p>Creamy vanilla ice cream with toppings.</p><b>₹120</b></div></article>
<article class="food-card"><img src="https://images.unsplash.com/photo-1546173159-315724a31696?auto=format&fit=crop&w=700&q=80" alt="Fresh lime drink"><div><h3>Fresh Lime Cooler</h3><p>Refreshing lime, mint and sparkling water.</p><b>₹80</b></div></article>
</div></main><footer class="footer"><p>© 2026 Royal Spice Restaurant · Designed by <strong>Kisothkumar E</strong></p></footer></body></html>



## OUTPUT:

![alt text](<Screenshot 2026-12-11 065351.png>)

![alt text](<Screenshot 2026-12-11 065405.png>)

![alt text](<Screenshot 2026-12-11 065415.png>)

![alt text](<Screenshot 2026-12-11 065435.png>)

## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
