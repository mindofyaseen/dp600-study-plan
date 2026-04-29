# DP-600 Microsoft Fabric Analytics Engineer — 25-Day Study Plan

> **Exam:** Implementing Analytics Solutions Using Microsoft Fabric  
> **Passing Score:** 700 / 1000 (70%)  
> **Daily Time:** 3–5 hours recommended

---

## Exam Topic Weightings (2026 Updated)

| Topic | Weight |
|-------|--------|
| Maintain a data analytics solution | 25–30% |
| Prepare data | 45–50% |
| Implement and manage semantic models | 25–30% |

---

## Free Tools — Download on Day 1

| Tool | Link | Purpose |
|------|------|---------|
| Power BI Desktop | https://powerbi.microsoft.com/desktop | Build semantic models |
| DAX Studio | https://daxstudio.org | DAX performance analysis |
| Tabular Editor 2 (free) | https://tabulareditor.com | Calculation groups |
| Microsoft Fabric Trial (60-day free) | https://app.fabric.microsoft.com | Hands-on practice |

---

## Official Practice Assessment (FREE — Use Throughout)

👉 https://learn.microsoft.com/en-us/credentials/certifications/exams/dp-600/practice/assessment?assessment-type=practice&assessmentId=90

---

## Phase 1: Foundation (Days 1–5)

---

### Day 1 — Microsoft Fabric Overview + Setup Free Account
**Time:** 3–4 hours

**Resources:**
- YouTube — DP-600 Full Course (6+ hrs, start with first 1 hr): https://www.youtube.com/watch?v=Bjk93hi21QM
- Microsoft Learn — What is Microsoft Fabric?: https://learn.microsoft.com/en-us/fabric/get-started/microsoft-fabric-overview
- Sign up for Fabric Trial: https://app.fabric.microsoft.com

**Tasks:**
- [ ] Read official Fabric overview docs
- [ ] Sign up for free 60-day Fabric Trial
- [ ] Watch intro video section (first 1 hour)
- [ ] Note Fabric components: Lakehouse, Warehouse, Dataflows, Pipelines, Semantic Models

---

### Day 2 — Fabric Architecture: Lakehouses & OneLake
**Time:** 3–4 hours

**Resources:**
- YouTube — Learn Together: DP-600 Cram Session (Microsoft Official): https://www.youtube.com/watch?v=_R6XLa5pC8g
- Microsoft Learn — What is a Lakehouse?: https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-overview
- Microsoft Learn — OneLake overview: https://learn.microsoft.com/en-us/fabric/onelake/onelake-overview

**Tasks:**
- [ ] Understand Lakehouse vs Warehouse difference
- [ ] Hands-on: Create a Lakehouse in your Fabric trial
- [ ] Learn Delta format basics
- [ ] Understand OneLake catalog

---

### Day 3 — Data Warehousing in Fabric
**Time:** 3–4 hours

**Resources:**
- Microsoft Learn — Data warehousing in Fabric: https://learn.microsoft.com/en-us/fabric/data-warehouse/data-warehousing
- YouTube — DP-600 Playlist (dedicated series): https://www.youtube.com/playlist?list=PL-EF1-xTPq0Q-9HSr0yy1-JT7wtIrwpdX

**Tasks:**
- [ ] Lakehouse vs Warehouse: when to choose which
- [ ] Practice SQL queries in Fabric Warehouse
- [ ] Create tables, views, stored procedures
- [ ] Understand SQL Analytics Endpoint

---

### Day 4 — Data Ingestion: Dataflows Gen2 + Data Pipelines
**Time:** 4 hours

**Resources:**
- Microsoft Learn — Dataflows Gen2: https://learn.microsoft.com/en-us/fabric/data-factory/dataflows-gen2-overview
- Microsoft Learn — Data Pipelines in Fabric: https://learn.microsoft.com/en-us/fabric/data-factory/data-factory-overview
- YouTube — DP-600 Full Course (continue): https://www.youtube.com/watch?v=Bjk93hi21QM

