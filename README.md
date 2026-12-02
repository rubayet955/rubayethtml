
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Rubayet Adnan | Portfolio</title>

    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Poppins', sans-serif;
            background: #0b0f19;
            color: #fff;
        }

        header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 22px 9%;
            background: #101625;
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .logo {
            font-size: 25px;
            font-weight: 800;
            color: #00e5ff;
        }

        nav a {
            color: #fff;
            text-decoration: none;
            margin-left: 25px;
            font-size: 14px;
            transition: .3s;
        }

        nav a:hover {
            color: #00e5ff;
        }

        section {
            padding: 100px 9%;
        }

        .home {
            min-height: 90vh;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 40px;
        }

        .home-content h3 {
            font-size: 24px;
            font-weight: 500;
        }

        .home-content h1 {
            font-size: clamp(38px, 6vw, 65px);
            color: #00e5ff;
            margin: 10px 0;
        }

        .home-content p {
            color: #b8c1d1;
            max-width: 550px;
            line-height: 1.8;
            margin-bottom: 30px;
        }

        .btn {
            display: inline-block;
            padding: 12px 28px;
            background: #00e5ff;
            color: #071019;
            text-decoration: none;
            border-radius: 30px;
            font-weight: 600;
            transition: .3s;
        }

        .btn:hover {
            background: #fff;
            transform: translateY(-3px);
        }

        .profile {
            width: 280px;
            height: 280px;
            border: 5px solid #00e5ff;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #00e5ff;
            font-size: 70px;
            font-weight: 800;
            box-shadow: 0 0 40px #00e5ff55;
            flex-shrink: 0;
        }

        .heading {
            text-align: center;
            font-size: 38px;
            margin-bottom: 45px;
        }

        .heading span {
            color: #00e5ff;
        }

        .about, .contact {
            background: #101625;
        }

        .about p {
            max-width: 750px;
            margin: auto;
            text-align: center;
            color: #b8c1d1;
            line-height: 2;
        }

        .skills-container, .projects-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 22px;
        }

        .skill, .project {
            background: #151e30;
            padding: 30px;
            border-radius: 15px;
            text-align: center;
            border: 1px solid #26334a;
            transition: .3s;
        }

        .skill:hover, .project:hover {
            transform: translateY(-8px);
            border-color: #00e5ff;
        }

        .skill h3, .project h3 {
            color: #00e5ff;
            margin-bottom: 12px;
        }

        .skill p, .project p {
            color: #b8c1d1;
            font-size: 14px;
            line-height: 1.7;
        }

        .contact form {
            max-width: 550px;
            margin: auto;
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        input, textarea {
            padding: 15px;
            border: 1px solid #26334a;
            border-radius: 8px;
            background: #0b0f19;
            color: white;
            font-family: inherit;
            outline: none;
        }

        input:focus, textarea:focus {
            border-color: #00e5ff;
        }

        textarea {
            height: 130px;
            resize: vertical;
        }

        button {
            border: none;
            cursor: pointer;
            font-family: inherit;
        }

        footer {
            text-align: center;
            padding: 25px;
            color: #b8c1d1;
            background: #0b0f19;
        }

        @media(max-width: 768px) {
            header {
                flex-direction: column;
                gap: 15px;
                padding: 20px 5%;
            }

            nav {
                display: flex;
                flex-wrap: wrap;
                justify-content: center;
                gap: 12px;
            }

            nav a {
                margin: 0;
            }

            .home {
                flex-direction: column-reverse;
                text-align: center;
                justify-content: center;
            }

            .home-content p {
                margin-left: auto;
                margin-right: auto;
            }

            .profile {
                width: 200px;
                height: 200px;
            }

            section {
                padding: 75px 6%;
            }
        }
    </style>
</head>

<body>

<header>
    <div class="logo">Rubayet.</div>
    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#skills">Skills</a>
        <a href="#projects">Projects</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<section class="home" id="home">
    <div class="home-content">
        <h3>Hello, I'm</h3>
        <h1>Rubayet Adnan</h1>
        <h3>Welcome to My Portfolio!</h3>
        <p>
            I'm passionate about technology, creativity, and learning new things.
            Welcome to my personal portfolio website.
        </p>
        <a href="#about" class="btn">Discover More</a>
    </div>

    <div class="profile">RA</div>
</section>

<section class="about" id="about">
    <h2 class="heading">About <span>Me</span></h2>
    <p>
        Hi! I'm Rubayet Adnan. This is my personal portfolio website.
        I'm interested in technology, creativity, and exploring new opportunities.
        I'm always excited to learn, improve my skills, and work on interesting projects.
    </p>
</section>

<section id="skills">
    <h2 class="heading">My <span>Skills</span></h2>

    <div class="skills-container">
        <div class="skill">
            <h3>HTML</h3>
            <p>Building structured web pages.</p>
        </div>

        <div class="skill">
            <h3>CSS</h3>
            <p>Creating beautiful website designs.</p>
        </div>

        <div class="skill">
            <h3>JavaScript</h3>
            <p>Making websites interactive.</p>
        </div>

        <div class="skill">
            <h3>Creative Design</h3>
            <p>Exploring creative ideas and designs.</p>
        </div>
    </div>
</section>

<section id="projects">
    <h2 class="heading">My <span>Projects</span></h2>

    <div class="projects-container">
        <div class="project">
            <h3>Project One</h3>
            <p>My first creative project will be showcased here.</p>
        </div>

        <div class="project">
            <h3>Project Two</h3>
            <p>A collection of my interesting work and ideas.</p>
        </div>

        <div class="project">
            <h3>Project Three</h3>
            <p>More exciting projects coming soon!</p>
        </div>
    </div>
</section>

<section class="contact" id="contact">
    <h2 class="heading">Contact <span>Me</span></h2>

    <form id="contactForm">
        <input type="text" placeholder="Your Name" required>
        <input type="email" placeholder="Your Email" required>
        <textarea placeholder="Your Message" required></textarea>
        <button type="submit" class="btn">Send Message</button>
    </form>
</section>

<footer>
    <p>© 2026 Rubayet Adnan. All Rights Reserved.</p>
</footer>

<script>
    document.getElementById("contactForm").addEventListener("submit", function(e) {
        e.preventDefault();
        alert("Thanks for your message! Please connect an email service to receive messages.");
        this.reset();
    });
</script>

</body>
</html>
