# 🐙 GitHub Repository Info Fetcher (Python CLI)

A simple Python CLI application that fetches repository information using the GitHub API.

---

# 📌 Features

* Fetch repository details from GitHub
* Displays:

  * Repository name
  * Owner
  * Description
  * Stars
  * Forks
  * Main programming language
  * Repository URL

---

# 📂 Project Structure

```
github_repo_fetcher
│
├── repo_info.py
├── requirements.txt
└── README.md
```

---

# ⚙ Requirements

* Python 3.x
* requests library

Install dependency:

```bash
pip install requests
```

---

# 🚀 Run the Program

Navigate to the project folder:

```bash
cd github_repo_fetcher
```

Run the script:

```bash
python repo_info.py
```

---

# 💻 Example

```
Enter GitHub username: torvalds
Enter repository name: linux
```

Output:

```
Name: linux
Owner: torvalds
Description: Linux kernel source tree
Stars: 180000
Forks: 50000
Language: C
```

---

# 🧠 Concepts Used

* REST API requests
* JSON parsing
* Python dictionaries
* CLI input/output

---

# 📜 License

MIT License
