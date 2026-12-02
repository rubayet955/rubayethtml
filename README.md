
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Rubayet Adnan | Technology & Innovation</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">

<style>

/* =========================
   GLOBAL SETTINGS
========================= */

:root {
    --bg: #070d1b;
    --card: #111d32;
    --text: #ffffff;
    --muted: #a9b6cc;
    --accent: #00d9ff;
    --border: #263650;
}

.light-mode {
    --bg: #f1f6fc;
    --card: #ffffff;
    --text: #101c30;
    --muted: #53647c;
    --accent: #007bce;
    --border: #d5e0ed;
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    font-family: 'Poppins', sans-serif;
    background: var(--bg);
    color: var(--text);
    transition: 0.3s;
    overflow-x: hidden;
}

a {
    text-decoration: none;
    color: inherit;
}

.container {
    width: 85%;
    max-width: 1250px;
    margin: auto;
}

section {
    padding: 100px 0;
    scroll-margin-top: 70px;
}

.section-title {
    font-size: 38px;
    text-align: center;
    margin-bottom: 15px;
}

.section-title span {
    color: var(--accent);
}

.section-description {
    text-align: center;
    color: var(--muted);
    max-width: 750px;
    margin: 0 auto 50px;
    line-height: 1.9;
}

.btn {
    display: inline-block;
    background: var(--accent);
    color: #07111e;
    padding: 13px 28px;
    border-radius: 8px;
    font-weight: 700;
    transition: 0.3s;
    border: none;
    cursor: pointer;
}

.btn:hover {
    transform: translateY(-4px);
    box-shadow: 0 0 25px rgba(0,217,255,.35);
}

/* =========================
   NAVIGATION
========================= */

header {
    position: fixed;
    top: 0;
    width: 100%;
    z-index: 1000;
    background: var(--bg);
    border-bottom: 1px solid var(--border);
    padding: 17px 0;
}

.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    color: var(--accent);
    font-size: 25px;
    font-weight: 800;
}

.nav-links {
    display: flex;
    align-items: center;
    gap: 22px;
}

.nav-links a {
    font-size: 12px;
    color: var(--muted);
    transition: .3s;
}

.nav-links a:hover {
    color: var(--accent);
}

.menu-btn {
    display: none;
    color: var(--accent);
    font-size: 26px;
    background: none;
    border: none;
    cursor: pointer;
}

.theme-btn {
    background: var(--card);
    color: var(--accent);
    padding: 9px;
    border: 1px solid var(--border);
    border-radius: 8px;
    cursor: pointer;
}

/* =========================
   HERO
========================= */

.hero {
    min-height: 100vh;
    display: flex;
    align-items: center;
    padding-top: 130px;
    background:
    radial-gradient(circle at 80% 40%,
    rgba(0,217,255,.10), transparent 35%);
}

.hero-grid {
    display: grid;
    grid-template-columns: 1.3fr 0.7fr;
    gap: 50px;
    align-items: center;
}

.hero-tag {
    display: inline-block;
    color: var(--accent);
    background: rgba(0,217,255,.10);
    border: 1px solid var(--accent);
    padding: 8px 16px;
    border-radius: 30px;
    font-size: 12px;
}

.hero h1 {
    font-size: clamp(38px, 6vw, 68px);
    line-height: 1.2;
    margin: 25px 0;
    font-weight: 800;
}

.hero h1 span {
    color: var(--accent);
}

.hero h2 {
    font-size: 23px;
    color: var(--accent);
    margin-bottom: 20px;
}

.hero p {
    color: var(--muted);
    line-height: 2;
    margin-bottom: 25px;
}

.hero-image {
    text-align: center;
}

.hero-image img {
    width: 300px;
    height: 350px;
    object-fit: cover;
    border-radius: 30px;
    border: 3px solid var(--accent);
    box-shadow: 0 0 50px rgba(0,217,255,.2);
}

