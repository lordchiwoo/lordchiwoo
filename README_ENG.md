# Leone Kim (Guoyong Kim)

Email: [lordchiwoo@gmail.com](mailto:lordchiwoo@gmail.com)
Phone: +82 10 2859 2148

---

## 👋 About Me

Over the past 13 years, I have built software across travel booking, logistics, accounting, and automotive sales. Throughout my career, I have prioritized **identifying the root cause of a problem and designing structures that can be continuously improved.** Except for the recent automotive projects, I have mostly worked as the lead full-stack developer and planner in teams of five or fewer, owning everything from requirements analysis through design, implementation, and operations.

Rather than simply translating requirements into code, I focus on understanding actual user workflows and business goals first. I work directly with business stakeholders to analyze operational processes, automate repetitive manual tasks, and resolve structural issues in legacy systems.

Since 2024, I have adopted AI-assisted development tools starting with Cursor and Antigravity, and I currently integrate AI agent tools such as Claude Code, Codex, and OpenCode across my daily workflow. In an environment where AI adoption is becoming standard, **I believe the real bottleneck is no longer generation speed, but review and judgment speed.** My strength lies in quickly skimming and grasping the core of AI-generated documentation and code, running iterative improvement loops, and ensuring the final output aligns with both the existing system architecture and business intent. Grounded in CS knowledge and development experience, I approach new technologies top-down through AI, judging adoption necessity from an architecture perspective and picking up usage quickly.

---

## 🚀 Core Competencies

Concrete examples and outcomes for each competency can be found in the `💼 Work Experience` section below.

- **AI Agent-Driven Development & Recursive Workflow Improvement**
  - Use AI not just as a code generator, but as a collaborative partner across requirement analysis, design, implementation, and verification. I quickly skim through large AI-generated specs, plans, and codebases to catch gaps or structural mismatches, iterating until the output fits the system architecture and business goals.
  - **AI Governance & Setup Design:** Codified operational rules into `CLAUDE.md`, memory, and skills—covering approval boundaries (e.g., Git/external writes, read-only DB access), root-cause analysis order (source → call → log → DB), documentation/review standards, and handoff docs before context compaction. *(Reference: [One-Page Summary of My Claude Setup](./클로드세팅이식_한장요약.md))*
  - **Recursive Workflow Improvement:** Built scripts to compress and summarize monthly AI conversation logs, extracting recurring failures (2+ occurrences) and effective patterns to continuously update `CLAUDE.md`, memory, and tooling.
  - **Context-Aware AI Adoption:** Adjust my intervention level and workflow based on project characteristics—distinguishing between tech-driven builds and change-heavy SI projects where evolving specs can degrade AI-generated code quality.
  - Actively follow IT newsfeeds and the AI agent ecosystem, experimenting with new plugins and harnesses to selectively adopt what genuinely improves real-world development workflows.
  - *(See `BNS Soft` and `Namerica Accountancy LLP` below for details.)*

- **Stakeholder Collaboration & Shared Architecture Alignment**
  - Communicate directly with business users and cross-functional teams to find practical solutions when requirements are ambiguous or technically constrained.
  - Share planning documents with partner organizations (e.g., affiliated companies) with differing policies to align on shared architectures and standard structures for better operational efficiency.
  - Keep code reviews and technical discussions focused by quickly surfacing core trade-offs, reducing unnecessary communication overhead, and sharing tested AI workflows with teammates.
  - *(See `BNS Soft`, `Tour Marketing Korea`, and `Namerica Accountancy LLP` below for details.)*

- **As-Is Legacy Analysis & To-Be Migration Design**
  - Rapidly analyze legacy codebases and database structures to diagnose bottlenecks, then design maintainable, extensible To-Be architectures and data model mappings.
  - *(See `Conseeplay` and `Tour Marketing Korea` below for details.)*

- **Business Requirement Analysis & Data-Centric Design**
  - Understand real-world operational flows before implementation and translate them into domain models (DDD), database schemas, and REST APIs.
  - *(See `Namerica Accountancy LLP`, `Tour Marketing Korea`, and `Pongdang.com` below for details.)*

- **Database & Infrastructure Operations**
  - Experienced in slow query analysis, SQL tuning, DB schema refactoring, AWS infrastructure (EC2, RDS, S3, ALB, Route53) migration/operations, and GitLab CI/CD pipelines.

---

## 🛠️ Tech Stack

- **Languages**
  - Java (5 yrs — Spring/Spring Boot system development & operations)
  - PHP (7 yrs — legacy system analysis & migration)
  - JavaScript (5 yrs — jQuery)
  - C#/C++ (2.5 yrs — embedded systems, 3D graphics processing)
  - Python (0.5 yr — tooling/MCP scripts, token-saving & log compression automation, data analysis)
  - JSP (0.5 yr)
- **Databases**
  - MySQL (8.5 yrs — performance optimization, large-scale data handling)
  - PostgreSQL, Tibero/Oracle (0.5 yr — enterprise environments)
- **Design & Engineering:** REST API, JPA, Domain Modeling, OOP, Legacy Refactoring, Kafka
- **Cloud:** AWS (EC2, RDS, ALB, S3, Route53)
- **CI/CD & Collaboration:** GitLab CI/CD, Git, Jira, Confluence, Slack
- **AI Agentic Tools:** Claude Code, Codex, Cursor, Antigravity, OpenCode (with oh-my-openagent)
- **Other:** STM32 Embedded Development

---

## 💼 Work Experience

