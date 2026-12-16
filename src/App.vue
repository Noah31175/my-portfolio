
<template>
  <header>
    <nav>
      <h2>Noah Peterson</h2>

      <div class="nav-links">
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#projects">Projects</a>
        <a href="#capstone">Capstone</a>
        <a href="#skills">Skills</a>
        <a href="#resume">Resume</a>
        <a href="#contact">Contact</a>
      </div>
    </nav>
  </header>

  <main>
    <section id="home" class="hero-section">
      <h1>Hello, I'm Noah Peterson.</h1>
      <h2>Web Development Student</h2>
      <p>
        I'm an aspiring web developer interested in
        building useful applications and learning new
        technologies.
      </p>
      <a href="#projects" class="button">View My Projects</a>
    </section>

    <section id="about">
      <h2>About Me</h2>
      <p>
        I'm a web development student with an interest
        in creating websites and applications. Throughout
        my education, I've gained experience with
        programming languages, web technologies, and
        database management. I'm always looking to
        improve my skills and learn something new.
      </p>
    </section>

    <section id="projects">
      <h2>My Projects</h2>

      <div class="project">
        <h3>EnigmaBooks</h3>
        <p>
          An ecommerce bookstore application built
          using ASP.NET Core MVC and SQL Server.
        </p>
        <p><strong>Technologies:</strong> C#, ASP.NET Core, SQL Server, Entity Framework</p>
        <a href="#" target="_blank">GitHub Repository</a>
      </div>

      <div class="project">
        <h3>Duly Noted</h3>
        <p>
          A note-taking application built using Ionic
          React with API integration and automated testing.
        </p>
        <p><strong>Technologies:</strong> React, TypeScript, Ionic, GraphQL</p>
        <a href="#" target="_blank">GitHub Repository</a>
      </div>
    </section>

    <section id="capstone">
      <h2>Capstone Project</h2>
      <div class="project">
        <h3>Papertrail</h3>
        <p>
          A client and invoice management application
          designed to help freelancers and small
          contractors organize their work and track payments.
        </p>
        <p><strong>Technologies:</strong> Vue.js, JavaScript, C#, ASP.NET Core, SQL Server</p>
        <a href="#" target="_blank">GitHub Repository</a>
      </div>
    </section>

    <section id="skills">
      <h2>My Skills</h2>
      <div class="skills-list">
        <span>HTML</span>
        <span>CSS</span>
        <span>JavaScript</span>
        <span>Vue.js</span>
        <span>React</span>
        <span>C#</span>
        <span>ASP.NET Core</span>
        <span>SQL Server</span>
        <span>Git & GitHub</span>
        <span>Python</span>
      </div>
    </section>

    <section id="resume">
      <h2>Resume</h2>
      <p>View or download my resume.</p>
      <a href="#" class="button">View Resume</a>
    </section>

    <section id="contact">
      <h2>Contact Me</h2>
      <p>I'm always open to connecting and discussing opportunities.</p>
      <p>Email: your-email@example.com</p>
      <a href="https://github.com/" target="_blank">GitHub</a>
    </section>
  </main>

  <footer>
    <p>© 2026 Noah Peterson | Web Developer Portfolio</p>
  </footer>
</template>
