<a id="readme-top"></a>

<!-- PROJECT SHIELDS -->
[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]

<!-- PROJECT LOGO -->
<br />
<div align="center">
  <h3 align="center">tuntask</h3>

  <p align="center">
    Task management application with Vue.js frontend and Spring Boot backend
    <br />
    <br />
    <a href="https://github.com/rendysptra/tuntask/issues/new?labels=bug">Report Bug</a>
    ·
    <a href="https://github.com/rendysptra/tuntask/issues/new?labels=enhancement">Request Feature</a>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#troubleshooting">Troubleshooting</a></li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#contact">Contact</a></li>
  </ol>
</details>

<!-- ABOUT THE PROJECT -->
## About The Project

![tuntask Login Page][login-screenshot]

**tuntask** is a task management application built with modern tech stack. The application provides a clean and simple interface to manage daily tasks with authentication and authorization features using JWT.

**Key Features:**
* User authentication (register/login) with JWT token
* Create, read, update, and delete tasks
* Secure REST API with Spring Security
* Responsive Vue.js frontend
* PostgreSQL database for production, H2 for development

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Built With

* [![Vue][Vue.js]][Vue-url]
* [![Spring][Spring.io]][Spring-url]
* [![PostgreSQL][PostgreSQL.org]][PostgreSQL-url]

**Tech Stack Detail:**
* **Frontend:** Vue.js 3, Vite, Axios
* **Backend:** Spring Boot 4.0.8, Spring Security, JWT, JPA
* **Database:** H2 (dev), PostgreSQL (prod)
* **Java Version:** 21

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- GETTING STARTED -->
## Getting Started

To get a local copy up and running, follow these steps.

### Prerequisites

Make sure you have installed:
* Node.js 18+
  ```sh
  node --version
  ```
* Java 21
  ```sh
  java --version
  ```
* Maven (included via Maven Wrapper)

### Installation

1. Clone the repo
   ```sh
   git clone https://github.com/rendysptra/tuntask.git
   cd tuntask
   ```

2. **Backend Setup** - Configure environment variables and JWT secret
   
   Copy `.env.example` to `.env`:
   ```sh
   cd backend
   cp .env.example .env
   ```
   
   Generate JWT_SECRET using openssl:
   ```sh
   openssl rand -base64 64
   ```
   
   Output will be a base64 string ~88 characters. Example:
   ```
   vtFA4TRHOF8koYYlHJUVaGXELz/Dmd/bSG3FAselwBbck2SMllncpyUXUrJVsByQiagGedavURYMAyhnJ0jCLA==
   ```
   
   Edit `backend/.env` and set JWT_SECRET with the generated value:
   ```
   JWT_SECRET=vtFA4TRHOF8koYYlHJUVaGXELz/Dmd/bSG3FAselwBbck2SMllncpyUXUrJVsByQiagGedavURYMAyhnJ0jCLA==
   ```
   
   **Important:** 
   - String must be valid base64 (only A-Z, a-z, 0-9, +, /, =)
   - Don't use placeholder with underscore (_)
   - Minimum 64 characters
   
   Ensure `TaskApplication.java` loads .env variables to System properties:
   ```java
   package com.rendysaptra.task;
   
   import org.springframework.boot.SpringApplication;
   import org.springframework.boot.autoconfigure.SpringBootApplication;
   import io.github.cdimascio.dotenv.Dotenv;
   
   @SpringBootApplication
   public class TaskApplication {
   
       public static void main(String[] args) {
           Dotenv dotenv = Dotenv.configure()
                   .ignoreIfMissing()
                   .load();
           
           dotenv.entries().forEach(entry -> 
               System.setProperty(entry.getKey(), entry.getValue())
           );
           
           SpringApplication.run(TaskApplication.class, args);
       }
   }
   ```
   
   Key point: `dotenv.entries().forEach()` loop sets each env var from .env to System properties so Spring Boot @Value resolver can access JWT_SECRET.

3. **Run Backend**
   ```sh
   cd backend
   ./mvnw spring-boot:run
   ```
   
   Server will start at `http://localhost:8080`

