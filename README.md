# Airia agent (HR_Assistant)
AI-Powered Candidate Shortlisting System Using Airia
Version: 1.0
Owner: Magathi Sanjai
Project Type: Automated Candidate Screening & Ranking
Platform: Airia (Multi-Agent System)
Audience: Hiring Managers, Data Science Leaders, Stakeholders, AI Teams
1. Project Overview
This project delivers an AI-driven Candidate Shortlisting System built using Airia’s multi-agent
capabilities.
The system uses three AI agents to streamline candidate evaluation for AI/ML Engineer roles by:
1. Extracting candidate profiles from the web
2. Formatting structured candidate summaries
3. Ranking candidates based on AI/ML requirements
2. System Architecture
The system uses three agents, each with a dedicated role:
Agent 1 — Candidate Scraper Agent
- Gathers 10 candidate profiles for AI/ML Engineer roles
- Produces structured summaries (skills, experience, role, background)
Agent 2 — Candidate Document Formatter
- Formats the candidate list using headers, bullet points, spacing
- Produces clean, Google-Doc-ready text
NOTE: Airia cannot create or upload Google Docs. Users must manually paste the output into Google
Docs.
Agent 3 — Candidate Ranking Agent
- Scores candidates (0–5) based on:
• Skill match
• Years of experience
• Relevance to AI/ML and Data Science
- Returns Top 5 candidates with strengths + missing skills
3. End-to-End Workflow
Agent 1 ® Scrapes candidate profiles
Agent 2 ® Formats candidate list
Agent 3 ® Scores and ranks candidates
Outputs include:
- Structured candidate summaries
- Ranked shortlist of Top 5 candidates
- Clear reasoning for each ranking
4. Why This System Was Created
- Reduces hours of manual screening to seconds
- Ensures objective, consistent evaluation
- Scales easily across job roles
- Provides transparent, data-driven hiring decisions
5. Document Handling Note (Important)
Airia cannot:
- Create Google Docs
- Upload files
- Store documents
Therefore:
Users must manually copy formatted output into a Google Doc OR store it wherever preferred (Drive,
Notion, Word, etc.).
6. Usage Instructions
Step 1: Run Agent 1 — “Get me 10 AI/ML Engineer candidate profiles.”
Step 2: Send output to Agent 2 — “Format this candidate list.”
Step 3: Send formatted list to Agent 3 — “Rank and return Top 5 candidates.”
Step 4: Manually paste the formatted document into Google Docs.
Step 5: Share the outputs with hiring teams.
7. Benefits to Stakeholders
- Faster shortlisting
- Clean documentation
- Transparent reasoning
- Reduced hiring time cycle
8. Future Enhancements
- Multi-role candidate ranking
- Skill-gap analytics
- Automatic resume parsing
- Weighted ranking models
9. Conclusion
This Airia-based multi-agent workflow provides an efficient, scalable system for shortlisting AI/ML
Engineer candidates.
It reduces manual work, improves decision-making, and produces clear, professional documentation.