**Tasks:**
- [ ] Build a Dataflow Gen2 in your Fabric trial
- [ ] Create a simple Data Pipeline
- [ ] Understand Copy activity vs Dataflow
- [ ] Practice connecting to a data source

---

### Day 5 — Star Schema + Data Modeling Fundamentals
**Time:** 4 hours

**Resources:**
- Microsoft Learn — Dimensional modeling in Fabric: https://learn.microsoft.com/en-us/fabric/data-warehouse/dimensional-modeling-overview
- YouTube — SQLBI Channel (best free DAX & modeling channel): https://www.youtube.com/c/SQLBI

**Tasks:**
- [ ] Design a star schema from scratch
- [ ] Fact vs Dimension tables — understand deeply
- [ ] Implement star schema in your Fabric Lakehouse
- [ ] Understand surrogate keys and slowly changing dimensions

---

## Phase 2: Core Exam Topics (Days 6–14)

---

### Day 6 — DAX Basics: Calculated Columns, Measures, Variables
**Time:** 4–5 hours

**Resources:**
- DAX Guide (best free DAX reference): https://dax.guide
- YouTube — SQLBI: Introduction to DAX: https://www.youtube.com/watch?v=klQAZLr5vxA
- Microsoft Learn — DAX overview: https://learn.microsoft.com/en-us/dax/dax-overview

**Tasks:**
- [ ] Write basic measures: SUM, COUNT, AVERAGE
- [ ] Understand CALCULATE function
- [ ] Use DAX variables (VAR...RETURN pattern)
- [ ] Practice in Power BI Desktop (free download)

---

### Day 7 — DAX Intermediate: Filter Context, Iterator Functions
**Time:** 4–5 hours

**Resources:**
- YouTube — SQLBI: Filter context vs Row context: https://www.youtube.com/watch?v=WuI4E8fKZug
- DAX Guide — CALCULATE reference: https://dax.guide/calculate
- DAX Guide — ALL function: https://dax.guide/all

**Tasks:**
- [ ] Master CALCULATE with filters
- [ ] Practice SUMX, AVERAGEX, COUNTX (iterators)
- [ ] Understand FILTER, ALL, ALLEXCEPT
- [ ] Write 10 DAX measures on a sample dataset

---

### Day 8 — DAX Advanced: Time Intelligence, Windowing, Info Functions
**Time:** 4–5 hours

**Resources:**
- Microsoft Learn — Time intelligence functions: https://learn.microsoft.com/en-us/dax/time-intelligence-functions-dax
- Microsoft Learn — WINDOW function: https://learn.microsoft.com/en-us/dax/window-function-dax
- SQLBI — Time intelligence patterns article: https://www.sqlbi.com/articles/time-intelligence-in-power-bi-desktop

**Tasks:**
- [ ] Write YTD, QTD, MTD measures
- [ ] Practice DATEADD, PREVIOUSMONTH
- [ ] Learn OFFSET and WINDOW DAX functions (exam favorite!)
- [ ] Understand USERELATIONSHIP

---

### Day 9 — Semantic Models: Storage Modes (Import, DirectQuery, Direct Lake)
**Time:** 4 hours

**Resources:**
- Microsoft Learn — Direct Lake mode (CRITICAL topic): https://learn.microsoft.com/en-us/fabric/get-started/direct-lake-overview
- Microsoft Learn — Storage modes in Power BI: https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-storage-mode
- YouTube — Guy in a Cube channel (search "Direct Lake"): https://www.youtube.com/guyinacube

**Tasks:**
- [ ] Understand Import vs DirectQuery vs Direct Lake
- [ ] Configure Direct Lake on a Lakehouse
- [ ] Understand fallback behavior
- [ ] Difference: Direct Lake on SQL Endpoint vs OneLake

---

### Day 10 — Semantic Models: Relationships, Calculation Groups, Field Parameters
**Time:** 4–5 hours