.social-links {
    display: flex;
    gap: 15px;
    margin-top: 30px;
}

.social-links a {
    border: 1px solid var(--accent);
    color: var(--accent);
    padding: 10px 17px;
    border-radius: 8px;
    font-size: 13px;
}

/* =========================
   QUICK FACTS
========================= */

.facts {
    background: var(--card);
    padding: 35px 0;
}

.fact-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 20px;
    text-align: center;
}

.fact h2 {
    font-size: 35px;
    color: var(--accent);
}

.fact p {
    color: var(--muted);
    font-size: 13px;
}

/* =========================
   ABOUT
========================= */

.about-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 35px;
    align-items: center;
}

.about-box {
    background: var(--card);
    padding: 35px;
    border-radius: 18px;
    border: 1px solid var(--border);
}

.about-box h3 {
    color: var(--accent);
    margin-bottom: 20px;
}

.about-box p {
    color: var(--muted);
    line-height: 2;
}

.info-list {
    margin-top: 20px;
}

.info-list p {
    margin: 12px 0;
}

/* =========================
   EDUCATION
========================= */

.education-card {
    max-width: 750px;
    margin: auto;
    background: var(--card);
    padding: 35px;
    border-left: 5px solid var(--accent);
    border-radius: 12px;
}

.education-card h3 {
    color: var(--accent);
    margin-bottom: 12px;
}

.education-card p {
    color: var(--muted);
    line-height: 1.9;
}

/* =========================
   EXPERTISE
========================= */

.cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
    gap: 22px;
}

.card {
    background: var(--card);
    padding: 30px;
    border: 1px solid var(--border);
    border-radius: 15px;
    transition: .3s;
}

.card:hover {
    transform: translateY(-8px);
    border-color: var(--accent);
    box-shadow: 0 10px 35px rgba(0,217,255,.08);
}

.card .icon {
    font-size: 35px;
    margin-bottom: 20px;
}

.card h3 {
    color: var(--accent);
    margin-bottom: 15px;
}

.card p {
    color: var(--muted);
    line-height: 1.9;
    font-size: 14px;
}

/* =========================
   BANGLADESH TECHNOLOGY
========================= */

.bd-section {
    background: var(--card);
}

.bd-intro {
    text-align: center;
    max-width: 850px;
    margin: 0 auto 45px;
}

.bd-intro p {
    color: var(--muted);
    line-height: 2;
}

.bd-card {
    background: var(--bg);
    padding: 28px;
    border-radius: 15px;
    border: 1px solid var(--border);
}

.bd-card h3 {
    color: var(--accent);
    margin-bottom: 12px;
}

.bd-card p {
    color: var(--muted);
    line-height: 1.9;
    font-size: 14px;
}

/* =========================
   GLOBAL TECHNOLOGY
========================= */

.global-card {
    background: var(--card);
    padding: 30px;
    border-radius: 15px;
    border: 1px solid var(--border);
}

.global-card h3 {
    color: var(--accent);
    margin-bottom: 12px;
}

.global-card p {
    color: var(--muted);
    line-height: 1.9;
    font-size: 14px;
}

/* =========================
   BD VS WORLD
========================= */

.comparison {
    overflow-x: auto;
    background: var(--card);
    border-radius: 15px;
    border: 1px solid var(--border);
}

table {
    width: 100%;
    border-collapse: collapse;
    min-width: 650px;
}

th, td {
    padding: 20px;
    text-align: left;
    border-bottom: 1px solid var(--border);
}

th {
    background: rgba(0,217,255,.12);
    color: var(--accent);
}

td {
    color: var(--muted);
    font-size: 14px;
}

tr:hover {
    background: rgba(0,217,255,.04);
}

.comparison-note {
    margin-top: 25px;
    background: var(--card);
    padding: 25px;
    border-left: 4px solid var(--accent);
    border-radius: 10px;
    color: var(--muted);
    line-height: 1.9;
}

/* =========================
   RESEARCH
========================= */

