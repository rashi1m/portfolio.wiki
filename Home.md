
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Rashi Panchal - Software Engineer Portfolio</title>
    <!-- Bootstrap CDN -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0-alpha1/dist/css/bootstrap.min.css" rel="stylesheet">
    <!-- Custom CSS -->
    <style>


        body {
            font-family: Arial, sans-serif;
           background-color: #666;
            background-size: cover;
            background-repeat: no-repeat;
            color: black; /* Change text color for visibility */
           
        }

        /* Typewriter effect */
        .typewriter h1, .typewriter h2 {
           
            overflow: hidden;
            border-right: .15em solid #000;
            white-space: nowrap;
            margin: 0 auto;
            letter-spacing: .15em;
            animation: typing 3.5s steps(40, end), blink-caret .75s step-end infinite;
        }

        @keyframes typing {
            from { width: 0; }
            to { width: 100%; }
        }

        @keyframes blink-caret {
            from, to { border-color: transparent; }
            50% { border-color: black; }
        }

        .hero-section {
            height: 100vh;
            background-image: url('data:image/jpeg;base64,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');
            background-size: cover;
            display: flex;
            justify-content: center;
            align-items: center;
            color: white;
            position: relative;
            
        }

        /* Overlay for better text visibility */
        .hero-section::after {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0, 0, 0, 0.5); /* Adjust the opacity as needed */
            z-index: 1;
        }

        .hero-content {
            text-align: left;
            position: relative;
            z-index: 2; /* Ensure content is above overlay */
        }

        .hero-img {
            max-width: 100%;
            border-radius: 50%;
        }

        .about-section, .skills-section, .projects-section, .education-section, .experience-section, .contact-section {
            padding: 50px 0;
        }

        .about-img, .skills-img {
            max-width: 100%;
            border-radius: 8px;
        }

        .skills-list {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            justify-content: center;
        }

        .skill-item {
            background-color: #007bff;
            color: white;
            padding: 10px 15px;
            border-radius: 25px;
            font-size: 16px;
        }

        .footer {
            background-color: #333;
            color: white;
            padding: 20px;
            text-align: center;
        }

        .card {
            border: none;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
            transition: transform 0.2s;
        }

        .card:hover {
            transform: translateY(-10px);
        }

        .card-img-top {
            max-height: 200px;
            object-fit: cover;
        }

        .card-body h5 {
            font-size: 1.25rem;
            font-weight: 600;
        }

        .card-text {
            font-size: 1rem;
            color: #666;
        }

        .btn-view {
            background-color: #007bff;
            color: white;
            border: none;
        }

        .btn-view:hover {
            background-color: #0056b3;
        }

        /* Experience Section */
        .experience-item {
            margin-bottom: 30px;
        }

        .experience-item h5 {
            font-size: 1.2rem;
            font-weight: 600;
        }

        .experience-item p {
            font-size: 1rem;
            color: #666;
        }

        /* Navbar Customization */
        .navbar {
            background-color: #003366; /* Dark Blue */
        }

        .navbar-nav .nav-link {
            color: white; /* White text for nav links */
        }

        .navbar-nav .nav-link:hover {
            color: #ffcc00; /* Color on hover */
        }
    </style>
