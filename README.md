
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>William | Portfolio</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #0d1117;
    color: white;
    line-height: 1.6;
}

header {
    padding: 20px 8%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: #161b22;
}

.logo {
    font-size: 24px;
    font-weight: bold;
    color: #58a6ff;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 20px;
}

nav a:hover {
    color: #58a6ff;
}

.hero {
    text-align: center;
    padding: 110px 20px;
}

.hero h1 {
    font-size: clamp(36px, 7vw, 60px);
}

.hero span {
    color: #58a6ff;
}

.hero p {
    color: #8b949e;
    margin: 20px 0;
}

.btn {
    display: inline-block;
    padding: 12px 25px;
    background: #238636;
    color: white;
    text-decoration: none;
    border-radius: 8px;
    transition: 0.3s;
}

.btn:hover {
    background: #2ea043;
    transform: translateY(-3px);
}

section {
    padding: 70px 8%;
}

h2 {
    font-size: 32px;
    margin-bottom: 30px;
}

.projects {
    display: grid;
    grid-template-columns:
        repeat(auto-fit, minmax(250px, 1fr));
    gap: 25px;
}

.card {
    background: #161b22;
    padding: 25px;
    border: 1px solid #30363d;
    border-radius: 12px;
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-8px);
    border-color: #58a6ff;
}

.card h3 {
    color: #58a6ff;
    margin-bottom: 10px;
}

.card p {
    color: #8b949e;
}

.card a {
    display: inline-block;
    margin-top: 15px;
    color: #58a6ff;
    text-decoration: none;
}

.skills {
    display: flex;
    flex-wrap: wrap;
    gap: 12px;
}

.skill {
    background: #21262d;
    padding: 10px 18px;
    border-radius: 20px;
}

footer {
    text-align: center;
    padding: 30px;
    background: #161b22;
    color: #8b949e;
}

html {
    scroll-behavior: smooth;
}

@media (max-width: 600px) {
    header {
        flex-direction: column;
        gap: 15px;
    }

    nav a {
        margin: 0 8px;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">William.dev</div>

    <nav>
        <a href="#about">About</a>
        <a href="#projects">Projects</a>
        <a href="#skills">Skills</a>
    </nav>
</header>

<div class="hero">
    <h1>Hi, I'm <span>William</span></h1>

    <p>
        Engineering Enthusiast | Developer | Maker
    </p>

    <a class="btn" href="#projects">
        Explore My Projects
    </a>
</div>

<section id="about">
    <h2>About Me</h2>

    <p>
        I'm passionate about engineering, technology,
        coding and creating innovative projects.

        I enjoy designing mechanical systems,
        building electronics and bringing ideas
        to life through 3D printing.
    </p>
</section>

<section id="projects">
    <h2>Featured Projects</h2>

    <div class="projects">

        <div class="card">
            <h3>Xenon Plotter</h3>

            <p>
                A modular drawing and cutting machine
                featuring interchangeable tool heads
                and custom electronics.
            </p>

            <a href="https://github.com/"
               target="_blank" rel="noopener noreferrer">
                View Project →
            </a>
        </div>

        <div class="card">
            <h3>3D Printing Projects</h3>

            <p>
                Custom-designed 3D printed components,
                prototypes and mechanical designs.
            </p>

            <a href="https://github.com/"
               target="_blank" rel="noopener noreferrer">
                View Project →
            </a>
        </div>

        <div class="card">
            <h3>Electronics Projects</h3>

            <p>
                Projects using ESP32, Arduino,
                motors, sensors and custom circuits.
            </p>

            <a href="https://github.com/"
               target="_blank" rel="noopener noreferrer">
                View Project →
            </a>
        </div>

    </div>
</section>

<section id="skills">
    <h2>My Skills</h2>

    <div class="skills">
        <div class="skill">HTML</div>
        <div class="skill">CSS</div>
        <div class="skill">JavaScript</div>
        <div class="skill">Python</div>
        <div class="skill">Arduino</div>
        <div class="skill">ESP32</div>
        <div class="skill">CAD Design</div>
        <div class="skill">3D Printing</div>
        <div class="skill">Electronics</div>
    </div>
</section>

<footer>
    <p>© <span id="year"></span> William | Built with passion</p>
</footer>

<script>
document.getElementById("year").textContent =
    new Date().getFullYear();
</script>

</body>
</html>
