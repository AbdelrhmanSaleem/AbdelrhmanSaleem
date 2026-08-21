# Abdelrhman Saleem

**Data analyst and AI engineer.** I turn messy business data into dashboards and forecasts people
actually use, and build AI assistants that answer from that data instead of guessing.

Most of my work starts the same way. Someone has data they do not trust and questions they cannot
answer from it. I clean it, model it, and put it in front of them in something they can read. Where
it earns its place, I add an assistant on top that answers questions in plain language and shows
where each answer came from.

Available for freelance and contract work — **[hire me on Upwork](https://www.upwork.com/freelancers/~01521873628f053033)**.

---

## What I do

### Data analysis and business intelligence

Cleaning, modelling and visualising business data end to end.

- **Python** for the analysis itself: pandas, NumPy, scikit-learn, matplotlib, seaborn
- **Power BI** and **Tableau** dashboards, built for the person who has to read them
- **SQL Server**: T-SQL, stored procedures, query design and reporting
- Revenue forecasting, customer segmentation, RFM, cohort and product analysis

### AI engineering

Retrieval systems and assistants that hold up when real users ask real questions.

- **RAG**: chunking, embeddings, hybrid vector and keyword retrieval, source citation
- **Assistants and agents**: intent routing, tool calling, multi-intent handling, confidence gates
- pgvector, Google Gemini, schema-constrained calls, prompt and token-cost tuning
- Grounding rules, so a factual answer comes from your database and never from the model's guess

### Software engineering

Not the headline, but it is the reason the data and AI work actually ships.

- .NET and ASP.NET Core, C#, EF Core, PostgreSQL, REST APIs
- Angular, Docker, RabbitMQ, AWS (ECS, S3, CloudFront)

---

## Selected work

**[EduFlowAI](https://github.com/AbdelrhmanSaleem/eduflowai)** — the AI module of an admissions
platform for the Information Technology Institute, built by a team of eight.

I owned everything between an applicant sending a message and getting an answer they can rely on.
An intent router classifies each message before any model sees it, so a status question is answered
from the database rather than generated. Retrieval is hybrid, because pure vector search kept losing
exact terms to semantic drift and failing to list all six tracks for a city. Answers are bilingual
Arabic and English, including right-to-left. I measured the running cost at **$0.024 per applicant**
from the actual prompts rather than estimating it. **271 tests** in the module.

**[E-commerce analytics](https://github.com/AbdelrhmanSaleem/ecommerce-analytics)** —
four raw datasets to a dashboard and a forecast.

Cleaned customers, orders, sales and products in pandas: deduplication, fuzzy matching to repair
inconsistent product names, and recovering missing price, quantity or revenue values from whichever
two of the three survived. Then monthly revenue and customer-count forecasts with linear regression,
RFM segmentation, and the results published in Power BI and Tableau.

**[Exam Management API](https://github.com/AbdelrhmanSaleem/Exam-Management-System)** — ASP.NET Core
Web API that generates exams and grades them automatically, with the scoring logic pushed into SQL
Server stored procedures so correction stays fast as volume grows.

**[MVC Store](https://github.com/AbdelrhmanSaleem/MVC-Store)** — ASP.NET Core MVC storefront with
Identity authentication, a repository layer and EF Core code-first migrations.

---

## How I work

- I tell you what the data supports, including when that is not the answer you were hoping for.
- I cost things before building them. The EduFlowAI figure above came from measured token counts.
- I test what I ship, and I write down what it does and why. Every project here has a README.
- I explain the tradeoff rather than just the result, so you can make the call yourself.

---

## Contact

I take on freelance and contract work in data analysis, business intelligence and AI engineering.

- **Upwork** — [hire me for a project](https://www.upwork.com/freelancers/~01521873628f053033)
- **LinkedIn** — [abdelrahman-saleem](https://www.linkedin.com/in/abdelrahman-saleem)
