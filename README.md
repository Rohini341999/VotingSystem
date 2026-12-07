# Online Voting System

![Java](https://img.shields.io/badge/Java-JSP%20%2F%20Servlet-orange)
![MySQL](https://img.shields.io/badge/MySQL-5.x-4479A1)
![Eclipse](https://img.shields.io/badge/IDE-Eclipse-2C2255)

A Java web application that lets students register, log in, vote for their preferred
programming language, and view live voting statistics. Built as a college project with
JSP, servlets, and MySQL.

> **Status:** legacy coursework (2020). Kept for reference; not production-ready.

---

## Features

- Student sign-up with name, username, password, email, and mobile number.
- Login with one vote per student.
- Voting page with a fixed set of language options.
- Live results page with vote counts per language.
- Contact page and a simple session-based flow.
- MySQL persistence through JDBC.

## Tech stack

| Layer | Technology |
|-------|------------|
| View | JSP, HTML, CSS, JavaScript |
| Controller | Java servlets |
| Persistence | MySQL + JDBC (`mysql-connector-java`) |
| Server | Apache Tomcat (Servlet 3.x) |
| IDE | Eclipse Dynamic Web Project |

## Repository layout

```
.
├── WebContent/
│   ├── index.jsp, login.jsp, register.jsp
│   ├── vote.jsp, vote-stats.jsp, contact.jsp
│   ├── WEB-INF/web.xml
│   ├── WEB-INF/lib/          # servlet, JSTL, MySQL, JSON jars
│   └── assets/, images/, styles/
├── .classpath, .project      # Eclipse metadata
└── Rohini Koli onlinevotingsystem report - 4826.docx
```

## Run it

1. Install **JDK 8+**, **Apache Tomcat 9**, and **MySQL 5.7+**.
2. Create the database and tables used by the servlet layer (see the report for the
   schema).
3. Set the database environment variables (defaults point at a local MySQL instance):

   ```bash
   export DB_URL="jdbc:mysql://localhost:3306/votingdatabase"
   export DB_USER="root"
   export DB_PASSWORD="your-password"
   ```

4. Import the folder into Eclipse as an existing Dynamic Web Project.
5. Add Tomcat as the target runtime and deploy.
6. Open `http://localhost:8080/VotingSystem/`.

> The `WEB-INF/lib` jars are from the original Eclipse setup. Compiled classes are
> generated locally (`build/` is ignored).

## Security notes

- Database credentials now come from `DB_URL`, `DB_USER`, and `DB_PASSWORD`. An earlier
  version hardcoded the MySQL root password; **rotate it** if this database is
  reachable, since git history still contains it.
- Passwords are stored as plain text in the original schema. Use BCrypt/Argon2 if you
  revive this project.
- The project predates CSRF protections and modern session hardening.

## Author

**Rohini Koli**

- GitHub: [@Rohini341999](https://github.com/Rohini341999)

## Note

Academic project from 2020. The written report and screenshots are included as a `.docx`
file.
