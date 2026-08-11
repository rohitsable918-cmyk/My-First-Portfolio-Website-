<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Rohit Sable | Portfolio</title>

    <style>

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        body {
            font-family: Arial, sans-serif;
            background: #f4f7fb;
            color: #222;
        }

        /* ================= NAVBAR ================= */

        header {
            background: #080f25;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 5px 20px rgba(0,0,0,0.3);
        }

        nav {
            max-width: 1100px;
            margin: auto;
            padding: 18px 25px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        nav h2 {
            color: white;
            font-size: 22px;
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 22px;
        }

        nav ul li a {
            color: white;
            text-decoration: none;
            font-size: 15px;
            transition: 0.3s;
        }

        nav ul li a:hover {
            color: #38bdf8;
        }

        /* ================= HOME ================= */

        .hero {
            min-height: 92vh;
            padding: 50px 20px;

            display: flex;
            justify-content: center;
            align-items: center;

            text-align: center;

            background:
                radial-gradient(circle at top left, #2563eb, transparent 35%),
                radial-gradient(circle at bottom right, #7c3aed, transparent 35%),
                #080f25;

            color: white;
        }

        /* Portfolio Box */

        .portfolio-card {
            width: 100%;
            max-width: 780px;

            padding: 55px 40px;

            border: 1px solid rgba(255,255,255,0.18);
            border-radius: 30px;

            background: rgba(255,255,255,0.08);

            backdrop-filter: blur(15px);

            box-shadow:
                0 25px 60px rgba(0,0,0,0.45),
                inset 0 0 30px rgba(255,255,255,0.04);

            animation: cardShow 1s ease;
        }

        /* Profile */

        .profile-circle {
            width: 110px;
            height: 110px;

            margin: 0 auto 25px;

            display: flex;
            justify-content: center;
            align-items: center;

            border-radius: 50%;

            background: linear-gradient(135deg, #38bdf8, #8b5cf6);

            font-size: 36px;
            font-weight: bold;

            box-shadow: 0 0 40px rgba(56,189,248,0.5);

            animation: floating 3s ease-in-out infinite;
        }

        /* Welcome */

        .welcome {
            font-size: 13px;
            letter-spacing: 4px;
            color: #7dd3fc;
            margin-bottom: 20px;
        }

        /* Heading */

        .portfolio-card h1 {
            font-size: 50px;
            margin-bottom: 12px;
        }

        .portfolio-card h1 span {
            background: linear-gradient(90deg, #38bdf8, #a78bfa);

            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .portfolio-card h2 {
            font-size: 23px;
            margin-bottom: 20px;
            color: #dbeafe;
        }

        /* Introduction */

        .intro {
            max-width: 600px;
            margin: auto;

            line-height: 1.8;

            color: #cbd5e1;
        }

        /* Skills Tags */

        .info-tags {
            margin: 25px 0;
        }

        .info-tags span {
            display: inline-block;

            padding: 8px 18px;
            margin: 5px;

            border: 1px solid rgba(255,255,255,0.2);

            border-radius: 25px;

            background: rgba(255,255,255,0.08);

            color: #7dd3fc;

            font-weight: bold;

            transition: 0.3s;
        }

        .info-tags span:hover {
            transform: translateY(-5px);
            background: rgba(56,189,248,0.15);
        }

        /* Internship */

        .internship {
            margin: 15px 0 25px;
            color: #cbd5e1;
        }

        /* Button */

        .btn {
            display: inline-block;

            padding: 14px 30px;

            border-radius: 30px;

            background: linear-gradient(90deg, #38bdf8, #8b5cf6);

            color: white;

            text-decoration: none;

            font-weight: bold;

            box-shadow: 0 10px 30px rgba(56,189,248,0.25);

            transition: 0.3s;
        }

        .btn:hover {
            transform: translateY(-4px) scale(1.03);
        }

        /* ================= SECTIONS ================= */

        section {
            padding: 80px 20px;
            max-width: 1100px;
            margin: auto;
        }

        .section-title {
            text-align: center;
            font-size: 32px;
            margin-bottom: 40px;
            color: #1e3a8a;
        }

        /* About */

        .about-box {
            max-width: 800px;
            margin: auto;

            background: white;

            padding: 35px;

            border-radius: 20px;

            box-shadow: 0 10px 30px rgba(0,0,0,0.08);
        }

        .about-box p {
            line-height: 1.8;
            margin-bottom: 15px;
        }

        /* Education */

        .card {
            max-width: 700px;
            margin: auto;

            background: white;

            padding: 35px;

            text-align: center;

            border-radius: 20px;

            box-shadow: 0 10px 30px rgba(0,0,0,0.08);
        }

        .card h3 {
            color: #1e3a8a;
            margin-bottom: 12px;
        }

        /* Skills */

        .skills-container {
            display: flex;
            justify-content: center;
            gap: 25px;
            flex-wrap: wrap;
        }

        .skill-card {
            width: 280px;

            padding: 30px;

            text-align: center;

            background: white;

            border-radius: 20px;

            box-shadow: 0 10px 30px rgba(0,0,0,0.08);

            transition: 0.3s;
        }

        .skill-card:hover {
            transform: translateY(-8px);
        }

        .skill-card h3 {
            color: #2563eb;
            margin-bottom: 15px;
        }

        .skill-card p {
            line-height: 1.6;
        }

        /* Project */

        .project-card {
            max-width: 750px;
            margin: auto;

            padding: 40px;

            background: white;

            border-radius: 20px;

            box-shadow: 0 10px 30px rgba(0,0,0,0.08);

            text-align: center;
        }

        .project-card h3 {
            color: #1e3a8a;
            margin-bottom: 15px;
        }

        .project-card p {
            line-height: 1.7;
        }

        .technologies {
            margin-top: 25px;
        }

        .technologies span {
            display: inline-block;

            padding: 8px 18px;

            margin: 5px;

            border-radius: 20px;

            background: #dbeafe;

            color: #1e40af;

            font-weight: bold;
        }

        /* Contact */

        .contact-box {
            max-width: 650px;
            margin: auto;

            padding: 30px;

            background: white;

            border-radius: 20px;

            box-shadow: 0 10px 30px rgba(0,0,0,0.08);
        }

        .contact-box p {
            margin: 15px 0;
        }

        /* Footer */

        footer {
            text-align: center;

            padding: 25px;

            background: #080f25;

            color: white;
        }

        /* Animations */

        @keyframes cardShow {

            from {
                opacity: 0;
                transform: translateY(30px) scale(0.96);
            }

            to {
                opacity: 1;
                transform: translateY(0) scale(1);
            }

        }

        @keyframes floating {

            0%, 100% {
                transform: translateY(0);
            }

            50% {
                transform: translateY(-8px);
            }

        }

        /* Mobile */

        @media (max-width: 700px) {

            nav {
                flex-direction: column;
                gap: 15px;
            }

            nav ul {
                gap: 10px;
                flex-wrap: wrap;
                justify-content: center;
            }

            .portfolio-card {
                padding: 40px 20px;
            }

            .portfolio-card h1 {
                font-size: 35px;
            }

            .portfolio-card h2 {
                font-size: 20px;
            }

        }

    </style>
</head>

<body>

    <!-- ================= NAVIGATION ================= -->

    <header>

        <nav>

            <h2>Rohit Sable</h2>

            <ul>

                <li><a href="#home">Home</a></li>

                <li><a href="#about">About</a></li>

                <li><a href="#education">Education</a></li>

                <li><a href="#skills">Skills</a></li>

                <li><a href="#project">Project</a></li>

                <li><a href="#contact">Contact</a></li>

            </ul>

        </nav>

    </header>


    <!-- ================= HOME ================= -->

    <section id="home" class="hero">

        <div class="portfolio-card">

            <div class="profile-circle">
                RS
            </div>

            <p class="welcome">
                ✦ WELCOME TO MY PORTFOLIO ✦
            </p>

            <h1>
                Hi, I'm <span>Rohit Sable</span>
            </h1>

            <h2>
                Computer Engineering Student
            </h2>

            <p class="intro">
                A passionate student interested in
                <b>Web Development</b>,
                <b>Programming</b> and creating modern websites.
            </p>

            <div class="info-tags">

                <span>HTML</span>
                <span>CSS</span>
                <span>JAVA</span>

            </div>

            <p class="internship">

                💼 Internship:
                <b>Skillzway Technology</b>

            </p>

            <a href="#about" class="btn">
                Explore My Portfolio →
            </a>

        </div>

    </section>


    <!-- ================= ABOUT ================= -->

    <section id="about">

        <h2 class="section-title">
            About Me
        </h2>

        <div class="about-box">

            <p>
                Hello! My name is <b>Rohit Sable</b>.
                I am a Diploma student in Computer Engineering
                at MDA Institute of Polytechnic, Kolpa.
            </p>

            <p>
                I lerning during my internship at
                <b>Skillzway Technology</b>, where I learned
                and practiced web development concepts.
            </p>

            <p>
                I am interested in creating websites and
                improving my programming skills.
            </p>

        </div>

    </section>


    <!-- ================= EDUCATION ================= -->

    <section id="education">

        <h2 class="section-title">
            Education
        </h2>

        <div class="card">

            <h3>
                Diploma in Computer Engineering
            </h3>

            <p>
                MDA Institute of Polytechnic, Kolpa
            </p>

            <p>
                Computer Engineering
            </p>

        </div>

    </section>


    <!-- ================= SKILLS ================= -->

    <section id="skills">

        <h2 class="section-title">
            My Skills
        </h2>

        <div class="skills-container">

            <div class="skill-card">

                <h3>HTML</h3>

                <p>
                    Creating the structure of modern websites.
                </p>

            </div>


            <div class="skill-card">

                <h3>CSS</h3>

                <p>
                    Designing attractive and responsive websites.
                </p>

            </div>


            <div class="skill-card">

                <h3>Java</h3>

                <p>
                    Learning object-oriented programming
                    and Java development.
                </p>

            </div>

        </div>

    </section>


    <!-- ================= PROJECT ================= -->

    <section id="project">

        <h2 class="section-title">
            My Project
        </h2>

        <div class="project-card">

            <h3>
                Personal Portfolio Website
            </h3>

            <p>

                This is my personal portfolio website
                created using HTML and CSS.

                It contains my introduction,
                education, skills and project information.

            </p>

            <div class="technologies">

                <span>HTML</span>
                <span>CSS</span>

            </div>

        </div>

    </section>


    <!-- ================= CONTACT ================= -->

    <section id="contact">

        <h2 class="section-title">
            Contact Me
        </h2>

        <div class="contact-box">

            <p>
                <b>Name:</b> Rohit Sable
            </p>

            <p>
                <b>Institute:</b>
                MDA Institute of Polytechnic, Kolpa
            </p>

            <p>
                <b>Internship:</b>
                Skillzway Technology
            </p>

        </div>

    </section>


    <!-- ================= FOOTER ================= -->

    <footer>

        <p>
            © 2026 Rohit Sable | Personal Portfolio
        </p>

    </footer>


</body>
</html>
