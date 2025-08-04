## Meeting 1 - 21/07/2025

### Attendees  
- **Product Owner:** David  
- **Team Members:** Navheen, Krittapas  

### Meeting Summary  

Our team was formally briefed on the new project for this semester: a **Course Comparison Web Application**. This application will allow users to search and compare BIT courses from our institution against similar offerings from other universities.  

### Key Discussion Points  

1️⃣ **Project Introduction & Objectives**  
- The application will function as a web platform to **search, retrieve, and compare course information**.  
- It will leverage **sentence transformer models** to understand and compare course descriptions in a meaningful way.  

2️⃣ **Technical Research & Initial Tasks**  
- Team members were instructed to review the **Sentence Transformers documentation**, with a focus on:  
  - The **Getting Started** section  
  - The **Transformer Models** overview  
- Research was also assigned to evaluate and decide on the **appropriate tech stack** (e.g., backend, frontend, hosting).  
- The repository setup will include a **GitHub project board** and initial **Wiki pages** for documentation and notes.  

3️⃣ **Initial Project Setup Plan**  
- Before the next meeting, the goal is to:  
  - Finalize the selection of project technologies  
  - Set up the GitHub repository with project board and wiki sections  

### Action Items  

| Task | Assignee | Due Date | Status |
|------|----------|----------|--------|
| Review Sentence Transformers documentation | All Team Members | 28/07/2025 | In Progress |
| Research and finalize technology stack | All Team Members | 28/07/2025 | In Progress |
| Set up GitHub repository with project board and wiki | All Team Members | 28/07/2025 | In Progress |

### Next Steps & Meeting Schedule  
- **Next Meeting Date:** 28/07/2025  
- **Next Meeting Agenda:**  
  - Review progress on technology research and repo setup  
  - Finalize selected tools and frameworks  
  - Begin planning for the data ingestion and course comparison components  

## Meeting 2 - 28/07/2025

### Attendees  
- **Product Owner:** David  
- **Team Members:** Navheen, Krittapas  

### Meeting Summary  

We met with David to present the results of our research and finalize the technology stack for the project. The main focus moving forward is to begin development on the first prototype of the course comparison functionality.

### Key Discussion Points  

1️⃣ **Technology Stack Confirmation**  
- The team confirmed the use of the following technologies:  
  - **FastAPI** for the backend  
  - **React** for the frontend  
  - **Render** for hosting the website and backend services  
- Render will also be used for database hosting when needed later in development.

2️⃣ **Data Preparation and LLM Integration**  
- David advised us to focus on converting the provided **course data document** into a **structured JSON format**.  
- An **LLM will be used to parse the document** into structured data.  
- He emphasized the importance of understanding **structured data output** techniques and formats.

3️⃣ **Prototype Requirements**  
- David would like to see an **initial prototype** of a working web application by the next meeting.  
- The prototype should include:  
  - A **search bar**  
  - Functionality to search and return **courses similar in wording** to the user input  

### Action Items  

| Task | Assignee | Due Date | Status |
|------|----------|----------|--------|
| Convert course document into structured JSON format | All Team Members | 04/08/2025 | In Progress |
| Read and understand structured data output techniques | All Team Members | 04/08/2025 | In Progress |
| Begin building a prototype with working search functionality | All Team Members | 04/08/2025 | In Progress |

### Next Steps & Meeting Schedule  
- **Next Meeting Date:** 04/08/2025  
- **Next Meeting Agenda:**  
  - Demo the first working prototype  
  - Evaluate search accuracy and results  
  - Plan database schema and course ingestion pipeline  

## Meeting 3 - 04/08/2025

### Attendees  
- **Product Owner:** David  
- **Team Members:** Navheen, Krittapas  

### Meeting Summary  

We presented our current progress to David, including the structured data output and a basic frontend displaying parsed course content. David was satisfied with the team's direction and provided feedback and next steps to further enhance the project.

### Key Discussion Points  

1️⃣ **Progress Review**  
- Demonstrated the structured output generated from the course outline using **GPT-4o mini**, integrated locally.  
- Showed the **initial frontend**, which displays parsed course data from the backend.  
- David confirmed that we're **on the right track** and encouraged us to continue refining the system.

2️⃣ **Improving Course Descriptions**  
- Current course descriptions are **too brief**.  
- David advised that future summaries should better leverage details from the **"Aim" and "Learning Outcomes"** sections of the course outline to generate **richer, more informative descriptions**.

3️⃣ **Frontend Navigation Menu**  
- A **programme selection menu/taskbar** should be created to allow navigation across multiple degree programmes (e.g., BIT, BCS, BSE).  
- These additional programmes do **not need to be populated** with real data yet, but the navigation **structure should be implemented**.

4️⃣ **Search Functionality & Evaluation**  
- Begin development of the **search feature** once backend data is finalized.  
- Search results should display **courses with similar content** to the user's query using semantic comparison.  
- Received a **course outline from another university** to use as a **test case**.  
- A **search evaluation component** should be built to measure how accurate and relevant search results are.

### Action Items  

| Task | Assignee | Due Date | Status |
|------|----------|----------|--------|
| Improve course descriptions using detailed sections (aim, learning outcomes, etc.) | All Team Members | 11/08/2025 | In Progress |
| Implement a programme selection menu in the frontend | All Team Members | 11/08/2025 | In Progress |
| Finalize backend data and begin implementing search functionality | All Team Members | 11/08/2025 | In Progress |
| Create a search evaluation component using external university course data | All Team Members | 11/08/2025 | In Progress |

### Next Steps & Meeting Schedule  
- **Next Meeting Date:** 11/08/2025  
- **Next Meeting Agenda:**  
  - Show improvements to course descriptions  
  - Demo navigation menu for multiple programmes  
  - Present initial search functionality  
  - Review search accuracy with external course data  