</head>
<body>

    <!-- Navbar -->
    <nav class="navbar navbar-expand-lg navbar-light sticky-top">
        <div class="container-fluid">
            <a class="navbar-brand" href="#">Rashi Panchal Portfolio</a>
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav" aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="navbarNav">
                <ul class="navbar-nav ms-auto">
                    <li class="nav-item">
                        <a class="nav-link" href="#home">Home</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#projects">Projects</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#about">About</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#skills">Skills</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#education">Education</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#experience">Experience</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#contact">Contact</a>
                    </li>
                </ul>
            </div>
        </div>
    </nav>

    <!-- Hero Section with Image and Typewriter Effect -->
    <section id="home" class="hero-section">
        <div class="container">
            <div class="row align-items-center">
                <div class="col-md-6">
                    <img src="C:\Users\dell\Downloads\440732401_1151787702631822_3517887218323439610_n-fotor-20240614221210.jpg" alt="Your Image" class="hero-img">
                </div>
                <div class="col-md-6 hero-content">
                    <div class="typewriter">
                        <h1>Hello, I'm Rashi Panchal</h1>
                        <h2>I am Java Developer</h2>
                    </div>
                    <a href="#projects" class="btn btn-primary mt-3 text-center">View My Work</a>
                </div>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="about-section">
        <div class="container">
            <div class="row align-items-center">
                <div class="col-md-6">
                    <h2>About Me</h2>
                    <p>
                        I am a results-driven and highly motivated Java Developer with hands-on experience in full-stack development, specializing in Java, Spring Boot, and Hibernate. I am proficient in building scalable, high-performance web applications and APIs, with a solid understanding of the software development lifecycle (SDLC) and object-oriented programming (OOP).
                    </p>
                    <p>
                        I have experience working with databases like MySQL and PostgreSQL, and I am adept at integrating backend services with RESTful APIs. I am eager to leverage my strong problem-solving skills and passion for software development in an entry-level Java Developer role.
                    </p>
                    <a href="#contact" class="btn btn-primary mt-3">Get in Touch</a>
                </div>
                <div class="col-md-6">
                    <img src="C:\Users\dell\Downloads\440732401_1151787702631822_3517887218323439610_n-fotor-20240614221210.jpg" alt="About Image" class="about-img">
                </div>
            </div>
        </div>
    </section>

    <!-- Skills Section -->
    <section id="skills" class="skills-section bg-light">
        <div class="container">
            <h2 class="text-center mb-5">My Skills</h2>
            <h5 class="text-center">Languages: Java, SQL</h5>
            <h5 class="text-center">Frameworks: Spring, Spring Boot, Spring MVC, Hibernate, REST APIs, JPA</h5>
            <h5 class="text-center">Web Technologies: Servlet, JSP, HTML, CSS</h5>
            <h5 class="text-center">Databases: MySQL, PostgreSQL</h5>
            <h5 class="text-center">Development Tools: Maven, Git, IntelliJ IDEA, Eclipse</h5>
            <h5 class="text-center">Methodologies: OOP, SDLC</h5>
        </div>
    </section>

    <!-- Projects Section -->
    <section id="projects" class="projects-section">
        <div class="container">
            <h2 class="text-center mb-5">My Projects</h2>
            <div class="row">
                <!-- Project 1 -->
                <div class="col-md-4">
                    <div class="card">
                        <img src="https://via.placeholder.com/400" class="card-img-top" alt="Project Image 1">
                        <div class="card-body">
                            <h5 class="card-title">Connexus: SmartContact Application</h5>
                            <p class="card-text">Developed a Java-based Spring Boot application for efficient contact management, simplifying storage, retrieval, and organization of contacts.</p>
                            <a href="https://github.com/rashi1m/Connexus" class="btn btn-view">View Project</a>
                        </div>
                    </div>
                </div>
                <!-- Add more projects as needed -->
            </div>
        </div>
    </section>

    <!-- Education Section -->
    <section id="education" class="education-section bg-light">
        <div class="container">
            <h2 class="text-center mb-5">Education</h2>
            <h5>Bachelor of Computer Applications (BCA)</h5>
            <p>Indira Gandhi National Open University (IGNOU) | July 2023 – Present</p>
        </div>
    </section>

    <!-- Experience Section -->
    <section id="experience" class="experience-section">
        <div class="container">
            <h2 class="text-center mb-5">Experience</h2>
            <div class="experience-item">
                <h5>Internship at XYZ Company</h5>
                <p>June 2022 - August 2022</p>
                <p>Worked on developing and maintaining web applications using Java and Spring Boot.</p>
            </div>
            <!-- Add more experience as needed -->
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="contact-section bg-light">
        <div class="container">
            <h2 class="text-center mb-5">Contact Me</h2>
            <form>
                <div class="mb-3">
                    <label for="name" class="form-label">Name</label>
                    <input type="text" class="form-control" id="name" required>
                </div>
                <div class="mb-3">
                    <label for="email" class="form-label">Email</label>
                    <input type="email" class="form-control" id="email" required>
                </div>
                <div class="mb-3">
                    <label for="message" class="form-label">Message</label>
                    <textarea class="form-control" id="message" rows="3" required></textarea>
                </div>
                <button type="submit" class="btn btn-primary">Send Message</button>
            </form>
        </div>
    </section>

    <!-- Footer -->
    <footer class="footer">
        <div class="container">
            <p>&copy; 2024 Rashi Panchal. All Rights Reserved.</p>
        </div>
    </footer>

    <!-- Bootstrap JS and dependencies -->
    <script src="https://cdn.jsdelivr.net/npm/@popperjs/core@2.11.6/dist/umd/popper.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0-alpha1/dist/js/bootstrap.min.js"></script>
</body>
</html>
