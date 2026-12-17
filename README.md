
<h1 align="center">Deepanshu Prashar</h1>

<h3 align="center">
Java Backend Developer | Software Engineer | Data Science
</h3>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&duration=3000&pause=1200&color=58A6FF&center=true&vCenter=true&width=650&height=45&lines=Java+%7C+Spring+Boot+%7C+Microservices;Building+Secure+and+Scalable+REST+APIs;Backend+Engineering+%26+System+Design;Turning+Business+Problems+Into+Software+Solutions" alt="Typing Animation"/>
</p>

<p align="center">
  <a href="https://deep2555.github.io/">
    <img src="https://img.shields.io/badge/Portfolio-Visit%20Website-36BC9B?style=for-the-badge&logo=googlechrome&logoColor=white"/>
  </a>
  <a href="https://www.linkedin.com/in/deepanshu-prashar-2b6a9116a/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
  <a href="mailto:dprashar.work@gmail.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/>
  </a>
  <a href="https://github.com/deep2555">
    <img src="https://img.shields.io/badge/GitHub-161B22?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=deep2555&label=Profile+Views&color=1F6FEB&style=flat-square"/>
  <img src="https://img.shields.io/badge/Focus-Backend%20Engineering-36BC9B?style=flat-square"/>
</p>

---

## 👨‍💻 About Me

<img align="right" width="240" alt="Developer Coding" src="https://raw.githubusercontent.com/devSouvik/devSouvik/master/gif3.gif"/>

I am a **Java Backend Developer** with a professional background in enterprise software development and a Master's degree in Data Science and Analytics.

I focus on transforming complex business requirements into structured, secure and maintainable software solutions.

- Enterprise backend application development
- REST API design and integration
- Object-oriented programming and system design
- Database architecture and management
- Cloud-native and distributed applications
- Software products and web development

<br clear="all"/>

### Developer Identity

```java
public record Developer(
    String name,
    String role,
    String[] expertise,
    String mission
) {
    public static void main(String[] args) {

        var developer = new Developer(
            "Deepanshu Prashar",
            "Java Backend Developer",
            new String[]{
                "Java",
                "Spring Boot",
                "Microservices",
                "REST APIs",
                "System Design",
                "Data Science"
            },
            "Build software that solves real problems."
        );

        System.out.println(developer.mission());
    }
}
```

---

## 🛠️ Technology Stack

<table>
  <tr>
    <td><b>Programming</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=java,python,js&theme=dark" height="42"/>
      <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square"/>
    </td>
  </tr>
  <tr>
    <td><b>Backend Development</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=spring,hibernate,maven&theme=dark" height="42"/>
    </td>
  </tr>
  <tr>
    <td><b>Databases</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=mysql&theme=dark" height="42"/>
    </td>
  </tr>
  <tr>
    <td><b>Cloud & DevOps</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=aws,docker,kubernetes,terraform&theme=dark" height="42"/>
    </td>
  </tr>
  <tr>
    <td><b>Frontend</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=html,css,js&theme=dark" height="42"/>
    </td>
  </tr>
  <tr>
    <td><b>Developer Tools</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=git,github,postman,vscode,eclipse&theme=dark" height="42"/>
    </td>
  </tr>
</table>

---

## 🚀 Featured Software Projects

