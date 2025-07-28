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

