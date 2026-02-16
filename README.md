<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Joshua Caliboso - Software Developer</title>
<!-- Bootstrap CSS -->
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
<!-- Font Awesome -->
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
<!-- Swiper CSS -->
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/swiper@9/swiper-bundle.min.css" />

<style>
body {
    font-family: 'Arial', sans-serif;
    scroll-behavior: smooth;
    background-color: #f4f6f9;
}

/* Navbar */
.navbar { background: #111; }
.navbar-nav .nav-link { color: #fff !important; }

/* Hero */
.hero {
    background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)),
                url('https://via.placeholder.com/1600x800') center/cover no-repeat;
    color: #fff;
    height: 100vh;
    display: flex;
    align-items: center;
    overflow: hidden;
}

.hero-text h1 { font-size: 3rem; margin-bottom: 20px; }
.hero-text p { font-size: 1.5rem; }
.hero-text .btn-primary { margin-top: 20px; }

/* Animation */
@keyframes slideIn {
    from { transform: translateX(200px); opacity: 0; }
    to { transform: translateX(0); opacity: 1; }
}

@keyframes floatUpDown {
    0% { transform: translateY(0); }
    50% { transform: translateY(-10px); }
    100% { transform: translateY(0); }
}

.hero-image img {
    width: 280px;
    animation: slideIn 1.2s ease-out, floatUpDown 4s ease-in-out infinite;
}

/* Sections */
.section-title { text-align: center; margin-bottom: 50px; }
#about .progress { height: 25px; }
#about .progress-bar { line-height: 25px; }
#services i { font-size: 2rem; color: #0d6efd; margin-bottom: 15px; }
.swiper-slide {
    background: #fff;
    padding: 30px;
    border-radius: 10px;
    box-shadow: 0 5px 20px rgba(0,0,0,0.1);
}
#contact-info { background: #111; color: #fff; padding: 40px 0; }
#contact-info p { margin-bottom: 5px; }
footer {
    background: #0a0a0a;
    color: #777;
    text-align: center;
    padding: 15px 0;
    font-size: 14px;
}
</style>
</head>
<body>

<!-- Navbar -->
<nav class="navbar navbar-expand-lg navbar-dark fixed-top">
  <div class="container">
    <a class="navbar-brand" href="#">Joshua Caliboso</a>
    <button class="navbar-toggler" type="button" data-bs-toggle="collapse"
            data-bs-target="#navbarNav">
      <span class="navbar-toggler-icon"></span>
    </button>
    <div class="collapse navbar-collapse" id="navbarNav">
      <ul class="navbar-nav ms-auto">
        <li class="nav-item"><a class="nav-link" href="#home">Home</a></li>
        <li class="nav-item"><a class="nav-link" href="#about">About</a></li>
        <li class="nav-item"><a class="nav-link" href="#services">Skills</a></li>
        <li class="nav-item"><a class="nav-link" href="#experience">Experience</a></li>
        <li class="nav-item"><a class="nav-link" href="#projects">Projects</a></li>
        <li class="nav-item"><a class="nav-link" href="#awards">Awards</a></li>
        <li class="nav-item"><a class="nav-link" href="#contact-info">Contact</a></li>
      </ul>
    </div>
  </div>
</nav>

<!-- Hero Section -->
<section id="home" class="hero">
    <div class="container d-flex justify-content-between align-items-center">
        <!-- Text Content -->
        <div class="hero-text text-white">
            <h1>Hi, I'm Joshua Caliboso</h1>
            <p>Aspiring Software Developer & IT Technical Support Specialist</p>
            <a href="#contact-info" class="btn btn-primary mt-3">Get in Touch</a>
        </div>
        <!-- Profile Image (Animated) -->
        <div class="hero-image d-none d-lg-block">
            <img src="https://scontent.fmnl25-7.fna.fbcdn.net/v/t39.30808-6/631533922_34324102770514447_8013375225944638544_n.jpg?_nc_cat=111&ccb=1-7&_nc_sid=6ee11a&_nc_eui2=AeFxeVxX7RTrU1VgDA6fSj3rJA0Ly_lHkekkDQvL-UeR6dh4TyFbb6xy0b4zZcyveKrYRd87_g8Y29Kz6H3iz3Vz&_nc_ohc=rQLcDA9Whj4Q7kNvwFvzzlj&_nc_oc=AdmGB1TGsT5TIReZfRo8uEfa0B9plI5epUIgCc_8DIkU9aLRs35V39Wd10D5LCp5zi8&_nc_zt=23&_nc_ht=scontent.fmnl25-7.fna&_nc_gid=VEBdeVKGtECpRau2D4bELg&oh=00_AfvMbOovVvH0QKcll1cNVuKpD9zG0CcomBDRIU7uCkPXkA&oe=6998B0A6"
                 alt="Joshua Caliboso">
        </div>
    </div>
</section>