**Resources:**
- SQLBI — Calculation groups guide: https://www.sqlbi.com/articles/introducing-calculation-groups
- Microsoft Learn — Manage relationships: https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-create-and-manage-relationships
- YouTube — SQLBI: Calculation groups video: https://www.youtube.com/watch?v=UWTbxMJlBTs

**Tasks:**
- [ ] Create many-to-many relationship with bridge table
- [ ] Build calculation groups in Tabular Editor (free)
- [ ] Implement field parameters
- [ ] Use dynamic format strings

---

### Day 11 — SQL for Fabric: Views, Functions, Stored Procedures
**Time:** 4 hours

**Resources:**
- Microsoft Learn — T-SQL in Fabric Warehouse: https://learn.microsoft.com/en-us/fabric/data-warehouse/tsql-surface-area
- YouTube — DP-600 Playlist: https://www.youtube.com/playlist?list=PL-EF1-xTPq0Q-9HSr0yy1-JT7wtIrwpdX

**Tasks:**
- [ ] Write complex SQL: JOINs, CTEs, Window functions
- [ ] Create views and stored procedures in Fabric
- [ ] Use Visual Query Editor in Fabric
- [ ] Practice aggregate queries and data filtering

---

### Day 12 — KQL (Kusto Query Language) Basics
**Time:** 3–4 hours

**Resources:**
- Microsoft Learn — KQL quick reference: https://learn.microsoft.com/en-us/azure/data-explorer/kql-quick-reference
- Microsoft Learn — KQL tutorial (interactive): https://learn.microsoft.com/en-us/azure/data-explorer/kusto/query/tutorial
- Microsoft Learn — Eventhouse in Fabric: https://learn.microsoft.com/en-us/fabric/real-time-intelligence/eventhouse
- Free KQL Playground: https://dataexplorer.azure.com/clusters/help

**Tasks:**
- [ ] Learn basic KQL: where, project, summarize, extend
- [ ] Practice KQL in Real-Time Intelligence
- [ ] join, parse, bin functions
- [ ] Run queries in the free KQL playground online

---

### Day 13 — Data Transformation: Power Query, Denormalization, Schema Design
**Time:** 4 hours

**Resources:**
- Microsoft Learn — Transform data in Dataflow Gen2: https://learn.microsoft.com/en-us/fabric/data-factory/transform-data
- YouTube — DP-600 Full Course (transformation chapters): https://www.youtube.com/watch?v=Bjk93hi21QM

**Tasks:**
- [ ] Handle null values, duplicates, data type conversion
- [ ] Add computed columns and tables
- [ ] Merge/join data across sources
- [ ] Understand denormalization techniques

---

### Day 14 — MIDPOINT REVIEW + Practice Test Day
**Time:** 4–5 hours

**Resources:**
- Microsoft Learn — Official Free Practice Assessment: https://learn.microsoft.com/en-us/credentials/certifications/exams/dp-600/practice/assessment?assessment-type=practice&assessmentId=90
- ExamTopics — Free DP-600 Questions: https://www.examtopics.com/exams/microsoft/dp-600
- ITExams — Free DP-600 Questions: https://www.itexams.com/info/DP-600

**Tasks:**
- [ ] Take the official Microsoft practice assessment
- [ ] Review every wrong answer carefully with docs
- [ ] Note weak areas to revisit in Phase 3
- [ ] Review your Fabric trial hands-on work from Days 1–13

---

## Phase 3: Advanced Topics (Days 15–20)

---

### Day 15 — Security & Governance: Workspace, Item, RLS, OLS, CLS
**Time:** 4–5 hours

**Resources:**
- Microsoft Learn — Security in Microsoft Fabric: https://learn.microsoft.com/en-us/fabric/security/security-overview
- Microsoft Learn — Row-level security (RLS): https://learn.microsoft.com/en-us/fabric/security/service-admin-row-level-security
- Microsoft Learn — Object-level security (OLS): https://learn.microsoft.com/en-us/analysis-services/tabular-models/object-level-security

**Tasks:**
- [ ] Configure workspace-level permissions
- [ ] Set up RLS in a semantic model
- [ ] Apply column-level security (CLS)
- [ ] Apply sensitivity labels to items
- [ ] Set up file-level access in OneLake

