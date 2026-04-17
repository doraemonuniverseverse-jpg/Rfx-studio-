# Rfx-studio-
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Rahul Portfolio</title>

<style>
*{
  margin:0;
  padding:0;
  box-sizing:border-box;
  font-family:Arial,sans-serif;
}

body{
  background: linear-gradient(180deg,#0b0b12,#1a0b2e);
  color:white;
}

/* Navbar */
header{
  display:flex;
  justify-content:space-between;
  padding:20px;
}

.logo{
  font-size:24px;
  font-weight:bold;
  color:#a855f7;
}

nav a{
  margin-left:20px;
  text-decoration:none;
  color:#ccc;
}

nav a:hover{
  color:#a855f7;
}

/* Hero */
.hero{
  text-align:center;
  padding:80px 20px;
}

.hero h3{
  color:#a855f7;
  letter-spacing:3px;
}

.hero h1{
  font-size:48px;
  margin:10px 0;
}

.hero p{
  color:#aaa;
}

/* Buttons */
.btn{
  padding:12px 20px;
  border-radius:30px;
  border:1px solid #a855f7;
  text-decoration:none;
  color:white;
  margin:10px;
  display:inline-block;
}

.primary{
  background:#a855f7;
  box-shadow:0 0 15px #a855f7;
}

/* Cards */
.card{
  background:rgba(139,92,246,0.08);
  margin:20px;
  padding:20px;
  border-radius:15px;
  backdrop-filter:blur(10px);
}

/* About */
.about-container{
  display:flex;
  align-items:center;
  gap:20px;
  flex-wrap:wrap;
}

.profile{
  width:120px;
  height:120px;
  border-radius:50%;
  object-fit:cover;
  border:3px solid #a855f7;
  box-shadow:0 0 20px #a855f7;
}

/* Skills */
.skill{
  margin-top:15px;
}

.bar{
  background:#333;
  height:8px;
  border-radius:10px;
  overflow:hidden;
}

.bar div{
  height:100%;
  background:linear-gradient(90deg,#8b5cf6,#a855f7);
}

/* Contact */
.contact{
  text-align:center;
}

.contact-box{
  margin:15px 0;
  color:#ccc;
}

.contact-box a{
  color:#a855f7;
  text-decoration:none;
  font-weight:bold;
}

.contact-box a:hover{
  text-shadow:0 0 10px #a855f7;
}

/* Mobile */
@media(max-width:600px){
  .hero h1{
    font-size:32px;
  }

  .about-container{
    flex-direction:column;
    text-align:center;
  }
}
</style>

</head>
<body>

<!-- Navbar -->
<header>
  <div class="logo">RFX</div>
  <nav>
    <a href="#about">About</a>
    <a href="#contact">Contact</a>
  </nav>
</header>

<!-- Hero -->
<section class="hero">
  <h3>VIDEO EDITOR</h3>
  <h1>RAHUL</h1>
  <p>Cinematic Video Editing & Motion Graphics</p>

  <a href="#contact" class="btn primary">Hire Me</a>
  <a href="#about" class="btn">About Me</a>
</section>

<!-- About -->
<section id="about" class="card">
  <div class="about-container">

    <img src="profile.png" class="profile">

    <div>
      <h2>Rahul</h2>
      <p>
        Focused and creative student with 2+ years of hands-on video editing experience.
        I specialize in cinematic edits, reels, and storytelling.
      </p>
    </div>

  </div>
</section>

<!-- Skills -->
<section class="card">
  <h2>Skills</h2>

  <div class="skill">
    <p>Video Editing</p>
    <div class="bar"><div style="width:95%"></div></div>
  </div>

  <div class="skill">
    <p>Motion Graphics</p>
    <div class="bar"><div style="width:90%"></div></div>
  </div>

  <div class="skill">
    <p>Color Grading</p>
    <div class="bar"><div style="width:85%"></div></div>
  </div>

</section>

<!-- Contact -->
<section id="contact" class="card contact">
  <h2>Ready to work?</h2>

  <p>Let's create something cinematic together.</p>

  <div class="contact-box">
    📞 9900809042 <br>
    ✉️ rahulxeditzrahulxeditz@gmail.com <br>
    📍 Bengaluru, India <br><br>

    📸 <a href="https://www.instagram.com/rfxs_tudio?igsh=dWNnd3h5bTdvOHM5" target="_blank">
      @rfxs_tudio
    </a>
  </div>

  <a href="https://wa.me/919900809042" class="btn primary">Get in Touch</a>
</section>

</body>
</html>
