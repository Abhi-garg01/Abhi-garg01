<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:161b22,100:21262d&height=110&section=header" width="100%"/>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=26&pause=1000&color=58A6FF&center=true&vCenter=true&width=750&lines=Hey+%F0%9F%91%8B+I'm+Abhi+Garg;Java+%7C+Spring+Boot+Developer;Microservices+%7C+Kafka+%7C+Docker+%7C+K8s;Building+Scalable+Backend+Systems)](https://git.io/typing-svg)

<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-thriving--dusk--97bed9.netlify.app-58A6FF?style=for-the-badge&logo=netlify&logoColor=white)](https://thriving-dusk-97bed9.netlify.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Abhi%20Garg-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/abhi-garg-4aa888272)
[![Gmail](https://img.shields.io/badge/Gmail-abhigarg5969@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:abhigarg5969@gmail.com)
[![Profile Views](https://komarev.com/ghpvc/?username=Abhi-garg01&style=for-the-badge&color=58A6FF&label=PROFILE+VIEWS)](https://github.com/Abhi-garg01)

</div>

---

## 👨‍💻 About Me

```java
@RestController
@RequestMapping("/api/abhi")
public class AbhiGarg {

    @Value("name")         String name     = "Abhi Garg";
    @Value("role")         String role     = "Java Backend Developer";
    @Value("location")     String location = "Punjab, India 🇮🇳";
    @Value("experience")   String exp      = "1-2 Years";
    @Value("education")    String edu      = "B.Tech CSE | Punjabi University | CGPA: 8.5";

    @GetMapping("/focus")
    public String[] getFocus() {
        return new String[]{
            "Backend APIs & REST Services",
            "Microservices Architecture",
            "System Design & Scalability"
        };
    }

    @GetMapping("/currently-learning")
    public String learning() {
        return "Cloud-Native Architecture & Advanced System Design";
    }
}
```

---

## 🛠️ Tech Stack

**Backend**

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![Hibernate](https://img.shields.io/badge/Hibernate-59666C?style=for-the-badge&logo=hibernate&logoColor=white)
![REST API](https://img.shields.io/badge/REST%20API-009688?style=for-the-badge&logo=fastapi&logoColor=white)

**Microservices & Messaging**

![Microservices](https://img.shields.io/badge/Microservices-FF6F00?style=for-the-badge&logo=azurefunctions&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![API Gateway](https://img.shields.io/badge/API%20Gateway-FF4F00?style=for-the-badge&logo=amazonapigateway&logoColor=white)

**Frontend**

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

**Database**

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)

**DevOps & Tools**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![IntelliJ IDEA](https://img.shields.io/badge/IntelliJ%20IDEA-000000?style=for-the-badge&logo=intellijidea&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)

---

## 🚀 Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🏘️ Society Management System</h3>
      <p>A full-stack platform to manage residential societies — member records, maintenance billing, complaint tracking, and announcements.</p>
      <img src="https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white"/>
      <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat&logo=springboot&logoColor=white"/>
      <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white"/>
    </td>
    <td width="50%" valign="top">
      <h3>🧾 Bill Management System</h3>
      <p>End-to-end billing application with invoice generation, payment tracking, GST calculations, and automated reminders via email.</p>
      <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat&logo=springboot&logoColor=white"/>
      <img src="https://img.shields.io/badge/REST%20API-009688?style=flat&logo=fastapi&logoColor=white"/>
      <img src="https://img.shields.io/badge/PostgreSQL-316192?style=flat&logo=postgresql&logoColor=white"/>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📦 Stock Management System</h3>
      <p>Inventory tracking system with real-time stock updates, low-stock alerts, purchase order management, and reporting dashboard.</p>
      <img src="https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white"/>
      <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat&logo=springboot&logoColor=white"/>
      <img src="https://img.shields.io/badge/PostgreSQL-316192?style=flat&logo=postgresql&logoColor=white"/>
    </td>
    <td width="50%" valign="top">
      <h3>🎓 Uganda Vocational & Training Board</h3>
      <p>Enterprise-level platform for managing vocational training programs, student enrollments, certifications, and institutional data.</p>
      <img src="https://img.shields.io/badge/Microservices-FF6F00?style=flat&logo=azurefunctions&logoColor=white"/>
      <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat&logo=springboot&logoColor=white"/>
      <img src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white"/>
    </td>
  </tr>
</table>

---

## 🏗️ How I Design Systems

```
  ┌──────────────────────────────────────────────────────────────┐
  │                                                              │
  │   Client App  ──▶  API Gateway  ──▶  Load Balancer          │
  │                          │                                   │
  │           ┌──────────────┼──────────────┐                   │
  │           ▼              ▼              ▼                   │
  │     User Service   Order Service   Payment Service          │
  │           │              │              │                   │
  │           └──────── Apache Kafka ───────┘                   │
  │                          │                                   │
  │              MySQL  ◀────┤────▶  PostgreSQL                 │
  │                          │                                   │
  │              Docker + Kubernetes Orchestration               │
  │                                                              │
  └──────────────────────────────────────────────────────────────┘
```

---

## 🏆 Certifications

| Certification | Issuer | Status |
|---|---|---|
| ☕ Java Full Stack Developer | Certified | ✅ Completed |

---

## 📊 GitHub Stats

<div align="center">

<img height="175em" src="https://github-readme-stats.vercel.app/api?username=Abhi-garg01&show_icons=true&theme=github_dark&include_all_commits=true&count_private=true&hide_border=true&bg_color=0d1117&title_color=58A6FF&icon_color=58A6FF&text_color=c9d1d9"/>
<img height="175em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Abhi-garg01&layout=compact&theme=github_dark&hide_border=true&bg_color=0d1117&title_color=58A6FF&text_color=c9d1d9"/>

</div>

<div align="center">

[![GitHub Streak](https://streak-stats.demolab.com?user=Abhi-garg01&theme=github-dark-blue&hide_border=true&background=0d1117&ring=58A6FF&fire=FF6B6B&currStreakLabel=58A6FF&sideLabels=58A6FF)](https://git.io/streak-stats)

</div>

---

## 📈 Contribution Activity

[![Abhi's github activity graph](https://github-readme-activity-graph.vercel.app/graph?username=Abhi-garg01&theme=github-compact&hide_border=true&bg_color=0d1117&color=58A6FF&line=58A6FF&point=FFFFFF&area=true)](https://github.com/ashutosh00710/github-readme-activity-graph)

---

## 🤝 Let's Connect

<div align="center">

I'm open to collaborating on **backend systems**, **microservices**, and **Java/Spring Boot** projects.
Feel free to reach out — I'm always happy to connect with fellow developers!

<br/>

[![Portfolio](https://img.shields.io/badge/🌐%20Portfolio-Visit%20Now-58A6FF?style=for-the-badge)](https://thriving-dusk-97bed9.netlify.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/abhi-garg-4aa888272)
[![Gmail](https://img.shields.io/badge/Gmail-Mail%20Me-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:abhigarg5969@gmail.com)

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:21262d,50:161b22,100:0d1117&height=80&section=footer" width="100%"/>