### 📦 Order Processing System

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Concurrency](https://img.shields.io/badge/Concurrency-Multithreading-blue?style=flat-square)
![OOP](https://img.shields.io/badge/Architecture-OOP-green?style=flat-square)

**Problem**

Concurrent customer orders can create race conditions, inconsistent inventory records and overselling.

**Engineering Approach**

- Concurrent order processing using Java multithreading.
- Thread-safe inventory management.
- Synchronization and ReentrantLock.
- Structured logging and exception handling.
- File-based order intake.

**Architecture**

```mermaid
flowchart LR
    A[Order Input] --> B[Order Queue]
    B --> C[Processing Engine]
    C --> D[Inventory Validation]
    D --> E[Transaction Logging]
    D --> F[Order Result]
```

<a href="https://deep2555.github.io/?demo=order">
  <img src="https://img.shields.io/badge/▶_Live_Demo-249B73?style=for-the-badge"/>
</a>

---

### 🍔 Online Food Delivery Backend

![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![REST](https://img.shields.io/badge/REST-API-blue?style=flat-square)

**Problem**

Food delivery platforms require structured backend services to manage users, authorization, orders and database transactions.

**Engineering Approach**

- RESTful API architecture.
- User authentication and role-based authorization.
- Controller-Service-Repository separation.
- JPA and MySQL database integration.
- Order management workflows.

**Architecture**

```mermaid
flowchart LR
    A[Client] --> B[REST Controller]
    B --> C[Service Layer]
    C --> D[Repository]
    D --> E[(MySQL)]
```

<a href="https://deep2555.github.io/?demo=food">
  <img src="https://img.shields.io/badge/▶_API_Demo-249B73?style=for-the-badge"/>
</a>

---

### 🏭 Smart Warehouse & Logistics System

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Logistics](https://img.shields.io/badge/Domain-Logistics-blue?style=flat-square)
![OOP](https://img.shields.io/badge/Design-OOP-green?style=flat-square)

**Problem**

Warehouses need to track cargo locations, validate storage availability and maintain accurate transaction records.

**Engineering Approach**

- Two-dimensional warehouse grid.
- Cargo placement and removal.
- Object-oriented cargo modeling.
- Storage location validation.
- Transaction history management.

<a href="https://deep2555.github.io/?demo=warehouse">
  <img src="https://img.shields.io/badge/▶_Live_Demo-249B73?style=for-the-badge"/>
</a>

> Interactive demos use browser-based simulations to illustrate each project's engineering logic.

---

## 📊 Additional Projects

| Project | Domain | Technology |
|---------|--------|------------|
| [Car Price Prediction](https://github.com/deep2555/Car-Price-Prediction) | Machine Learning | Python, Jupyter |
| [Client-Server Communication](https://github.com/deep2555/Client-Server-Communication) | Networking | Java |
| [Stock Trading](https://github.com/deep2555/Stock-Trading) | Financial Software | Java |
| [iEducate Website](https://github.com/deep2555/iEducate-web) | Web Development | HTML, CSS, JS |

---

## 💼 Professional Experience

### Java Backend Developer
**Newgen Software Pvt. Ltd. | Noida, India**

June 2021 – November 2022

- Enterprise-grade backend application development.
- REST API and database-driven module development.
- Java, Spring Boot, Hibernate and SQL integration.
- Transactional consistency and database operations.
- Agile development and cross-functional collaboration.
- Code reviews, debugging and issue resolution.

---

## 🎓 Education

### MSc — Data Science and Analytics

**Berlin School of Business and Innovation, Germany**

October 2022 – May 2024

Academic focus on data analysis, machine learning and data-driven software solutions.

---

## ⚙️ Engineering Philosophy

```mermaid
flowchart LR
    A[Understand] --> B[Design]
    B --> C[Develop]
    C --> D[Test]
    D --> E[Improve]
```

My goal is to create software that is:

- Reliable
- Secure
- Maintainable
- Scalable
- Focused on real business problems

---

## 🌐 Professional Portfolio

<p align="center">
  <a href="https://deep2555.github.io/">
    <img src="https://img.shields.io/badge/Explore_My_Portfolio-36BC9B?style=for-the-badge&logo=googlechrome&logoColor=white"/>
  </a>
</p>

Explore my professional experience, technical expertise, project architecture and interactive software demonstrations.

---

## 🤝 Let's Connect

<p align="center">
  <a href="https://www.linkedin.com/in/deepanshu-prashar-2b6a9116a/">
    <img src="https://skillicons.dev/icons?i=linkedin" height="45"/>
  </a>
  <a href="https://github.com/deep2555">
    <img src="https://skillicons.dev/icons?i=github" height="45"/>
  </a>
  <a href="mailto:dprashar.work@gmail.com">
    <img src="https://skillicons.dev/icons?i=gmail" height="45"/>
  </a>
</p>

<p align="center">
  <b>Open to software engineering opportunities,
  digital product development and technical collaborations.</b>
</p>

<p align="center">
  <i>Code. Build. Solve. Repeat.</i>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,100:36BC9B&height=100&section=footer" width="100%"/>
