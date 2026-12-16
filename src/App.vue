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
        <a href="#education">Education</a>
        <a href="#contact">Contact</a>
      </div>
    </nav>
  </header>
  <main>
      <!--Header-->
      <section id="home" class="hero-section">
          <h1>Hello, I'm Noah Peterson.</h1>
          <h2>Web Development Student</h2>
          <p>
              I'm an aspiring web developer interested in building useful applications and learning new technologies.
          </p>
          <a href="#projects" class="button">View My Projects</a>
      </section>
      <!--About-->
      <section id="about">
          <h2>About Me</h2>
          <p>
              I'm a web development student at Lakeshore College with an interest in creating websites and applications. Throughout my education, I've gained experience with
              many programming languages like Python, JavaScript, and C#, as well as web technologies and database management. I'm always looking to improve my skills and learn something new.
          </p>
      </section>
      <!--Projects-->
      <section id="projects">
          <h2>My Projects</h2>
          <div class="project">
              <h3>EnigmaBooks</h3>
              <p>
                  An ecommerce bookstore application built using ASP.NET Core MVC and SQL Server.
              </p>
              <p><strong>Technologies:</strong> C#, ASP.NET Core, SQL Server, Entity Framework</p>
              <a href="https://github.com/Noah31175/EcommerceApp"
                 target="_blank"
                 rel="noopener noreferrer">
                  View GitHub Repository
              </a>
          </div>
          <div class="project">
              <h3>Duly Noted</h3>
              <p>
                  A note-taking application built using Ionic React with API integration and automated testing.
              </p>
              <p><strong>Technologies:</strong> React, TypeScript, Ionic, GraphQL</p>
              <a href="https://github.com/Noah31175/LakeshoreCollege-MDD2-DulyNoted-Fall2026"
                 target="_blank"
                 rel="noopener noreferrer">
                  View GitHub Repository
              </a>
          </div>
      </section>
      <section id="capstone">
          <h2>Capstone Project</h2>
          <div class="project">
              <h3>Papertrail</h3>
              <p>
                  A client and invoice management application designed to help freelancers and small contractors organize their work and track payments.
              </p>
              <p><strong>Technologies:</strong> Vue.js, JavaScript, C#, ASP.NET Core, SQL Server</p>
              <a href="https://github.com/Noah31175/Papertrail"
                 target="_blank"
                 rel="noopener noreferrer">
                  View GitHub Repository
              </a>
          </div>
      </section>
      <!--Skills-->
      <section id="skills">
          <h2>My Skills</h2>
          <div class="skills-list">
              <span>HTML</span>
              <span>CSS</span>
              <span>JavaScript</span>
              <span>Vue.js</span>
              <span>C#</span>
              <span>ASP.NET Core</span>
              <span>SQL Server</span>
              <span>Git & GitHub</span>
              <span>Python</span>
          </div>
      </section>
      <!--Resume-->
      <section id="resume">
          <h2>Resume</h2>
          <p>
              Interested in learning more about my experience and qualifications? View or download my resume.
          </p>
          <a href="/Noah_Peterson_Resume.pdf"
             target="_blank"
             rel="noopener noreferrer"
             class="button">
              View Resume
          </a><br />
          <a href="/Noah_Peterson_Resume.pdf"
             download
             class="button">
              Download Resume
          </a>
      </section>
      <!--Education-->
      <section id="education">
          <h2>Education</h2>
          <p><strong>Graduation:</strong> December 2026</p>
          <div class="project">
              <h3>Associate Degree of Applied Science</h3>
              <p><strong>Information Technology – Web and Software Developer</strong></p>
              <p>Lakeshore College – Cleveland, WI</p>
          </div>
          <div class="project">
              <h3>Technical Diploma</h3>
              <p><strong>Information Technology – Web Development Specialist</strong></p>
              <p>Lakeshore College – Cleveland, WI</p>
          </div>
      </section>
      <!--Contact-->
      <section id="contact">
          <h2>Contact Me</h2>
          <p>
              I'm always open to connecting, discussing opportunities, and meeting other people in the technology field.
          </p>
          <p>
              Email:
              <a href="mailto:petersonnoah0@gmail.com">
                  petersonnoah0@gmail.com
              </a>
          </p>
          <p>
              GitHub:
              <a href="https://github.com/Noah31175"
                 target="_blank"
                 rel="noopener noreferrer">
                  github.com/Noah31175
              </a>
          </p>
      </section>
  </main>
  <footer>
    <p>2026 Noah Peterson | Web Developer Portfolio</p>
  </footer>
</template>