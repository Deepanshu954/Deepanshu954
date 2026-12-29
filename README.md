<a href="https://deepanshu954.onrender.com">
  <img src="assets/banner.jpg" alt="Deepanshu Chauhan. Backend engineer. Java, Spring Boot, distributed systems." width="100%">
</a>

<p align="center">
  <a href="https://deepanshu954.onrender.com"><b>Portfolio</b></a> &nbsp;·&nbsp;
  <a href="https://deepanshu954.onrender.com/Deepanshu-Chauhan-Resume.pdf"><b>Résumé</b></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/deepanshu954/"><b>LinkedIn</b></a> &nbsp;·&nbsp;
  <a href="https://leetcode.com/u/Deepanshu954/"><b>LeetCode</b></a> &nbsp;·&nbsp;
  <a href="mailto:deepanshu95488@gmail.com"><b>deepanshu95488@gmail.com</b></a>
</p>

I'm a final-year Computer Science student at Bennett University who likes finding out why systems slow down or break, and fixing it.
I work mostly in **Java and Spring Boot**. **I'm looking for a software engineering role and graduate in May 2027.**

## TinyScale, a URL shortener that survives failures

[**Try it live**](https://deepanshu954.me) &nbsp;·&nbsp; [**Code**](https://github.com/Deepanshu954/distributed-url-shortener) &nbsp;·&nbsp; [**Test report**](https://github.com/Deepanshu954/distributed-url-shortener/blob/master/docs/load-test.md) &nbsp;·&nbsp; Java 21, Spring Boot, PostgreSQL, Redis, Kafka, Docker

Shortening a link is easy. The hard part is staying fast when everyone opens the same link, and staying up when a part of the system dies.

| I tested | Result |
|---|---|
| 1,000 redirects a second for a minute | **0 of 60,001 failed**, 95% answered within **7.3 ms** |
| Stopping both database replicas, Redis, Kafka and one app server, one after another | **0 of 13,797 redirects failed** |

<sub>The full Docker stack and the load generator on one 4-core machine, 22 December 2026.</sub>

```mermaid
flowchart LR
    Visitor --> Nginx[nginx] --> App[2 app servers]
    App -->|popular links| Redis[(Redis)]
    App -->|all other links| Shards[(PostgreSQL<br/>2 shards + replicas)]
    App -.->|clicks, in the background| Kafka[(Kafka)] --> Analytics[(Click statistics)]
```

- **Consistent hashing** spreads the links over the databases, so adding one moves about a third of the links instead of nearly all.
- **Redis answers popular links.** When an entry is missing, one request reloads it while the others wait.
- **Every dependency has a circuit breaker,** so a broken part is skipped, not waited for.

## More projects

| Project | What it does | Built with |
|---|---|---|
| [**Sentinel**](https://github.com/Deepanshu954/sentinel) | Predicts API traffic and adds or removes servers before the load arrives | Go, Java, Python, Kafka |
| [**EventPulse**](https://github.com/Deepanshu954/event-pulse) ([live](https://event-pulse-rose.vercel.app)) | Ticket booking that keeps the seat count right when many people book at once | Java, Spring Boot, PostgreSQL, React |
| [**Mystic India**](https://github.com/Deepanshu954/Mystic_India) ([live](https://mystic-india.netlify.app)) | Explore every Indian state and plan a trip day by day | React, TypeScript |
| [**System Design Lab**](https://github.com/Deepanshu954/SystemDesignLab) ([live](https://systemdes.vercel.app)) | Learn system design with case studies and a capacity calculator | Java, Spring Boot, Next.js |
| [**QueryPilot AI**](https://github.com/Deepanshu954/QueryPilot-AI) ([live](https://ask-querypilot.onrender.com)) | Ask a database in plain words and get an answer, a chart and the SQL behind it | Python, FastAPI, LangGraph, React |

## At a glance

- **Problem solving:** 700+ DSA problems, LeetCode contest rating 1600+, CodeChef 3-star ([my solutions](https://github.com/Deepanshu954/LeetCode))
- **Skills:** Java, C++, Spring Boot, Spring Security, JPA/Hibernate, PostgreSQL, Redis, Kafka, Docker, AWS, Git
- **Education:** B.Tech Computer Science, Bennett University, 2023 to 2027, CGPA 8.33
- **Hackathons:** Smart India Hackathon, team leader in 2025 and team member in 2024
- **Certificates:** AWS Cloud Practitioner, Operating Systems (Google), Linux System Programming, Algorithmic Toolbox

<sub>The board in the banner contains changed parts from the <a href="https://github.com/KiCad/kicad-packages3D">KiCad libraries</a>. The picture is shared under <a href="https://creativecommons.org/licenses/by-sa/4.0/">CC BY-SA 4.0</a>.</sub>
