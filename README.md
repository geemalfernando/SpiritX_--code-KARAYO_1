# MailBox

[![CI](https://github.com/geemalfernando/SpiritX_--code-KARAYO_1/actions/workflows/ci.yml/badge.svg)](https://github.com/geemalfernando/SpiritX_--code-KARAYO_1/actions/workflows/ci.yml)

MailBox is a small email-style web app built with Java Servlets and JSP in an MVC layout. Users can sign up, log in, write messages to other users, and read their inbox and sent messages. Data is stored in PostgreSQL through JDBC.

## Features

- Sign up with an email address, password, contact number and country.
- Log in and log out.
- Compose a message with a recipient, subject and body.
- View the inbox (messages sent to you) and sent messages.

## Tech stack

- Java 17
- Java Servlets 4 and JSP, with JSTL 1.2
- JDBC with the PostgreSQL driver 42.3.1
- Apache Tomcat 9 (any Servlet 4 container works)
- PostgreSQL

## Project structure

```text
Project6 Gmail/
├── src/com/cji/
│   ├── controller/   Servlets: SignIn, Login, Compose, Inbox, Sent
│   ├── service/      Database logic for sign-up, login and messages
│   ├── dto/          Data transfer object for users and messages
│   └── util/         JDBC connection helper
└── WebContent/
    ├── *.jsp         Pages (Sign-in.jsp is the welcome page)
    └── WEB-INF/
        ├── web.xml
        └── lib/      jstl and postgresql driver jars
```

## Getting started

### 1. Create the database

Create a PostgreSQL database (the default name is `cji`) and two tables. The code reads and writes these columns, so a starting schema is:

```sql
CREATE TABLE gmailusers (
    gmailaddress TEXT PRIMARY KEY,
    password     TEXT NOT NULL,
    contactno    TEXT,
    country      TEXT
);

CREATE TABLE massages (
    id           SERIAL PRIMARY KEY,
    date         TEXT,
    massage      TEXT,
    recipiant    TEXT,
    subject      TEXT,
    gmailaddress TEXT,
    states       TEXT
);
```

### 2. Set the database connection

The app reads its connection settings from environment variables:

| Variable | Default |
| --- | --- |
| `DB_URL` | `jdbc:postgresql://localhost:5432/cji` |
| `DB_USER` | `postgres` |
| `DB_PASSWORD` | empty |

Set them in your Tomcat run configuration (in STS or Eclipse: Run Configurations > Environment) or in Tomcat's `bin/setenv.sh`.

### 3. Run it

Import `Project6 Gmail` into Spring Tool Suite or Eclipse as a Dynamic Web Project, add a Tomcat 9 server, and run the project on it. Open `http://localhost:8080/<context>/` to reach the sign-in page.

### Compile from the command line

```bash
cd "Project6 Gmail"
curl -sSfLO https://repo1.maven.org/maven2/javax/servlet/javax.servlet-api/4.0.1/javax.servlet-api-4.0.1.jar
mkdir -p build/classes
javac -d build/classes -cp javax.servlet-api-4.0.1.jar $(find src -name '*.java')
```

## Known limitations

- Passwords are stored as plain text in `gmailusers`. Hash them (for example with BCrypt) before using this anywhere real.
- Table and column names keep the original spelling (`massages`, `recipiant`) so the existing SQL keeps working.
