# Mini DevIntel AI 🚀
### AI-Powered Project Idea Validator

Mini DevIntel AI is an AI-powered project idea validation assistant that helps students, beginner developers, freelancers, and startup founders evaluate software ideas before development.

It researches similar public GitHub repositories, retrieves repository information, and uses an AI agent to generate an evidence-based project validation report.

## 🎥 Project Demo

**Watch the Demo Video:** [Add your YouTube or Google Drive video link here]

## ✨ Key Features

- **Project Idea Analysis:** Submit a project idea and description for evaluation.
- **GitHub Repository Search:** Discover similar open-source projects.
- **README Retrieval:** Retrieve information about existing repositories.
- **AI-Powered Analysis:** Compare ideas with existing projects.
- **Feature Gap Identification:** Identify possible opportunities for differentiation.
- **MVP Recommendations:** Suggest practical features for the first version.
- **Technology Suggestions:** Recommend suitable technologies.
- **Validation Report:** Generate structured reports with research links, risks, and next steps.

## 🛠️ Technologies Used

- Python
- n8n Workflow Automation
- Model Context Protocol (MCP)
- FastMCP
- GitHub REST API
- AI Agent / LLM
- JSON

## 🏗️ System Architecture

1. User submits a project idea.
2. n8n receives and validates the input.
3. The AI agent connects to the custom MCP server.
4. MCP tools search GitHub repositories.
5. Repository README information is retrieved.
6. The AI analyzes the collected information.
7. A structured project validation report is generated.

## 🔧 MCP Tools

| Tool | Purpose |
|---|---|
| `search_github_projects` | Search similar public GitHub repositories |
| `get_repository_readme` | Retrieve repository README content |
| `analyze_project_idea` | Analyze and validate the submitted idea |

## 📊 Project Validation Report

The generated report includes:

- Project idea summary
- Similar GitHub projects
- Existing features
- Potential differentiators
- Suggested MVP features
- Technology recommendations
- Risks and limitations
- Recommended next steps
- Research source links

## 📁 Project Files

| File | Description |
|---|---|
| `agent Client.json` | n8n agent workflow |
| `agent_server.json` | n8n server workflow |
| `AI_Project_Idea_Validator.xlsx` | Project idea validator resource |
| `Mini_DevIntel_AI_Project_Specification.txt` | Project specification |
| `DevIntel_AI_Project_Proposal_Kainat_Bibi.pdf` | Project proposal |
| `Workflow_and_Website.docx` | Workflow and website documentation |

## ⚙️ Setup and Usage

1. Clone this repository:

   ```bash
   git clone YOUR_REPOSITORY_URL
   ```

2. Navigate to the project directory:

   ```bash
   cd Mini-DevIntel-AI
   ```

3. Install the required Python dependencies according to your MCP server implementation.

4. Configure your AI model and GitHub API settings, if required.

5. Import the provided n8n workflow JSON files into n8n.

6. Configure the MCP server connection.

7. Start the workflow and submit a project idea for analysis.

## 🎯 Target Users

- University students
- Final-year project developers
- Beginner software engineers
- Freelancers
- Startup founders

## 🚀 Future Improvements

- PDF report generation
- Detailed competitor comparison
- Streamlit dashboard
- Research history and report storage
- Additional repository research sources

## ⚠️ Limitations

GitHub search results represent examples of similar public projects, not a complete competitor or market survey. Analysis depends on the availability and quality of retrieved repository information.

#Link of Mini_DevIntel_AI Web App
https://mini-devintel-ai.ai.studio/

## 👩‍💻 Author

**Kainat Bibi**

BS Computer Science | AI & Automation Enthusiast

- GitHub: https://github.com/Kainat-CS29
- LinkedIn: https://linkedin.com/in/kainat-basharat-20bb7b221

---

⭐ If you find this project useful, consider giving it a star!