<!-- About Section -->
<section id="about" class="py-5">
    <div class="container">
        <h2 class="section-title">About Me</h2>
        <div class="row">
            <div class="col-md-6">
                <p>Detail-oriented IT professional with experience in Level 2 & 3 technical support within banking systems. Passionate about transitioning into Software Development to build scalable, efficient, and reliable applications. Skilled in web development, debugging, and system analysis.</p>
                <p>Completed projects include <strong>HerbScape: Open World 2D/3D RPG Application</strong> and responsive websites. Highly motivated to learn, collaborate, and solve complex problems.</p>
            </div>
            <div class="col-md-6">
                <h5>Technical Skills</h5>
                <div class="mb-3">
                    <label>HTML / CSS</label>
                    <div class="progress">
                      <div class="progress-bar bg-success" style="width: 95%;">95%</div>
                    </div>
                </div>
                <div class="mb-3">
                    <label>JavaScript</label>
                    <div class="progress">
                      <div class="progress-bar bg-info" style="width: 85%;">85%</div>
                    </div>
                </div>
                <div class="mb-3">
                    <label>Responsive Web Design</label>
                    <div class="progress">
                      <div class="progress-bar bg-warning" style="width: 90%;">90%</div>
                    </div>
                </div>
                <div class="mb-3">
                    <label>System Troubleshooting</label>
                    <div class="progress">
                      <div class="progress-bar bg-danger" style="width: 90%;">90%</div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</section>

<!-- Skills Section -->
<section id="services" class="py-5 bg-light">
    <div class="container">
        <h2 class="section-title">Skills & Expertise</h2>
        <div class="row text-center">
            <div class="col-md-4 mb-4">
                <i class="fa-solid fa-code"></i>
                <h5 class="mt-3">Web Development</h5>
                <p>Creating modern, responsive websites and interactive front-end features.</p>
            </div>
            <div class="col-md-4 mb-4">
                <i class="fa-solid fa-database"></i>
                <h5 class="mt-3">System Analysis</h5>
                <p>Experienced in troubleshooting, debugging, and improving system performance.</p>
            </div>
            <div class="col-md-4 mb-4">
                <i class="fa-solid fa-gear"></i>
                <h5 class="mt-3">Process Improvement</h5>
                <p>Proactively identifying technical issues and proposing long-term solutions.</p>
            </div>
        </div>
    </div>
</section>

<!-- Work Experience Section -->
<section id="experience" class="py-5">
    <div class="container">
        <h2 class="section-title">Work Experience</h2>
        <div class="swiper mySwiper">
          <div class="swiper-wrapper">
            <div class="swiper-slide">
              <p><strong>Web Developer Intern</strong> – Developed a responsive company website for Anafara Corporation.</p>
              <h6> Melham Corporation</h6>
            </div>
            <div class="swiper-slide">
              <p><strong>IT Technical Support Specialist</strong> – Provided Level 2 & 3 support, system analysis, and process improvements at Philippine Veterans Bank.</p>
              <h6> First Data Corp</h6>
            </div>
            <div class="swiper-slide">
              <p><strong>Clinical Technical Support Specialist</strong> – Supports network, account issues, Active Directory, and basic security at Eva Care Management Consultancy Inc.</p>
              <h6> Eva Care Management Consultancy Inc</h6>
            </div>
          </div>
          <div class="swiper-pagination"></div>
        </div>
    </div>
</section>

<!-- Projects Section -->
<section id="projects" class="py-5 bg-light">
    <div class="container">
        <h2 class="section-title">Projects & Achievements</h2>
        <div class="row g-4">
            <div class="col-md-6">
                <div class="card p-3">
                    <h5>HerbScape: 2D/3D RPG Application</h5>
                    <p>Capstone project developed in college with full animation, interactive gameplay, and role-playing mechanics.</p>
                    <span class="text-muted"> Technological Institute of the Philippines Q.C</span>
                </div>
            </div>
            <div class="col-md-6">
                <div class="card p-3">
                    <h5>Anafara Company Website</h5>
                    <p>Web development internship project creating a responsive website for Anafara Corporation both for Customer and Admin Side.</p>
                    <span class="text-muted"> Melham Corporation</span>
                </div>
            </div>
        </div>
    </div>
</section>

<!-- Awards Section -->
<section id="awards" class="py-5">
    <div class="container">
        <h2 class="section-title">Awards & Recognitions</h2>
        <ul>
            <li>Dean’s Lister – Technological Institute of the Philippines Q.C</li>
            <li>Best Capstone Project – HerbScape RPG</li>
            <li>Outstanding Web Design – Anafara Company Website</li>
        </ul>
    </div>
</section>

<!-- Contact Info Section -->
<section id="contact-info">
    <div class="container text-center">
        <h2 class="section-title text-white">Get in Touch</h2>
        <p><i class="fa-solid fa-phone"></i> 0968 441 5857 | 0991 179 4403</p>
        <p><i class="fa-solid fa-envelope"></i> joshuacaliboso911@gmail.com</p>
        <p><i class="fa-solid fa-map-marker-alt"></i> Philippines</p>
    </div>
</section>

<!-- Footer -->
<footer>
 &copy; 2026 Joshua Caliboso. All Rights Reserved.
</footer>

<!-- Background Music -->
<audio id="bg-music" autoplay loop>
  <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-3.mp3" type="audio/mpeg">
  Your browser does not support the audio element.
</audio>

<!-- Bootstrap JS -->
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
<!-- Swiper JS -->
<script src="https://cdn.jsdelivr.net/npm/swiper@9/swiper-bundle.min.js"></script>
<script>
document.addEventListener('DOMContentLoaded', function () {
    // Swiper slider for Work Experience
    const swiper = new Swiper('.mySwiper', {
      loop: true,
      pagination: { el: '.swiper-pagination', clickable: true },
      autoplay: { delay: 5000 },
    });

    // Set background music volume to 50%
    const music = document.getElementById('bg-music');
    music.volume = 0.5;
});
</script>
</body>
</html>
