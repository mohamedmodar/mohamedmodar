<a href="https://mohamed-ibrahem.vercel.app"><img src="assets/header.svg" width="100%" alt="Mohamed Ibrahem, software engineer. Backend, AI and data."></a>

I work across **backend, AI and data**: I collect and model the data, train the models that learn from it, and build the APIs that turn them into working products. Based in Alexandria, Egypt, with a B.Sc. in Computer Science from Alexandria University (2025). Open to full-time and remote roles.

[![Portfolio](https://img.shields.io/badge/Portfolio-0b1730?style=for-the-badge&logo=vercel&logoColor=e9c46a)](https://mohamed-ibrahem.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0b1730?style=for-the-badge)](https://www.linkedin.com/in/mohamed-ibrahem-8598b2234/)
[![Email](https://img.shields.io/badge/Email-0b1730?style=for-the-badge&logo=gmail&logoColor=e9c46a)](mailto:mohameddowidar555@gmail.com)

## Projects

Open a project to see how it is built.

<details open>
<summary><b>TuneTag</b>: tags music by genre and sorts songs into playlists</summary>
<br>

It began as a notebook whose accuracy was inflated by data leakage. I fixed the evaluation, retrained the model, which now tags **84% of songs it has never heard** correctly, and rebuilt it as a full-stack app.

```mermaid
flowchart LR
  A[React] --> B[NestJS API]
  B --> C[(PostgreSQL)]
  B --> D[FastAPI]
  D --> E[librosa features + SVM]
```

**[Code](https://github.com/mohamedmodar/music-genre-classification)** · NestJS, TypeScript, PostgreSQL, Prisma, FastAPI, scikit-learn, Docker

</details>

<details>
<summary><b>NovaLearn</b>: recommends courses and builds learning paths</summary>
<br>

A freelance project for a client team. A hybrid recommender works from each learner's goals, skills and activity.

```mermaid
flowchart LR
  A[React] --> B[FastAPI]
  B --> C[(PostgreSQL)]
  B --> D[Hybrid recommender]
  D --> E[TF-IDF]
  D --> F[SBERT]
  D --> G[Two-Tower]
```

**[Code](https://github.com/mohamedmodar/nova-learn)** · **[Front-end demo](https://mohamedmodar.github.io/nova-learn/)** · FastAPI, SQLAlchemy, TensorFlow, SBERT, Docker

</details>

<details>
<summary><b>Inveslty</b>: apartment prices and investment guidance for Alexandria</summary>
<br>

The graduation project I led. It estimates prices from scraped local listings and compares property, gold and US dollars against your goals.

```mermaid
flowchart LR
  A[React] --> B[Express API]
  B --> C[(MongoDB)]
  B --> D[FastAPI + XGBoost]
  B --> E[Gemini]
```

**[Code](https://github.com/mohamedmodar/Inveslty)** · **[Front-end demo](https://mohamedmodar.github.io/Inveslty/)** · TypeScript, Express, MongoDB, FastAPI, XGBoost

</details>

<details>
<summary><b>More projects</b>: LMS, blog API, hospital app, data analysis in R</summary>
<br>

| Project | What it is |
|---|---|
| [EduLearn LMS](https://github.com/mohamedmodar/LMS) | Courses, enrolment and progress. React, Express, TypeScript, MongoDB |
| [Blog API](https://github.com/mohamedmodar/blog-post) | Posts, comments, likes and roles. Express, MongoDB, JWT |
| [Hospital management](https://github.com/mohamedmodar/hospital_mangmnet) | Patients, staff and beds. Express, PostgreSQL, EJS |
| [Grocery data analysis](https://github.com/mohamedmodar/data-analysis-by-R) | K-means and Apriori in R |

</details>

## Tools

![Python, TypeScript, Node.js, NestJS, Express, FastAPI, PostgreSQL, MongoDB, Prisma, scikit-learn, TensorFlow, React, Docker, GitHub Actions, Nginx and Linux](https://skillicons.dev/icons?i=py,ts,nodejs,nestjs,express,fastapi,postgres,mongodb,prisma,sklearn,tensorflow,react,docker,githubactions,nginx,linux&perline=8)

**Learning now:** Apache Airflow, Apache Spark, AWS (S3, Glue) and data warehousing.