### BNS Soft (Freelance / Principal Engineer) *Jun 2026 – Present*
*Tech Stack: Java 21, Spring Boot 4.1, PostgreSQL, Kafka, Claude Code, Codex*
- Next-generation domestic sales system project for H Automotive (In Progress)
- Developed backend services for the quotation and reservation system used by branch and dealership sales representatives
- Hyundai-Kia common module coordination: as the Kia-side lead for Notification, Kafka consumer, and Paperless, defined the common/company-specific boundary, shared plans, commit hashes, and class paths with Hyundai counterparts, and raised MRs directly on their side when needed to align both structures for maintainability.
- **AI Agent Development Environment:** Applied script-based monthly AI log compression/retrospectives to recursively update `CLAUDE.md`, memory, and scripts, establishing token-saving scripts, approval boundaries, and analysis standards *(see link in `Core Competencies` above)*

---

### Conseeplay (Freelance / Principal Engineer) *Nov 2025 – Apr 2026*
*Tech Stack: Java 1.7, Spring Framework, Tibero, JSP, Nexacro*
- Maintenance and full refactoring of the login service for H Automotive’s overseas sales system
- Unified member-information validation logic that was duplicated and partially missing across controllers in an overseas sales system over 20 years old into DTOs and a validation service (Facade, Rule Based Authentication), and improved it into an extensible structure introducing FIDO and Google OTP.
- **Result:** Established an extensible structure allowing new authentication methods to be added without breaking existing features, improving maintainability
- *(Ended upon contract completion)*

---

### Namerica Accountancy LLP (Freelance) *Sep 2024 – Oct 2025*
*Tech Stack: Java, Spring Boot, JPA, MySQL, AWS (EC2, RDS), Stripe*
- End-to-end build (planning, design, development) of a CRM system for client onboarding, accounting task assignment, progress tracking, and billing
- **Situation:** Manual client management and task allocation forced accountants to spend valuable time on back-office administrative work
- **Action:** Led the full lifecycle—business requirement analysis, architecture design (following DDD and REST API principles), data modeling (JPA/JPQL), backend development, AWS deployment, and Stripe payment integration. Leveraged AI coding tools (Cursor, Antigravity) to accelerate early-stage development
- **Result:** Automated email/Excel-based document requests and billing workflows so accountants could focus on core accounting work
- *(Project completed)*

---

### Tour Marketing Korea (Deputy General Manager, IT Planning Team) *Sep 2018 – Apr 2024*
*Tech Stack: PHP, CodeIgniter, Java, Spring Boot, MySQL, AWS*
- Improved operational efficiency and scalability of cruise and rental car booking platforms
- **Situation:** Legacy user-facing and back-office systems caused low operational efficiency
- **Action:**
  - Analyzed As-Is legacy PHP code and migrated it to an MVC framework (CodeIgniter), improving DB schemas and optimizing slow queries
  - Cruise settlement structuring: classified deduction items by burden bearer and automated category-level compensation processes, minimizing manual calculation and reconciliation in a settlement structure accumulated over roughly 10 years; integrity checks now run from the confirmation-entry stage.
  - Migrated infrastructure from KT Cloud to AWS (EC2, RDS), strengthening security with VPC, ALB, and WAF
  - Led initial architecture, tech stack selection, and data/domain design for migrating the rental car service to Java/Spring Boot *(halted due to business reasons)*
- **Result:** Reduced manual settlement workload by 95% and improved maintainability and operational efficiency

---

### Dino Co., Ltd. (Manager, Development Team) *May 2017 – Sep 2018*
*Tech Stack: C#, C++, Revit, 3DS Max*
- Developed a new BIM (Building Information Management) system for semiconductor plant design (clients: S and H)
- Built BIM data import/export plugins for 3D graphics tools (Revit, 3DS Max)
- Researched and developed spatial data structures for point cloud data rendering

---

### RealIdentity Co., Ltd. (Senior Researcher) *Mar 2016 – May 2017*
*Tech Stack: C, C++, C#, STM32*
- Researched and developed biometric fingerprint liveness detection algorithms (real vs. spoofed)
- Implemented STM32 firmware verification and built a PC demo GUI
- **Outcome:** Supplied the algorithm to the Public Procurement Service (PPS) fingerprint security token and KT Wizstick2

---

### Pongdang.com (Manager, Development Team) *Mar 2015 – Mar 2016*
*Tech Stack: PHP, Java, MySQL, CodeIgniter, ZPL*
- Maintained e-commerce customer and admin web pages
- Developed a new order-integrated WMS for a DHL 3PL fulfillment center (barcode printing and digitizing Picking, Inspection, and Sending workflows)

---

### RealFont (Researcher) *Sep 2013 – Mar 2015*
*Tech Stack: Java, Android, PHP, MySQL, C, JNI, Netty*
- Maintained an Android handwriting font creation app, PHP server, and MySQL database
- Developed and maintained a JNI-based C font conversion core engine and a Java/Netty API server

---

### KAIST SBIE Lab (Postdoctoral Researcher) *Aug 2010 – Nov 2011*
*Tech Stack: Java, C++*
- Researched and developed a graph visualization tool for intracellular gene and protein expression networks

---

## 🎓 Education

### KAIST — Bio and Brain Engineering
*M.S. (Aug 2008 – Aug 2010)*
- Research on digital circuit design using evolutionary algorithms (C++, Java, MATLAB)

### Hansung University — Information and Communication Engineering
*B.S. (Mar 2001 – Aug 2008)*
- Project: Designing an 8-bit MCU using FPGA

---

## 🗣️ Languages
- **English:** Business proficiency (TOEIC 905, OPIc IM3)
- **Korean:** Native

## 🗣️ Languages
-   English: Business Level (TOEIC 905, OPIC IM3)
-   Korean: Native