---

### Day 16 — Deployment Pipelines, Version Control & XMLA Endpoint
**Time:** 4 hours

**Resources:**
- Microsoft Learn — Deployment pipelines: https://learn.microsoft.com/en-us/fabric/cicd/deployment-pipelines/intro-to-deployment-pipelines
- Microsoft Learn — Git integration in Fabric: https://learn.microsoft.com/en-us/fabric/cicd/git-integration/intro-to-git-integration
- Microsoft Learn — XMLA endpoint: https://learn.microsoft.com/en-us/power-bi/enterprise/service-premium-connect-tools

**Tasks:**
- [ ] Set up a 3-stage deployment pipeline (Dev → Test → Prod)
- [ ] Connect workspace to Git repository
- [ ] Use XMLA endpoint for semantic model deployment
- [ ] Understand impact analysis of downstream dependencies

---

### Day 17 — Incremental Refresh + Large Semantic Model Optimization
**Time:** 4 hours

**Resources:**
- Microsoft Learn — Incremental refresh: https://learn.microsoft.com/en-us/power-bi/connect-data/incremental-refresh-overview
- Microsoft Learn — Large dataset storage format: https://learn.microsoft.com/en-us/power-bi/enterprise/service-premium-large-models
- YouTube — Guy in a Cube (search "incremental refresh"): https://www.youtube.com/guyinacube

**Tasks:**
- [ ] Configure incremental refresh with RangeStart/RangeEnd
- [ ] Set up a large semantic model
- [ ] Understand refresh windows and policies
- [ ] Practice composite model design

---

### Day 18 — Performance Optimization: DAX, Queries, Direct Lake
**Time:** 4–5 hours

**Resources:**
- SQLBI — DAX performance optimization (free article): https://www.sqlbi.com/articles/optimizing-dax
- YouTube — SQLBI channel (search "DAX performance"): https://www.youtube.com/sqlbi
- DAX Studio (free tool): https://daxstudio.org

**Tasks:**
- [ ] Use Performance Analyzer in Power BI Desktop
- [ ] Use DAX Studio for query analysis
- [ ] Optimize slow measures
- [ ] Understand VertiPaq storage engine basics

---

### Day 19 — OneLake Integration, Real-Time Hub & Eventhouse
**Time:** 3–4 hours

**Resources:**
- Microsoft Learn — Real-Time Intelligence overview: https://learn.microsoft.com/en-us/fabric/real-time-intelligence/overview
- Microsoft Learn — OneLake integration for Eventhouse: https://learn.microsoft.com/en-us/fabric/real-time-intelligence/one-logical-copy

**Tasks:**
- [ ] Understand Eventstream vs Eventhouse
- [ ] Configure OneLake integration for KQL data
- [ ] Understand Real-Time Hub
- [ ] Practice a basic real-time analytics scenario

---

### Day 20 — Reusable Assets: .pbit, .pbids, Shared Semantic Models
**Time:** 3 hours

**Resources:**
- Microsoft Learn — Power BI template files (.pbit): https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-templates
- Microsoft Learn — Shared semantic models: https://learn.microsoft.com/en-us/power-bi/connect-data/service-datasets-share
- Microsoft Learn — Power BI Desktop project (.pbip): https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-overview

**Tasks:**
- [ ] Create a .pbit template file
- [ ] Build a .pbids data source file
- [ ] Publish and connect to a shared semantic model
- [ ] Understand endorsement (Certified vs Promoted)

---

## Phase 4: Revision & Practice (Days 21–25)

---

### Day 21 — Practice Test Day 1: Full Exam Simulation
**Time:** 4–5 hours

**Resources:**
- Microsoft Learn — Official Practice Assessment: https://learn.microsoft.com/en-us/credentials/certifications/exams/dp-600/practice/assessment?assessment-type=practice&assessmentId=90
- ExamTopics — All free DP-600 questions: https://www.examtopics.com/exams/microsoft/dp-600
- ITExams — Free questions: https://www.itexams.com/info/DP-600

