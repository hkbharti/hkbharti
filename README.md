<div align="center">

<img width="100%" alt="Hrishikesh Bharti — Java backend development, REST APIs, and CI/CD" src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:0d1117,50:0e3a2f,100:0d1117&amp;height=195&amp;section=header&amp;text=Hrishikesh%20Bharti&amp;fontSize=49&amp;fontColor=00ff88&amp;fontAlignY=38&amp;desc=Java%20Backend%20Development%20%C2%B7%20REST%20APIs%20%C2%B7%20CI%2FCD&amp;descAlignY=63&amp;descSize=15" />

<a href="https://github.com/hkbharti"><img alt="Java backend development, Spring Boot REST APIs, and CI/CD automation" src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&amp;weight=700&amp;size=20&amp;color=00B878&amp;center=true&amp;vCenter=true&amp;width=570&amp;lines=Java+Backend+Development;Spring+Boot+REST+APIs;CI%2FCD+Automation" /></a>

[![Profile views](https://komarev.com/ghpvc/?username=hkbharti&style=for-the-badge&color=059669&label=PROFILE+VIEWS)](https://github.com/hkbharti)
[![Featured project: The Life Library](https://img.shields.io/badge/Featured%20project-The%20Life%20Library-059669?style=for-the-badge&labelColor=0d1117&logo=github&logoColor=white)](https://github.com/hkbharti/TheLifeLibrary)

</div>

---

## `$ cat about.txt`

```yaml
name: Hrishikesh Bharti
handle: hkbharti
role: Associate Software Engineer
company: Tata Consultancy Services
focus: Java backend services, REST APIs, and CI/CD
education: B.Tech in Computer Science, Lovely Professional University (2024)
featured_projects: [The Life Library, CPU Scheduling Visualizer v2]
```

---

## `$ cat experience.log`

**Associate Software Engineer · Tata Consultancy Services**  
*Aug 2024 – Present*

- Optimized production Java services for a banking application and developed archival features for long-term retention of bank records.
- Automated deployment tasks with Bash, reducing manual deployment effort by 40%.
- Streamlined Jenkins CI/CD workflows, accelerating release cycles by 30%.

**Software Development Intern · MetaBrix Labs**  
*Nov 2023 – Mar 2024*

- Built full-stack web testing tools that reduced environment setup time by 40% and expanded automated test coverage.

---

## `$ ls ./tech-stack/`

<div align="center">

<img alt="Java, Spring, Python, TypeScript, React, Next.js, Node.js, PostgreSQL, Docker, Jenkins, and Git" src="https://skillicons.dev/icons?i=java,spring,py,ts,react,nextjs,nodejs,postgres,docker,jenkins,git&amp;theme=dark&amp;perline=6" />

</div>

| Area | Tools |
| --- | --- |
| Backend and testing | Java 21, Spring Boot, REST APIs, JDBC, Maven, JUnit |
| Data | SQL, PostgreSQL, MySQL, Oracle Database, Flyway |
| Delivery | Bash, Git, Jenkins, Docker, Linux |
| Web and scripting | Next.js, React, TypeScript, JavaScript, HTML, CSS, Python |

---

## `$ cat projects/README.md`

<table>
<tr>
<td width="50%" valign="top">

### 📚 [The Life Library](https://github.com/hkbharti/TheLifeLibrary)

> Full-stack developer knowledge workspace

A personal workspace for showcasing projects, publishing technical notes and code examples, and tracking reading and coding practice.

[Live demo](https://thelifelibrary-web.onrender.com/)

**Architecture highlights**

- Next.js App Router serves the overview, searchable vault, individual note pages, bookshelf, and practice chart.
- Spring Boot REST endpoints use JDBC to list and retrieve published notes from PostgreSQL. Drafts and scheduled notes stay out of public responses.
- Flyway manages PostgreSQL schema migrations.
- The frontend uses local examples when the API URL is unset, so it can run on its own.

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-568828?style=flat-square&logo=springboot&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

</td>
<td width="50%" valign="top">

### ⏱️ CPU Scheduling Visualizer

> Interactive comparison of CPU scheduling policies

**[Version 2 · Java 21 and Spring Boot](https://github.com/hkbharti/cpu_scheduling_algo_visualizer/tree/v2)** · [Live demo](https://cpu-scheduling-visualizer-v2.onrender.com/)

Compare six scheduling policies on the same workload, then step through the decisions behind each result.

**Architecture highlights**

- A Java 21 simulation engine models FCFS, SJF, SRTF, Round Robin, Priority, and Multilevel Queue scheduling, including preemption and context-switch overhead.
- The Spring Boot REST API returns timeline intervals, waiting, response, and turnaround metrics, plus an ordered event trace for replay.
- The browser UI aligns Gantt charts on a shared time scale and supports guided experiments, quantum comparisons, and JSON workload import and export.
- Maven and JUnit cover engine and API behavior. Jenkins builds and smoke-tests the Docker image, and Spring Boot Actuator provides a health endpoint.

**[Original version · Browser-based JavaScript](https://github.com/hkbharti/cpu_scheduling_algo_visualizer/tree/main)**

**Architecture highlights**

- Runs the simulator directly in the browser. An editable process table supplies arrival times, burst times, and the Round Robin quantum.
- A JavaScript scheduler records ready-queue changes. Google Charts renders Gantt and timeline views alongside per-process metrics.

![Java 21](https://img.shields.io/badge/Java%2021-B07219?style=flat-square) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-568828?style=flat-square&logo=springboot&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-8A6500?style=flat-square&logo=javascript&logoColor=white)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧰 [ML Preprocessing CLI](https://github.com/hkbharti/ml_preprocessing_cli)

> Interactive command-line tool for tabular data

A Python CLI for inspecting and transforming CSV datasets before using them in machine learning experiments.

**Architecture highlights**

- The input module loads CSV data into a pandas DataFrame and normalizes column names.
- A menu lets users select and exclude the target column before applying transformations to the feature data.
- Separate modules handle dataset summaries, missing values, categorical encoding, feature scaling, and outlier removal.
- The working dataset can be exported to CSV, and the CLI includes a preprocessing log and report view.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit-learn-A34B13?style=flat-square&logo=scikitlearn&logoColor=white)

</td>
<td width="50%" valign="top">

### 🚗 [Vehicle Tracking Model](https://github.com/hkbharti/vehicle_tracking_model)

> Notebook experiments for vehicle detection and counting

A collection of computer vision notebooks that explore how to detect vehicles in footage, track them across frames, and count them.

**Architecture highlights**

- A YOLOv5 notebook explores vehicle detection and counting on video.
- A separate YOLOv8 experiment pairs detections with DeepSORT to maintain object identities across frames.
- The Colab tracking notebook uses OpenCV as part of its video-processing stack and runs against an upstream YOLOv8–DeepSORT implementation.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-AD4300?style=flat-square&logo=jupyter&logoColor=white) ![YOLO](https://img.shields.io/badge/YOLO-5233DD?style=flat-square) ![OpenCV](https://img.shields.io/badge/OpenCV-3B54CB?style=flat-square&logo=opencv&logoColor=white)

</td>
</tr>
</table>

---

## `$ ./stats/github.sh`

<div align="center">

<a href="https://github.com/hkbharti#contribution-activity"><img width="100%" alt="hkbharti’s GitHub contribution activity graph" src="https://github-readme-activity-graph.vercel.app/graph?username=hkbharti&amp;bg_color=0d1117&amp;color=00ff88&amp;line=00c782&amp;point=00e5ff&amp;hide_border=true" /></a>

<a href="https://github.com/hkbharti"><img width="440" alt="hkbharti’s GitHub stats" src="https://github-readme-stats.vercel.app/api?username=hkbharti&amp;show_icons=true&amp;theme=github_dark&amp;title_color=00ff88&amp;icon_color=00e5ff&amp;hide_rank=true" /></a>

<a href="https://github.com/hkbharti?tab=repositories"><img width="360" alt="Most used languages in hkbharti’s public repositories" src="https://github-readme-stats.vercel.app/api/top-langs/?username=hkbharti&amp;layout=compact&amp;theme=github_dark&amp;title_color=00ff88" /></a>

<a href="https://github.com/hkbharti#contribution-activity"><img width="500" alt="hkbharti’s GitHub contribution streak" src="https://streak-stats.demolab.com?user=hkbharti&amp;theme=dark&amp;background=0d1117&amp;ring=00ff88&amp;fire=00e5ff&amp;currStreakLabel=00ff88" /></a>

</div>

---

## `$ cat contact.json`

```json
{
  "github": "https://github.com/hkbharti",
  "linkedin": "https://linkedin.com/in/rishikesh-bharti"
}
```

<div align="center">

[![GitHub: hkbharti](https://img.shields.io/badge/GitHub-hkbharti-059669?style=for-the-badge&labelColor=0d1117&logo=github&logoColor=white)](https://github.com/hkbharti)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://linkedin.com/in/rishikesh-bharti)
[![Public repositories](https://img.shields.io/badge/Browse-Public%20repositories-0e7490?style=for-the-badge&labelColor=0d1117)](https://github.com/hkbharti?tab=repositories)

<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:0d1117,50:0e3a2f,100:0d1117&amp;height=100&amp;section=footer" />

</div>
