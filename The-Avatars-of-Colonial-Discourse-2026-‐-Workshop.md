# The Avatars of Colonial Discourse - Journal of Digital History Workshop

## Agenda 

|               | Activity                                              |
| ------------- | ----------------------------------------------------- |
| 14:00 - 15:00 | Word of editorial manager                             |
| 15:00 - 15:15 | Coffee break ☕️                                       |
| 15:15 - 16:00 | Environment setup, talk about the tools (Jupyter environment, IDE, Git...)|
| 16:00 - 16:30 | Writing time                      |
| 16:30 - 17:00 | Wrap up and presentations 🚀                   |

## Word of our editorial manager

[Link to Editor's Slides](https://docs.google.com/presentation/d/10WMetOlmQxw5EUBoSsC587nhPYDwYd2rOFnwLdcIluY/edit?slide=id.gb8edf9a515_5_0#slide=id.gb8edf9a515_5_0)

## Part 1: GitHub 's template

- Presentation of the repository's structure
- Overview how GitHub is used during all the process 

## Part 2: Environment Setup

**What you need to do:**
- Choose your setup approach

| Approach                  | Best For       | How It Works                                                                                                                                                                                                                                                                                                                          |
| ------------------------- | -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Local installation        | Advanced users | 1. Use your own Python/Conda setup <br>2. Clone the repository template <br>3. Launch from a terminal in the directory the Jupyter Lab application with `jupyter lab`<br>4. Install [jupyterlab-citation-manager](https://pypi.org/project/jupyterlab-citation-manager/)                                               |
| [Jupyter Stack](https://github.com/C2DH/journal-of-digital-history-jupyter-stack) with Docker | Beginners      | 1. Docker container with pre-installed tools<br>2. Clone the container with [Jupyter Stack](https://github.com/C2DH/journal-of-digital-history-jupyter-stack)<br>3. Mount the container with `docker compose up` in Terminal<br>4. Insert your Zotero API key in the popping window<br>3. Run `article.ipynb` from the Work directory |
| [Google Colab](https://colab.research.google.com/) | Beginners, quick testing, no install required | 1. Go to [Google Colab](https://colab.research.google.com/) <br>2. File → Open notebook → GitHub tab, paste the repository URL and select `article.ipynb` <br>3. In a new cell, install dependencies with `!pip install -r requirements.txt` <br>4. ⚠️ Colab does not support JupyterLab extensions, so [jupyterlab-citation-manager](https://pypi.org/project/jupyterlab-citation-manager/) (Zotero integration) will not work — citations must be added manually |
| [Positron](https://positron.posit.co/) | Users who want a modern, native notebook IDE | 1. Download and install [Positron](https://positron.posit.co/) (Posit's IDE for Python & R) <br>2. Clone the repository template <br>3. Open the repository folder in Positron <br>4. Create/select a Python environment and install dependencies with `pip install -r requirements.txt` <br>5. Open `article.ipynb` and run it using Positron's built-in notebook interface |
| JupyterHub                | Teams/institutions with a shared, managed server | 1. Log in to your institution's or organization's JupyterHub instance <br>2. Open a terminal from the Jupyter interface <br>3. Clone the repository template with `git clone <repo-url>` <br>4. Install dependencies with `pip install -r requirements.txt` <br>5. Open `article.ipynb` from the file browser and run it |

💡 If at some point you are lost during the workshop, do not forget to ask for help 😃

You can  also check our guidelines and follow the video tutorial : 
- [Mac OS](https://journalofdigitalhistory.org/en/guidelines/AuthorGuideline-mac)
- [Windows](https://journalofdigitalhistory.org/en/guidelines/AuthorGuideline-windows)
### 0. Install tools

> ⚠️ *Optional: if you choose local installation then you can install Python*. *If you choose the Docker installation, then Python is already integrated inside the container* 😉

 *How to install Python ?*
 - *You can use different tools to have Python on your machine. Choose one of them :* 
	 - *[Conda](https://docs.conda.io/projects/conda/en/latest/index.html) can help for managing [Python](https://www.python.org/downloads/) environments*
	 - *[Python](https://www.python.org/downloads/) official website*
	 - *[Uv](https://docs.astral.sh/uv/guides/install-python/) a very fast installer* (dedicated page to [work with Jupyter](https://docs.astral.sh/uv/guides/integration/jupyter/#using-jupyter-with-a-non-project-environment))

**What you need to do:**
1. Install [Docker Desktop](https://www.docker.com/products/docker-desktop/)
2. Install [Github Desktop](https://github.com/apps/desktop)

### 1. Zotero API Key

**What you need to do:**
- **Install the Zotero app** on your computer : https://www.zotero.org/
- **Generate your API key** by visiting [https://www.zotero.org/settings/security](https://www.zotero.org/settings/security)

**💡 Hint:** The API key is like a password for your Zotero library—it allows your code to access your references programmatically.

### 2. Clone the Repository Template

**What you need to do:**
- Clone the template repository to your computer using Git by using the green `Code` button
<img width="927" height="59" alt="Screenshot 2026-05-29 at 11 20 22" src="https://github.com/user-attachments/assets/7ccd05ce-2ff0-4960-81ba-61300302c407" />
<img width="424" height="349" alt="Screenshot 2026-05-29 at 11 20 29" src="https://github.com/user-attachments/assets/fe7140c3-7326-4f71-a833-a864d08cf217" />

- Familiarize yourself with the **README formatting** (written in Markdown)
	- You can even create your own markdown file in your new Github repository
	- A good resource to be familiar with the [Markdown syntax](https://www.markdownguide.org/basic-syntax/)

**💡 Hint:** Markdown is a simple formatting language. Use `#` for headings, `**text**` for bold, `*text*` for italic, and `-` for bullet points. We can also create Table in Markdown 😉 

- Learn about Git basics: **commits** and **push** operations 
- Launch a Binder environment using the button in the README

<img width="733" height="186" alt="Screenshot 2026-05-29 at 11 22 37" src="https://github.com/user-attachments/assets/9602a46b-399b-4fdc-909c-c7a3fb5c38b8" />

**💡 Hint:**  The Binder button lets you run code in the cloud without installing anything locally!

### 3. Jupyter Lab Setup

**Reminder :** if you do not use our Docker, to run Jupyter Lab you need to use this command line `jupyter lab`

**💡 Hint:** Not sure which to choose? If you're new to coding environments, go with the Docker option. It handles installation headaches for you!

- Explore the **Tag Palette** in Jupyter Lab (click on the 2 wheels icon in right-top corner) 

<img width="892" height="969" alt="palette_tag" src="https://github.com/user-attachments/assets/cd14ff01-88ee-4513-827e-c2cbffa3bb2b" />



---



---



## Notebook presentations and wrap up !

### JDH notebook viewer

If you want to see how your Jupyter Notebook is rendering on Journal Of Digital History website, then you can use our [Preview Notebook page](https://journalofdigitalhistory.org/en/notebook-viewer-form).

<img width="932" height="439" alt="Screenshot 2026-05-29 at 14 52 41" src="https://github.com/user-attachments/assets/5df8347c-9e65-4f4d-99c4-bda47444982a" />

Now it is time for you to present what you have done to the rest of participants 🚀