**Tasks:**
- [ ] Do a full timed session (120 minutes, no breaks)
- [ ] Do NOT check answers mid-exam
- [ ] Review all wrong answers with official docs
- [ ] Note weak topics for Days 22–23

---

### Day 22 — Weak Areas Deep Dive
**Time:** 4–5 hours

**Resources:**
- DP-600 Study Guide with all objective links: https://weslbo.github.io/dp-600
- Microsoft Learn — Official Study Guide: https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/dp-600

**Tasks:**
- [ ] Revisit every topic you got wrong in practice tests
- [ ] Re-read official docs for weak areas
- [ ] Practice hands-on in Fabric trial
- [ ] Create flashcard notes for tricky concepts

---

### Day 23 — Case Studies + Scenario-Based Question Practice
**Time:** 4 hours

**Resources:**
- ExamTopics — Case study questions with community discussion: https://www.examtopics.com/exams/microsoft/dp-600/view
- YouTube — DP-600 Exam Prep 12-part series: https://www.youtube.com/watch?v=yfeu9GJ_p6s

**Tasks:**
- [ ] Practice case study reading strategy
- [ ] Read ALL tabs before answering (Existing Env, Requirements, Problems)
- [ ] Practice eliminating clearly wrong answers
- [ ] Review security and governance scenarios specifically

---

### Day 24 — Final Practice Test + Quick Reference Review
**Time:** 4–5 hours

**Resources:**
- Microsoft Learn — Official Practice Assessment (final run): https://learn.microsoft.com/en-us/credentials/certifications/exams/dp-600/practice/assessment?assessment-type=practice&assessmentId=90
- Exam Sandbox (familiarize with exam UI): https://aka.ms/examdemo

**Tasks:**
- [ ] Complete full practice test — aim for 80%+ before the real exam
- [ ] Explore the exam sandbox UI so nothing surprises you
- [ ] Write a one-page cheat sheet of key concepts
- [ ] Get 8 hours of sleep tonight!

---

### Day 25 — EXAM DAY
**Time:** 1 hour light review only

**Resources:**
- Microsoft Learn — Skills measured list (quick scan only): https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/dp-600

**Tips for exam day:**
- [ ] Only light review — NO new topics today
- [ ] Passing score: 700 / 1000
- [ ] Exam duration: ~120 minutes, ~40–60 questions
- [ ] Question types: MCQ, drag-and-drop, case studies, hot-spots
- [ ] For case studies: read ALL scenario tabs before answering
- [ ] Flag uncertain questions and come back at the end
- [ ] **GOOD LUCK — you've got this!**

---

## Key Links Summary

| Resource | URL |
|----------|-----|
| Official Study Guide | https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/dp-600 |
| Free Practice Assessment | https://learn.microsoft.com/en-us/credentials/certifications/exams/dp-600/practice/assessment?assessment-type=practice&assessmentId=90 |
| Microsoft Learn — Fabric docs | https://learn.microsoft.com/en-us/fabric |
| DP-600 Full YouTube Course | https://www.youtube.com/watch?v=Bjk93hi21QM |
| Microsoft Official Cram Series | https://www.youtube.com/watch?v=_R6XLa5pC8g |
| DP-600 YouTube Playlist | https://www.youtube.com/playlist?list=PL-EF1-xTPq0Q-9HSr0yy1-JT7wtIrwpdX |
| SQLBI YouTube (DAX) | https://www.youtube.com/c/SQLBI |
| Guy in a Cube YouTube | https://www.youtube.com/guyinacube |
| DAX Guide (free reference) | https://dax.guide |
| ExamTopics — Free Questions | https://www.examtopics.com/exams/microsoft/dp-600 |
| ITExams — Free Questions | https://www.itexams.com/info/DP-600 |
| DP-600 Objective Links (GitHub) | https://weslbo.github.io/dp-600 |
| Exam Sandbox | https://aka.ms/examdemo |
