# Developer Portfolio

**Beginner Developer Ecosystem Portfolio**  
A semester capstone demonstrating Linux command-line skills, Bash automation, Git/GitHub workflow, API interaction, Python, Markdown documentation, and professional development planning.

## Repository structure

```text
DeveloperPortfolio/
├── Linux/
│   ├── system_profile.sh
│   ├── linux_commands.sh
│   └── system_documentation.md
├── ShellScripts/
│   ├── backup.sh
│   ├── file_report.sh
│   └── README.md
├── API/
│   ├── fetch_posts.py
│   ├── api_response.json
│   └── README.md
├── Portfolio/
│   ├── resume_template.md
│   ├── learning_roadmap.md
│   └── README.md
├── Screenshots/
│   └── ADD_SCREENSHOTS_HERE.md
└── README.md
```

## Learning outcomes

- Run and document common Linux/Bash commands.
- Write and execute reusable shell scripts.
- Use Git to track project changes and publish a public GitHub repository.
- Request data from a public REST API and save its JSON response.
- Use Python's standard library to process JSON.
- Present a resume, LinkedIn profile, and structured learning roadmap.

## Tools

- Git Bash or another Bash terminal
- Git
- Python 3
- GitHub account
- Internet connection for the live API request

## Run the project

### Linux command evidence
Open Git Bash in this folder and run:
```bash
bash Linux/system_profile.sh
bash Linux/linux_commands.sh
```
Save terminal screenshots in `Screenshots/`.

### Bash automation
```bash
bash ShellScripts/file_report.sh .
bash ShellScripts/backup.sh Linux
```
The backup script creates a timestamped archive in `backups/`.

### API + Python
```bash
python API/fetch_posts.py
```
The script fetches posts from JSONPlaceholder and updates `API/api_response.json`. Internet access is required.

## Evidence checklist

- [ ] Screenshot of Linux commands and system profile
- [ ] Screenshot of both Bash scripts running
- [ ] Screenshot of API script running successfully
- [ ] Screenshot of public GitHub repository and folder structure
- [ ] Add your own LinkedIn profile screenshot in `Screenshots/`
- [ ] Replace the resume template with your final personal resume PDF

## Author

Anupriya  
B.Tech – Artificial Intelligence & Machine Learning  
K.R. Mangalam University