.research-card {
    background: var(--card);
    padding: 28px;
    border-radius: 15px;
    border: 1px solid var(--border);
}

.research-card h3 {
    color: var(--accent);
    margin-bottom: 12px;
}

.research-card p {
    color: var(--muted);
    line-height: 1.9;
}

/* =========================
   MY VISION
========================= */

.vision-box {
    text-align: center;
    background: linear-gradient(135deg,
    #102b47, #10192c);
    padding: 60px 35px;
    border-radius: 20px;
    border: 1px solid var(--accent);
}

.vision-box h2 {
    color: #00d9ff;
    margin-bottom: 25px;
}

.vision-box p {
    color: #c4d0df;
    max-width: 850px;
    margin: auto;
    line-height: 2.1;
}

/* =========================
   PROJECTS
========================= */

.project-filters {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 12px;
    margin-bottom: 35px;
}

.filter-btn {
    padding: 10px 20px;
    background: var(--card);
    color: var(--text);
    border: 1px solid var(--border);
    border-radius: 30px;
    cursor: pointer;
}

.filter-btn.active {
    background: var(--accent);
    color: #07111e;
}

.project-card {
    background: var(--card);
    border-radius: 15px;
    padding: 30px;
    border: 1px solid var(--border);
}

.project-card h3 {
    color: var(--accent);
    margin-bottom: 15px;
}

.project-card p {
    color: var(--muted);
    line-height: 1.8;
}

.project-card.hidden {
    display: none;
}

/* =========================
   CONTACT
========================= */

.contact-box {
    max-width: 750px;
    margin: auto;
    text-align: center;
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 20px;
    padding: 45px;
}

.contact-box p {
    color: var(--muted);
    line-height: 1.9;
    margin: 20px 0;
}

.contact-links {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 15px;
    margin-top: 25px;
}

/* =========================
   FOOTER
========================= */

footer {
    background: var(--card);
    border-top: 1px solid var(--border);
    text-align: center;
    padding: 35px;
}

footer h3 {
    color: var(--accent);
    margin-bottom: 10px;
}

footer p {
    color: var(--muted);
    font-size: 13px;
    line-height: 2;
}

/* =========================
   SCROLL ANIMATION
========================= */

.reveal {
    opacity: 0;
    transform: translateY(35px);
    transition: .8s;
}

.reveal.show {
    opacity: 1;
    transform: translateY(0);
}

/* =========================
   BACK TO TOP
========================= */

.top-btn {
    position: fixed;
    bottom: 25px;
    right: 25px;
    background: var(--accent);
    color: #07111e;
    border: none;
    padding: 14px;
    border-radius: 50%;
    font-size: 20px;
    cursor: pointer;
    display: none;
    z-index: 999;
}

/* =========================
   MOBILE RESPONSIVE
========================= */

@media(max-width: 950px) {

    .menu-btn {
        display: block;
    }

    .nav-links {
        display: none;
        position: absolute;
        top: 70px;
        left: 0;
        width: 100%;
        padding: 25px;
        background: var(--card);
        flex-direction: column;
        align-items: flex-start;
    }

    .nav-links.open {
        display: flex;
    }

    .hero-grid,
    .about-grid {
        grid-template-columns: 1fr;
        text-align: center;
    }

    .hero-image {
        grid-row: 1;
    }

    .hero-image img {
        width: 230px;
        height: 260px;
    }

    .social-links {
        justify-content: center;
    }

    .fact-grid {
        grid-template-columns: repeat(2, 1fr);
    }

    .container {
        width: 90%;
    }
}

@media(max-width: 500px) {

    section {
        padding: 75px 0;
    }

    .section-title {
        font-size: 29px;
    }

    .hero h1 {
        font-size: 39px;
    }

    .hero h2 {
        font-size: 19px;
    }

    .contact-box {
        padding: 25px;
    }

    .vision-box {
        padding: 35px 20px;
    }
}

</style>
</head>

<body>

<!-- NAVIGATION -->

<header>
<div class="container navbar">

    <a href="#home" class="logo">RUBAYET.</a>

    <button class="menu-btn" onclick="toggleMenu()">
        ☰
    </button>

    <nav class="nav-links" id="navLinks">

        <a href="#home" onclick="closeMenu()">Home</a>
        <a href="#about" onclick="closeMenu()">About</a>
        <a href="#education" onclick="closeMenu()">Education</a>
        <a href="#expertise" onclick="closeMenu()">Expertise</a>
        <a href="#bangladesh" onclick="closeMenu()">BD Technology</a>
        <a href="#comparison" onclick="closeMenu()">BD vs World</a>
        <a href="#research" onclick="closeMenu()">Research</a>
        <a href="#projects" onclick="closeMenu()">Projects</a>
        <a href="#contact" onclick="closeMenu()">Contact</a>

        <button class="theme-btn" onclick="toggleTheme()">
            ☀ / ☾
        </button>

    </nav>

</div>
</header>


<!-- HERO SECTION -->

<section class="hero" id="home">

<div class="container hero-grid">

    <div class="reveal">

        <span class="hero-tag">
            TECHNOLOGY • INNOVATION • RESEARCH
        </span>

        <h1>
            Hello, I'm <br>
            <span>Rubayet Adnan</span>
        </h1>

        <h2>Student | Web Developer | Digital Marketer</h2>

        <p>
            Welcome to my digital world!

            I am a student, aspiring web developer,
            digital marketer, and technology enthusiast.

            I love exploring modern technologies,
            researching innovation, and discovering
            how technology can transform Bangladesh
            into a smarter and more developed nation.
        </p>

        <a href="#about" class="btn">
            Discover My Journey →
        </a>

        <div class="social-links">
            <a href="https://www.facebook.com/" target="_blank">Facebook</a>
            <a href="https://www.linkedin.com/" target="_blank">LinkedIn</a>
            <a href="https://github.com/" target="_blank">GitHub</a>
        </div>

    </div>

    <div class="hero-image reveal">

        <!-- Add your own photo as profile.jpg -->

        <img src="profile.jpg" alt="Rubayet Adnan">

    </div>

</div>

</section>


<!-- QUICK FACTS -->

<div class="facts">
<div class="container fact-grid">

    <div class="fact">
        <h2>01</h2>
        <p>Student</p>
    </div>

    <div class="fact">
        <h2>02</h2>
        <p>Web Development</p>
    </div>

    <div class="fact">
        <h2>03</h2>
        <p>Digital Marketing</p>
    </div>

    <div class="fact">
        <h2>04</h2>
        <p>Technology Research</p>
    </div>

</div>
</div>


<!-- ABOUT ME -->

<section id="about">

<div class="container">

    <h2 class="section-title">
        About <span>Me</span>
    </h2>

    <p class="section-description">
        Get to know the person behind this portfolio.
    </p>

    <div class="about-grid">

        <div class="about-box reveal">

            <h3>Who Am I?</h3>

            <p>
                My name is Rubayet Adnan.

                I am a student of Rajshahi Cantonment
                Public School & College, Bangladesh.

                Besides my academic education, I am
                passionate about web development,
                digital marketing, and modern technology.

                I believe that learning should never stop.
                I continuously explore new ideas and
                technologies to improve my knowledge
                and skills.
            </p>

        </div>

        <div class="about-box reveal">

            <h3>My Personal Information</h3>

            <div class="info-list">

                <p><strong>Name:</strong> Rubayet Adnan</p>

                <p><strong>Country:</strong> Bangladesh</p>

                <p><strong>Institution:</strong>
                Rajshahi Cantonment Public School & College</p>

                <p><strong>Profession:</strong> Student</p>

                <p><strong>Interests:</strong>
                Technology, Research, Development</p>

                <p><strong>Passion:</strong>
                Building a Digital Bangladesh</p>

            </div>

        </div>

    </div>

</div>
</section>


<!-- EDUCATION -->

<section id="education">

<div class="container">

    <h2 class="section-title">
        My <span>Education</span>
    </h2>

    <p class="section-description">
        Education is the foundation of innovation.
        My learning journey continues every day.
    </p>

    <div class="education-card reveal">

        <h3>Rajshahi Cantonment Public School & College</h3>

        <p>
            I am currently a student at Rajshahi Cantonment
            Public School & College.

            My academic journey helps me develop
            knowledge, creativity, discipline,
            and critical thinking.

            Alongside my studies, I explore the
            world of technology and digital innovation.
        </p>

    </div>

</div>
</section>


<!-- EXPERTISE -->

<section id="expertise">

<div class="container">

    <h2 class="section-title">
        My <span>Expertise & Interests</span>
    </h2>

    <p class="section-description">
        Areas that inspire me to learn, create,
        and explore new opportunities.
    </p>

    <div class="cards">

        <div class="card reveal">
            <div class="icon">💻</div>
            <h3>Web Development</h3>
            <p>
                Exploring HTML, CSS, JavaScript,
                website design, responsive interfaces,
                and modern web technologies.
            </p>
        </div>

        <div class="card reveal">
            <div class="icon">📈</div>
            <h3>Digital Marketing</h3>
            <p>
                Interested in SEO, social media marketing,
                digital branding, content strategy,
                and online business growth.
            </p>
        </div>

        <div class="card reveal">
            <div class="icon">🤖</div>
            <h3>Artificial Intelligence</h3>
            <p>
                Interested in AI, machine learning,
                automation, and the future of
                intelligent technologies.
            </p>
        </div>

        <div class="card reveal">
            <div class="icon">🔬</div>
            <h3>Technology Research</h3>
            <p>
                Exploring technological developments,
                digital transformation, innovation,
                and future possibilities.
            </p>
        </div>

    </div>

</div>
</section>


<!-- BANGLADESH TECHNOLOGY -->

<section class="bd-section" id="bangladesh">

<div class="container">

    <h2 class="section-title">
        Technology in <span>Bangladesh</span>
    </h2>

    <div class="bd-intro">

        <p>
            Bangladesh is experiencing an important
            digital transformation.

            From mobile financial services to software
            development, digital education, e-commerce,
            and online public services, technology is
            creating new opportunities for millions
            of people.

            Our country has enormous potential to
            become a stronger participant in the
            global technology industry.
        </p>

    </div>

    <div class="cards">

        <div class="bd-card reveal">
            <h3>📱 Mobile Financial Technology</h3>
            <p>
                Bangladesh has developed a strong mobile
                financial services ecosystem.

                Services such as bKash and Nagad have
                made digital payments and financial
                transactions more accessible to many people.
            </p>
        </div>

        <div class="bd-card reveal">
            <h3>💻 Software Industry</h3>
            <p>
                Bangladesh has a growing software and IT
                services industry.

                Local developers and technology companies
                work in software development, websites,
                applications, and IT-enabled services.
            </p>
        </div>

        <div class="bd-card reveal">
            <h3>🌐 Digital Bangladesh</h3>
            <p>
                Digital public services, online applications,
                digital education, and internet connectivity
                have changed how people access information
                and services.
            </p>
        </div>

        <div class="bd-card reveal">
            <h3>🛒 E-Commerce</h3>
            <p>
                Online shopping and digital business
                platforms are creating new opportunities
                for entrepreneurs, small businesses,
                and consumers.
            </p>
        </div>

        <div class="bd-card reveal">
            <h3>🌾 Agricultural Technology</h3>
            <p>
                Digital information, mobile applications,
                weather forecasting, and smart agricultural
                solutions can support farmers and improve
                agricultural productivity.
            </p>
        </div>

        <div class="bd-card reveal">
            <h3>🏥 Health Technology</h3>
            <p>
                Telemedicine, digital health records,
                and online health information can help
                improve access to healthcare services.
            </p>
        </div>

    </div>

</div>
</section>


<!-- GLOBAL TECHNOLOGY -->

<section id="global">

<div class="container">

    <h2 class="section-title">
        Technology Around <span>The World</span>
    </h2>

    <p class="section-description">
        Exploring how different countries contribute
        to global technological advancement.
    </p>

    <div class="cards">

        <div class="global-card reveal">
            <h3>🇺🇸 United States</h3>
            <p>
                A major global technology ecosystem,
                known for software platforms, cloud
                computing, AI research, semiconductor
                design, and technology entrepreneurship.
            </p>
        </div>

        <div class="global-card reveal">
            <h3>🇯🇵 Japan</h3>
            <p>
                Known for advanced robotics, precision
                engineering, electronics, automation,
                and industrial innovation.
            </p>
        </div>

        <div class="global-card reveal">
            <h3>🇰🇷 South Korea</h3>
            <p>
                A leader in consumer electronics,
                semiconductor manufacturing,
                telecommunications, and
                advanced digital infrastructure.
            </p>
        </div>

        <div class="global-card reveal">
            <h3>🇩🇪 Germany</h3>
            <p>
                Famous for industrial engineering,
                automotive technology, manufacturing
                automation, and Industry 4.0.
            </p>
        </div>

        <div class="global-card reveal">
            <h3>🇨🇳 China</h3>
            <p>
                A major technology and manufacturing
                ecosystem with developments in
                telecommunications, electric vehicles,
                AI, and digital infrastructure.
            </p>
        </div>

        <div class="global-card reveal">
            <h3>🇮🇳 India</h3>
            <p>
                A major software and IT services
                ecosystem, with growing activity
                in digital public infrastructure,
                space technology, and startups.
            </p>
        </div>

    </div>

</div>
</section>


<!-- BD VS WORLD COMPARISON -->

<section id="comparison">

<div class="container">

    <h2 class="section-title">
        Bangladesh <span>VS</span> The World
    </h2>

    <p class="section-description">
        A comparative overview of Bangladesh's
        technology ecosystem and more mature
        global technology ecosystems.
    </p>

    <div class="comparison">

        <table>

            <thead>
                <tr>
                    <th>Technology Sector</th>
                    <th>Bangladesh</th>
                    <th>Leading Global Ecosystems</th>
                </tr>
            </thead>

            <tbody>

                <tr>
                    <td>Artificial Intelligence</td>
                    <td>Growing research and adoption</td>
                    <td>More mature research and commercial ecosystems</td>
                </tr>

                <tr>
                    <td>Robotics</td>
                    <td>Emerging research and applications</td>
                    <td>Advanced industrial and research applications</td>
                </tr>

                <tr>
                    <td>Software Development</td>
                    <td>Growing IT services and software sector</td>
                    <td>Large global platforms and software companies</td>
                </tr>

                <tr>
                    <td>Semiconductors</td>
                    <td>Developing capabilities and opportunities</td>
                    <td>Established chip design and manufacturing ecosystems</td>
                </tr>

                <tr>
                    <td>Digital Payments</td>
                    <td>Strong mobile financial services adoption</td>
                    <td>Different mature digital payment ecosystems</td>
                </tr>

                <tr>
                    <td>Space Technology</td>
                    <td>Developing satellite and space capabilities</td>
                    <td>Advanced launch, satellite, and research programs</td>
                </tr>

                <tr>
                    <td>Industrial Automation</td>
                    <td>Growing adoption in selected industries</td>
                    <td>More extensive industrial automation in several countries</td>
                </tr>

                <tr>
                    <td>Research & Development</td>
                    <td>Needs greater investment and collaboration</td>
                    <td>Many countries have larger established R&D ecosystems</td>
                </tr>

            </tbody>

        </table>

    </div>

    <div class="comparison-note">

        <h3 style="color:var(--accent); margin-bottom:12px;">
            What Can Bangladesh Learn?
        </h3>

        Bangladesh does not need to copy every
        technological model from another country.

        Instead, we can learn from international
        experiences and develop solutions suited
        to our own economy, education system,
        industries, and society.

        Our priorities should include quality
        education, scientific research, local
        innovation, skilled developers, cybersecurity,
        semiconductor knowledge, and investment
        in technology-based businesses.

        The goal should be to move from being
        primarily a technology consumer toward
        becoming a technology creator.
    </div>

</div>
</section>


<!-- CHALLENGES -->

<section id="challenges">

<div class="container">

    <h2 class="section-title">
        Challenges & <span>Opportunities</span>
    </h2>

    <p class="section-description">
        Understanding the challenges is the first
        step toward building a better technological future.
    </p>

    <div class="cards">

        <div class="card reveal">
            <h3>01. Research Investment</h3>
            <p>
                Strengthening research institutions,
                laboratories, university-industry
                collaboration, and scientific funding.
            </p>
        </div>

        <div class="card reveal">
            <h3>02. Technology Education</h3>
            <p>
                Expanding practical education in
                programming, AI, electronics,
                robotics, and computer science.
            </p>
        </div>

        <div class="card reveal">
            <h3>03. Innovation Ecosystem</h3>
            <p>
                Supporting young innovators,
                startups, entrepreneurs, and
                technology-based businesses.
            </p>
        </div>

        <div class="card reveal">
            <h3>04. Cybersecurity</h3>
            <p>
                Building stronger digital security,
                privacy awareness, and responsible
                technology practices.
            </p>
        </div>

    </div>

</div>
</section>


<!-- RESEARCH INTERESTS -->

<section id="research">

<div class="container">

    <h2 class="section-title">
        My <span>Research Interests</span>
    </h2>

    <p class="section-description">
        Some of the technologies and research topics
        I want to explore and understand more deeply.
    </p>

    <div class="cards">

        <div class="research-card reveal">
            <h3>Artificial Intelligence</h3>
            <p>
                How can AI improve education,
                agriculture, healthcare, and
                public services in Bangladesh?
            </p>
        </div>

        <div class="research-card reveal">
            <h3>Semiconductor Industry</h3>
            <p>
                What opportunities exist for
                Bangladesh in chip design,
                electronics, and semiconductor education?
            </p>
        </div>

        <div class="research-card reveal">
            <h3>Smart Cities</h3>
            <p>
                How can digital infrastructure,
                intelligent transportation, and
                data systems improve urban life?
            </p>
        </div>

        <div class="research-card reveal">
            <h3>Future Internet</h3>
            <p>
                Exploring connectivity, cloud computing,
                cybersecurity, and next-generation
                communication technologies.
            </p>
        </div>

    </div>

</div>
</section>


<!-- FUTURE VISION -->

<section id="vision">

<div class="container">

    <div class="vision-box reveal">

        <h2>My Vision: A Technology-Based Bangladesh 🇧🇩</h2>

        <p>
            I dream of a Bangladesh where technology
            is not just something we use, but something
            we create.

            A Bangladesh that produces world-class
            software developers, engineers, researchers,
            scientists, innovators, and entrepreneurs.

            I want to see our country become stronger
            in Artificial Intelligence, robotics,
            semiconductor technology, space research,
            cybersecurity, and advanced manufacturing.

            I believe that our young generation has
            the creativity and potential to contribute
            to this transformation.

            My personal goal is to keep learning,
            researching, developing my skills,
            and contributing to a better technological
            future for Bangladesh.
        </p>

        <br>

        <a href="#contact" class="btn">
            Connect With Me
        </a>

    </div>

</div>
</section>


<!-- PROJECTS -->

<section id="projects">

<div class="container">

    <h2 class="section-title">
        My <span>Projects</span>
    </h2>

    <p class="section-description">
        A showcase of my development work,
        digital experiments, and future ideas.
    </p>

    <div class="project-filters">

        <button class="filter-btn active"
        onclick="filterProjects('all', this)">
        All
        </button>

        <button class="filter-btn"
        onclick="filterProjects('web', this)">
        Web Development
        </button>

        <button class="filter-btn"
        onclick="filterProjects('tech', this)">
        Technology
        </button>

    </div>

    <div class="cards">

        <div class="project-card reveal" data-category="web">
            <h3>Personal Portfolio</h3>
            <p>
                A responsive personal portfolio
                showcasing my education, skills,
                interests, and technology vision.
            </p>
        </div>

        <div class="project-card reveal" data-category="web">
            <h3>Website Design</h3>
            <p>
                Exploring creative website layouts,
                modern interfaces, and responsive
                web design.
            </p>
        </div>

        <div class="project-card reveal" data-category="tech">
            <h3>Bangladesh Tech Research</h3>
            <p>
                Exploring the development of
                technology in Bangladesh and
                comparing global technology ecosystems.
            </p>
        </div>

    </div>

</div>
</section>


<!-- CONTACT -->

<section id="contact">

<div class="container">

    <h2 class="section-title">
        Let's <span>Connect</span>
    </h2>

    <div class="contact-box reveal">

        <h2>Thank You For Visiting!</h2>

        <p>
            I am always interested in learning,
            technology, innovation, research,
            and meaningful digital projects.

            Feel free to connect with me.
        </p>

        <div class="contact-links">

            <!-- Replace these with your real links -->

            <a href="mailto:your-email@example.com" class="btn">
                Email Me
            </a>

            <a href="https://www.facebook.com/"
            target="_blank" class="btn">
                Facebook
            </a>

            <a href="https://www.linkedin.com/"
            target="_blank" class="btn">
                LinkedIn
            </a>

        </div>

    </div>

</div>
</section>


<!-- FOOTER -->

<footer>

    <h3>RUBAYET ADNAN</h3>

    <p>
        Student | Web Developer | Digital Marketer |
        Technology Enthusiast
    </p>

    <p>
        Dreaming of a Smarter and Technology-Based Bangladesh.
    </p>

    <p>
        © 2026 Rubayet Adnan. All Rights Reserved.
    </p>

</footer>


<!-- BACK TO TOP -->

<button class="top-btn" id="topBtn"
onclick="window.scrollTo({top:0, behavior:'smooth'})">
↑
</button>


<!-- JAVASCRIPT -->

<script>

// MOBILE MENU

function toggleMenu() {
    document.getElementById("navLinks")
    .classList.toggle("open");
}

function closeMenu() {
    document.getElementById("navLinks")
    .classList.remove("open");
}


// DARK AND LIGHT MODE

function toggleTheme() {
    document.body.classList.toggle("light-mode");
}


// SCROLL ANIMATION

const observer = new IntersectionObserver((entries) => {

    entries.forEach(entry => {

        if(entry.isIntersecting) {
            entry.target.classList.add("show");
        }

    });

}, {threshold: 0.12});

document.querySelectorAll(".reveal").forEach(element => {
    observer.observe(element);
});


// BACK TO TOP BUTTON

window.addEventListener("scroll", function() {

    const btn = document.getElementById("topBtn");

    if(window.scrollY > 400) {
        btn.style.display = "block";
    } else {
        btn.style.display = "none";
    }

});


// PROJECT FILTER

function filterProjects(category, button) {

    const projects = document.querySelectorAll(".project-card");

    projects.forEach(project => {

        if(category === "all" ||
        project.dataset.category === category) {

            project.classList.remove("hidden");

        } else {

            project.classList.add("hidden");

        }

    });

    document.querySelectorAll(".filter-btn")
    .forEach(btn => btn.classList.remove("active"));

    button.classList.add("active");

}

</script>

</body>
</html>