4. **Frontend Setup** - Install dependencies
   ```sh
   cd frontend
   npm install
   ```

5. **Run Frontend**
   ```sh
   npm run dev
   ```
   
   Frontend will start at `http://localhost:5173`

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- USAGE -->
## Usage

![tuntask Task Page][task-screenshot]

### API Endpoints

Application provides the following REST API endpoints:

**Authentication:**
* `POST /api/v1/auth/register` - Register new user
* `POST /api/v1/auth/login` - Login user and generate JWT token

**Tasks:**
* `GET /api/v1/tasks` - Get all tasks for authenticated user
* `POST /api/v1/tasks` - Create new task
* `PUT /api/v1/tasks/{id}` - Update existing task
* `DELETE /api/v1/tasks/{id}` - Delete task

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- TROUBLESHOOTING -->
## Troubleshooting

### Backend Error: "Could not resolve placeholder 'JWT_SECRET'"

**Cause:** .env file does not exist or Dotenv is not setting System properties.

**Fix:**
1. Make sure `.env` file exists in `backend/` directory
2. Ensure `TaskApplication.java` has `dotenv.entries().forEach(entry -> System.setProperty(...))` code
3. Restart backend

### Backend Error: "Illegal base64 character: '_'"

**Cause:** JWT_SECRET value is not valid base64 (contains underscore or invalid character).

**Fix:**
1. Generate valid base64: `openssl rand -base64 64`
2. Update `.env` with generated value
3. Ensure string only contains: A-Z, a-z, 0-9, +, /, =

### Port 8080 Already in Use

**Fix:**
```bash
lsof -i :8080 | grep LISTEN | awk '{print $2}' | xargs kill -9
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ROADMAP -->
## Roadmap

- [ ] CI/CD Pipeline Improvements
    - [ ] Fully automatic PR creation for newly pushed branches
    - [ ] Automatic merge for PRs that pass CI tests
    - [ ] Rollback capability to previous commits

See the [open issues](https://github.com/rendysptra/tuntask/issues) for a full list of proposed features (and known issues).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTRIBUTING -->
## Contributing

Contributions are what make the open source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

If you have a suggestion that would make this better, please fork the repo and create a pull request. You can also simply open an issue with the tag "enhancement".
Don't forget to give the project a star! Thanks again!

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTACT -->
## Contact

**rendysptra**
* Email: rendysyhptra2057@gmail.com
* LinkedIn: [muhammad-rendy-syahputra](https://www.linkedin.com/in/muhammad-rendy-syahputra/)

**alifsyach2005-creator**
* Email: alifsyach2005@gmail.com
* LinkedIn: [muhammad-alifsyach](https://www.linkedin.com/in/muhammad-alifsyach-33378b2b6/)

**Project Link:** [https://github.com/rendysptra/tuntask](https://github.com/rendysptra/tuntask)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- MARKDOWN LINKS & IMAGES -->
[contributors-shield]: https://img.shields.io/github/contributors/rendysptra/tuntask.svg?style=for-the-badge
[contributors-url]: https://github.com/rendysptra/tuntask/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/rendysptra/tuntask.svg?style=for-the-badge
[forks-url]: https://github.com/rendysptra/tuntask/network/members
[stars-shield]: https://img.shields.io/github/stars/rendysptra/tuntask.svg?style=for-the-badge
[stars-url]: https://github.com/rendysptra/tuntask/stargazers
[issues-shield]: https://img.shields.io/github/issues/rendysptra/tuntask.svg?style=for-the-badge
[issues-url]: https://github.com/rendysptra/tuntask/issues
[login-screenshot]: images/login-page.png
[task-screenshot]: images/task-page.png
[Vue.js]: https://img.shields.io/badge/Vue.js-35495E?style=for-the-badge&logo=vuedotjs&logoColor=4FC08D
[Vue-url]: https://vuejs.org/
[Spring.io]: https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring&logoColor=white
[Spring-url]: https://spring.io/projects/spring-boot
[PostgreSQL.org]: https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white
[PostgreSQL-url]: https://www.postgresql.org/


