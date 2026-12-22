# Travel Reimbursement Approval Agent
## Design
- Python tools: eligibility, receipt, timeliness, threshold, limits (decision aur hisaab)
- RAG: gemini-embedding-001 se policy rules ki similarity search
- Gemini 3.5 Flash-Lite: function calling se reason likhta hai
- Pydantic: output validation
- pandas: dashboard
## Run
pip install google-genai pydantic pandas numpy ipykernel python-dotenv
.env me GEMINI_API_KEY daalo, phir agent.ipynb me Run All
## Note
Sample rules aur claims demo data hain.