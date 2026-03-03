<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Your Name | Web Developer</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">

<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:'Poppins',sans-serif;}

body{background:#0f172a;color:white;}

header{
display:flex;justify-content:space-between;align-items:center;
padding:20px 10%;
background:#0f172a;position:sticky;top:0;
}

header h1{color:#38bdf8;}

nav a{
color:white;text-decoration:none;margin-left:20px;transition:.3s;
}

nav a:hover{color:#38bdf8;}

.hero{
height:90vh;display:flex;flex-direction:column;
justify-content:center;align-items:center;text-align:center;
padding:20px;
}

.hero h2{font-size:48px;}
.hero span{color:#38bdf8;}
.hero p{margin:20px 0;color:#cbd5e1;max-width:600px;}

.btn{
padding:10px 20px;background:#38bdf8;color:black;
border-radius:6px;text-decoration:none;font-weight:600;
transition:.3s;display:inline-block;
}

.btn:hover{background:white;}

section{padding:80px 10%;}

.section-title{
text-align:center;margin-bottom:50px;
font-size:32px;color:#38bdf8;
}

.grid{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
gap:25px;
}

.card{
background:#1e293b;
padding:20px;border-radius:12px;
transition:.3s;text-align:center;
}

.card:hover{transform:translateY(-10px);}

.card i{
font-size:35px;margin-bottom:15px;color:#38bdf8;
}

.card img{
width:100%;border-radius:10px;margin-bottom:15px;
transition:.4s;
}

.card img:hover{transform:scale(1.05);}

.stars{color:gold;margin:8px 0;}

footer{
text-align:center;padding:20px;
background:#1e293b;margin-top:50px;
}

.social-icons a{
color:white;margin:0 10px;font-size:22px;
transition:.3s;
}

.social-icons a:hover{color:#38bdf8;}
</style>
</head>

<body>

<header>
<h1><i class="fa-solid fa-code"></i> YourName</h1>
<nav>
<a href="#about"><i class="fa-solid fa-user"></i> About</a>
<a href="#skills"><i class="fa-solid fa-laptop-code"></i> Skills</a>
<a href="#projects"><i class="fa-solid fa-diagram-project"></i> Projects</a>
<a href="#contact"><i class="fa-solid fa-envelope"></i> Contact</a>
</nav>
</header>

<div class="hero">
<h2>Hi, I'm <span>Your Name</span></h2>
<p>I build modern, responsive and high-performing websites for businesses and individuals.</p>
<a href="#projects" class="btn"><i class="fa-solid fa-eye"></i> View My Work</a>
</div>

<section id="about">
<h2 class="section-title">About Me</h2>
<p style="text-align:center;max-width:700px;margin:auto;">
Passionate web developer focused on clean design, performance and user experience.
I create responsive websites that help brands grow online.
</p>
</section>

<section id="skills">
<h2 class="section-title">My Skills</h2>
<div class="grid">
<div class="card"><i class="fa-brands fa-html5"></i><h3>HTML</h3></div>
<div class="card"><i class="fa-brands fa-css3-alt"></i><h3>CSS</h3></div>
<div class="card"><i class="fa-brands fa-js"></i><h3>JavaScript</h3></div>
<div class="card"><i class="fa-brands fa-react"></i><h3>React</h3></div>
</div>
</section>

<section id="projects">
<h2 class="section-title">Projects</h2>
<div class="grid">

<div class="card">
<img src="https://via.placeholder.com/400x250" alt="">
<h3>Restaurant Website</h3>
<p>Modern responsive restaurant website design.</p>
<a href="#" class="btn">Live Demo</a>
</div>

<div class="card">
<img src="https://via.placeholder.com/400x250" alt="">
<h3>E-commerce Store</h3>
<p>Clean product layout and shopping UI.</p>
<a href="#" class="btn">Live Demo</a>
</div>

<div class="card">
<img src="https://via.placeholder.com/400x250" alt="">
<h3>Hotel Booking UI</h3>
<p>Responsive hotel booking interface design.</p>
<a href="#" class="btn">Live Demo</a>
</div>

</div>
</section>

<section>
<h2 class="section-title">Client Reviews</h2>
<div class="grid">

<div class="card">
<i class="fa-solid fa-user"></i>
<h3>Rahul Sharma</h3>
<div class="stars">★★★★★</div>
<p>"Very professional and delivered on time. Highly recommended!"</p>
</div>

<div class="card">
<i class="fa-solid fa-user"></i>
<h3>Priya Das</h3>
<div class="stars">★★★★★</div>
<p>"Modern design and smooth performance. Loved the work."</p>
</div>

<div class="card">
<i class="fa-solid fa-user"></i>
<h3>Amit Verma</h3>
<div class="stars">★★★★★</div>
<p>"Great communication and clean coding skills."</p>
</div>

</div>
</section>

<section id="contact">
<h2 class="section-title">Contact Me</h2>
<p style="text-align:center;">
<i class="fa-solid fa-envelope"></i> your@email.com <br><br>
<i class="fa-brands fa-whatsapp"></i> +91 00000 00000
</p>

<div class="social-icons" style="text-align:center;margin-top:20px;">
<a href="#"><i class="fa-brands fa-github"></i></a>
<a href="#"><i class="fa-brands fa-linkedin"></i></a>
<a href="#"><i class="fa-brands fa-instagram"></i></a>
</div>
</section>

<footer>
© 2026 Your Name | All Rights Reserved
</footer>

</body>
</html>
