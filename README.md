
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Pavan | Personal Portfolio</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    background: #080b16;
    color: white;
    font-family: Arial, sans-serif;
}

header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 22px 8%;
    background: #101629;
    position: sticky;
    top: 0;
    z-index: 10;
}

.logo {
    color: #00e5ff;
    font-size: 25px;
    font-weight: bold;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 22px;
    font-size: 14px;
    transition: 0.3s;
}

nav a:hover {
    color: #00e5ff;
}

section {
    padding: 90px 10%;
    min-height: 70vh;
}

.home {
    min-height: 90vh;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 40px;
}

.home h1 {
    font-size: 48px;
    margin: 15px 0;
}

.home h1 span {
    color: #00e5ff;
}

.home h3 {
    color: #00e5ff;
    font-size: 23px;
}

.home p {
    color: #b5bfd0;
    line-height: 1.8;
    max-width: 550px;
}

.profile {
    width: 260px;
    height: 260px;
    border: 4px solid #00e5ff;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    color: #00e5ff;
    font-size: 24px;
    text-align: center;
    box-shadow: 0 0 35px #00e5ff55;
}

.btn {
    display: inline-block;
    background: #00e5ff;
    color: #080b16;
    padding: 13px 25px;
    border-radius: 25px;
    margin-top: 25px;
    text-decoration: none;
    font-weight: bold;
}

.heading {
    text-align: center;
    font-size: 35px;
    margin-bottom: 40px;
}

.heading span {
    color: #00e5ff;
}

.about p {
    max-width: 850px;
    margin: auto;
    text-align: center;
    line-height: 2;
    color: #b5bfd0;
    font-size: 17px;
}

.skills-container, .project-container {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 22px;
}

.card {
    background: #121b30;
    padding: 30px;
    border-radius: 15px;
    border: 1px solid #26354d;
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-8px);
    border-color: #00e5ff;
    box-shadow: 0 0 20px #00e5ff22;
}

.card h3 {
    color: #00e5ff;
    margin-bottom: 15px;
}

.card p {
    color: #b5bfd0;
    line-height: 1.7;
}

.education {
    max-width: 700px;
    margin: auto;
    background: #121b30;
    padding: 30px;
    border-left: 4px solid #00e5ff;
    border-radius: 10px;
    line-height: 2;
}

.contact {
    text-align: center;
}

.contact p {
    color: #b5bfd0;
    margin: 15px;
}

footer {
    background: #101629;
    text-align: center;
    padding: 25px;
    color: #b5bfd0;
}

@media(max-width: 750px) {
    header {
        flex-direction: column;
        gap: 18px;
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

    .home h1 {
        font-size: 35px;
    }

    .profile {
        width: 200px;
        height: 200px;
    }

    section {
        padding: 70px 7%;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">PAVAN.</div>

    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#education">Education</a>
        <a href="#skills">Skills</a>
        <a href="#projects">Projects</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<section class="home" id="home">

    <div>
        <h3>Hello, I'm</h3>
        <h1>Arja Siva Naga<br><span>Pavan Krishna</span></h1>
        <h3>CSE - Data Science Student</h3>

        <p>
            I am a passionate technology student interested in
            Python programming, Web Development, Artificial
            Intelligence and Data Science. I love learning new
            technologies and building creative projects.
        </p>

        <a href="#about" class="btn">Explore My Portfolio</a>
    </div>

    <div class="profile">
        YOUR PHOTO
    </div>

</section>

<section class="about" id="about">
    <h2 class="heading">About <span>Me</span></h2>

    <p>
        My name is Arja Siva Naga Pavan Krishna.
        I am pursuing B.Tech in Computer Science and
        Engineering (Data Science).

        I am passionate about technology, programming
        and problem-solving. My goal is to become a skilled
        software professional and build innovative solutions.
    </p>
</section>

<section id="education">
    <h2 class="heading">My <span>Education</span></h2>

    <div class="education">
        <h3>B.Tech - CSE (Data Science)</h3>
        <p>DR. RVR NRI UNIVERSITY</p>
        <p>Agripalli, Vijayawada Rural</p>
        <p>Currently pursuing 1st Year</p>
    </div>
</section>

<section id="skills">
    <h2 class="heading">My <span>Skills</span></h2>

    <div class="skills-container">

        <div class="card">
            <h3>Python</h3>
            <p>Basic programming, functions, lists and OOP concepts.</p>
        </div>

        <div class="card">
            <h3>HTML</h3>
            <p>Creating web pages and website structures.</p>
        </div>

        <div class="card">
            <h3>CSS</h3>
            <p>Styling websites with modern layouts and designs.</p>
        </div>

        <div class="card">
            <h3>Data Science</h3>
            <p>Interested in data analysis, AI and Machine Learning.</p>
        </div>

    </div>
</section>

<section id="projects">
    <h2 class="heading">My <span>Projects</span></h2>

    <div class="project-container">

        <div class="card">
            <h3>Personal Portfolio</h3>
            <p>A responsive website to showcase my profile and skills.</p>
        </div>

        <div class="card">
            <h3>Startup Landing Page</h3>
            <p>A modern landing page designed using HTML and CSS.</p>
        </div>

        <div class="card">
            <h3>Python Programs</h3>
            <p>Beginner Python programs and problem-solving exercises.</p>
        </div>

    </div>
</section>

<section id="contact" class="contact">
    <h2 class="heading">Contact <span>Me</span></h2>

    <p>Interested in connecting or collaborating?</p>
    <p>Email: YOUR_EMAIL@gmail.com</p>
    <p>Location: Andhra Pradesh, India</p>

    <a href="https://www.linkedin.com/" class="btn">
        LinkedIn Profile
    </a>
</section>

<footer>
    <p>© 2026 Pavan | Personal Portfolio</p>
    <p>Designed with HTML & CSS</p>
</footer>

</body>
</html>
