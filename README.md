<!DOCTYPE html>
<html lang="mk">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Aviator | Restaurant Aerodrom</title>

<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@500;700&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">

<style>

*{margin:0;padding:0;box-sizing:border-box}
body{
background:#0a0a0d;
color:#f2f2f2;
font-family:'Inter',sans-serif;
overflow-x:hidden;
scroll-behavior:smooth;
}

h1,h2,h3{
font-family:'Playfair Display',serif;
letter-spacing:1px;
}

section{
padding:100px 8%;
}

.hero{
height:100vh;
background:
linear-gradient(rgba(0,0,0,0.7),rgba(0,0,0,0.9)),
url('https://source.unsplash.com/1600x900/?luxury,restaurant,dark') center/cover no-repeat;
display:flex;
flex-direction:column;
justify-content:center;
align-items:center;
text-align:center;
}

.hero h1{
font-size:64px;
font-weight:700;
}

.hero p{
margin-top:20px;
font-size:18px;
color:#ccc;
}

.btn{
display:inline-block;
margin:15px;
padding:14px 30px;
border:1px solid #c8a96a;
color:#c8a96a;
text-decoration:none;
transition:0.4s;
letter-spacing:1px;
}

.btn:hover{
background:#c8a96a;
color:#000;
}

.nav{
position:fixed;
top:0;
width:100%;
padding:20px 8%;
display:flex;
justify-content:space-between;
background:rgba(0,0,0,0.6);
backdrop-filter:blur(10px);
z-index:1000;
}

.nav a{
color:white;
text-decoration:none;
margin-left:20px;
font-weight:500;
transition:0.3s;
}

.nav a:hover{
color:#c8a96a;
}

.card{
background:#111;
padding:40px;
margin-top:40px;
border:1px solid rgba(255,255,255,0.05);
transition:0.5s;
}

.card:hover{
transform:translateY(-8px);
border-color:#c8a96a;
}

.menu-grid{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:30px;
margin-top:40px;
}

.menu-item{
background:#141414;
padding:20px;
transition:0.4s;
}

.menu-item:hover{
background:#1b1b1b;
}

.menu-item h3{
margin-bottom:10px;
}

.price{
color:#c8a96a;
margin-top:10px;
}

.reviews{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
gap:30px;
margin-top:50px;
}

.review{
background:#141414;
padding:25px;
border-left:3px solid #c8a96a;
}

.map{
margin-top:50px;
border:1px solid rgba(255,255,255,0.1);
}

footer{
padding:40px;
text-align:center;
background:#080808;
color:#aaa;
}

.fade{
opacity:0;
transform:translateY(40px);
transition:1s ease;
}

.fade.visible{
opacity:1;
transform:translateY(0);
}

</style>
</head>
<body>

<div class="nav">
<div><strong>Aviator</strong></div>
<div>
<a href="#about">About</a>
<a href="#menu">Menu</a>
<a href="#reviews">Reviews</a>
<a href="#location">Location</a>
</div>
</div>

<div class="hero">
<h1>Aviator</h1>
<p>Restaurant | Aerodrom, Skopje</p>
<a href="https://maps.google.com/?q=Aviator+Franjo+Kluz+3+Skopje" target="_blank" class="btn">View Location</a>
<a href="https://www.google.com/search?q=Aviator+Skopje+photos" target="_blank" class="btn">View Photos</a>
</div>

<section id="about" class="fade">
<h2>About</h2>
<div class="card">
<p>
Located at Franjo Kluz 3 in the Aerodrom neighborhood, Aviator is a modern restaurant known for generous portions, quality ingredients and refined atmosphere.
Perfect for business meetings, family dinners and evening gatherings.
</p>
<p style="margin-top:15px;">
Phone: +389 78 444 399
</p>
</div>
</section>

<section id="menu" class="fade">
<h2>Menu Highlights</h2>
<div class="menu-grid">

<div class="menu-item">
<h3>Pizza Aviator</h3>
<p>Tomato sauce, cheese, kulen, fresh vegetables</p>
<div class="price">450 MKD</div>
</div>

<div class="menu-item">
<h3>Aviator Burger</h3>
<p>Beef patty, bacon, egg, house sauce</p>
<div class="price">380 MKD</div>
</div>

<div class="menu-item">
<h3>Carbonara Pasta</h3>
<p>Cream sauce, parmesan, bacon</p>
<div class="price">360 MKD</div>
</div>

<div class="menu-item">
<h3>Grilled Chicken</h3>
<p>Served with seasonal garnish</p>
<div class="price">320 MKD</div>
</div>

</div>

<div style="margin-top:40px;">
<a href="https://wolt.com/en/mkd/skopje/restaurant/aviator-aerodrom" target="_blank" class="btn">
Full Menu
</a>
</div>

</section>

<section id="reviews" class="fade">
<h2>Guest Reviews</h2>

<div class="reviews">

<div class="review">
<strong>Slobodan K.</strong>
<p>Excellent food, service and atmosphere. Highly recommended.</p>
<p>Rating: 5/5</p>
</div>

<div class="review">
<strong>Sanja N.</strong>
<p>Consistently great experience. Fresh food and professional staff.</p>
<p>Rating: 5/5</p>
</div>

<div class="review">
<strong>Teodora K.</strong>
<p>One of the best places in Aerodrom for dinner and drinks.</p>
<p>Rating: 5/5</p>
</div>

<div class="review">
<strong>Arben R.</strong>
<p>Large portions, fair prices and very pleasant ambiance.</p>
<p>Rating: 4.8/5</p>
</div>

</div>

<div style="margin-top:40px;">
<a href="https://www.google.com/search?q=Aviator+Skopje+reviews" target="_blank" class="btn">
Read All Reviews
</a>
</div>

</section>

<section id="location" class="fade">
<h2>Location</h2>

<div class="map">
<iframe 
width="100%" 
height="400" 
frameborder="0" 
style="border:0"
src="https://www.google.com/maps?q=Franjo+Kluz+3+Skopje&output=embed"
allowfullscreen>
</iframe>
</div>

<div style="margin-top:30px;">
<a href="https://maps.google.com/?q=Aviator+Franjo+Kluz+3+Skopje" target="_blank" class="btn">
Open in Google Maps
</a>
</div>

</section>

<footer>
Aviator Restaurant | Franjo Kluz 3, Aerodrom, Skopje
</footer>

<script>

const observer = new IntersectionObserver(entries=>{
entries.forEach(entry=>{
if(entry.isIntersecting){
entry.target.classList.add('visible');
}
});
});

document.querySelectorAll('.fade').forEach(el=>{
observer.observe(el);
});

</script>

</body>
</html>