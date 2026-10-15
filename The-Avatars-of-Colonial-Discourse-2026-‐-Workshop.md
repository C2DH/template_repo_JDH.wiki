# The Avatars of Colonial Discourse - Journal of Digital History Workshop

## Agenda

|               | Activity                                                                               |
| ------------- | -------------------------------------------------------------------------------------- |
| 14:00 - 14:30 | Word of editorial manager                                                              |
| 14:30 - 15:45 | [Part 1: JDH template repository](https://github.com/C2DH/template_repo_JDH/wiki/The-Avatars-of-Colonial-Discourse-2026-%E2%80%90-Workshop#part-1-jdh-repository-template-on-github) <br> [Part 2: One Notebook many homes - your setup](https://github.com/C2DH/template_repo_JDH/wiki/The-Avatars-of-Colonial-Discourse-2026-%E2%80%90-Workshop#part-2-one-notebook-many-homes---your-setup) <br> |
| 15:45 - 16:00 | Coffee break ☕️                                                                        |
| 16:00 - 16:30 | Writing time <br> [Part 3: Writing Environments for JDH - Advantages and Limitations](https://github.com/C2DH/template_repo_JDH/wiki/The-Avatars-of-Colonial-Discourse-2026-%E2%80%90-Workshop#part-3--writing-environments-for-jdh-notebooks---advantages-and-limitations)    |
| 16:30 - 17:00 | [Part 4: Notebook presentations and wrap up 🚀](https://github.com/C2DH/template_repo_JDH/wiki/The-Avatars-of-Colonial-Discourse-2026-%E2%80%90-Workshop#part-3--writing-environments-for-jdh-notebooks---advantages-and-limitations)                                          |

## Word of our editorial manager

:link: [Link to Editor's Slides](https://docs.google.com/presentation/d/1d-NbiAT907jA-ldT1jaR4AG36NSO2Mu5BfijCcbhBt4/)

## Part 1: JDH repository template on GitHub

- **Introduction of each participant**
- Presentation of the [repository's structure](https://github.com/C2DH/template_repo_JDH) - overview of the template article [![JDH template](https://img.shields.io/badge/notebook-link-e2d610?logo=jupyter&logoColor=white)](https://notebook.link/github/C2DH/template_repo_JDH/commit/94d533eaae132d9b1d0b093d80c1525cdf15c9aa/lab/) and the [technical pipeline](https://github.com/C2DH/template_repo_JDH/wiki/The-Avatars-of-Colonial-Discourse-2026-%E2%80%90-Workshop#technical-review-pipeline)
- Overview about how GitHub is used during all the process

### What is a Jupyter Notebook ?

A Jupyter Notebook is a file format where you can mix text written in Markdown and Python code by using cells.
<img width="700" height="232" alt="Screenshot 2026-10-13 at 15 04 59" src="https://github.com/user-attachments/assets/0014242a-da00-4fd7-b60b-b31c148e20d7" />

To execute **one selected cell** you can use the shortcut `cmd+shift` or `ctrl+shift` or by clicking on the :arrow_forward:.

> [!WARNING]  
> For the code cell, you need sometimes to have executed previous cells before to be able to reach some variables.

You can execute **all the cells**, with the icon :fast_forward:.

### Git and GitHub

:link: [Link to the slides about Git/GitHub](https://docs.google.com/presentation/d/1aUner4itOzCyPkO3REbdlgPJGQ0IiIHgFANfII6CX6c/edit?slide=id.h302e2db6783f6b69_0_0#slide=id.h302e2db6783f6b69_0_0)

To have Git on your machine, you can :

- install directly [Git](https://git-scm.com/install/) if you are familiar with command line interface (CLI) through a terminal
- install [Github Desktop](https://github.com/apps/desktop) if your prefer to have a user interface (UI)

**Some basics Git operations : Git workflow**

| Step | Description                      | Git Command Line                                 |
| ---- | -------------------------------- | ------------------------------------------------ | 
| 1    | Start the project                | `git init` or `git clone <HTTPS url or SSH url>` |
| 2    | Work on your side                | `git checkout -b <branch name>`                  |
| 3    | Write your chapter               | _write in your Jupyter notebook_                 |
| 4    | Add your chapter to the envelope | `git add <name of the file>`                     |
| 5    | Give a name to the envelope      | `git commit -m "my commit message"`              |
| 6    | Send envelope to the editor      | `git push`                                       |
| 7    | Integrate it into your book      | `git merge <branch name>`                        |
| 8    | Get update from the editor       | `git fetch` or/and `git pull` if you want to download the update |

### How to make this template yours

**What you need to do:**

1. First, you need to click ont he button `Use this template` and select `Create a new repository`.
   
<img width="700" height="125" alt="Screenshot 2026-10-13 at 11 40 09" src="https://github.com/user-attachments/assets/25231a12-85d1-482c-8c84-07b262456d6d" />

2. It will bring you to a page where you can configure your new repository. Choose the **name**, add a **description** and switch the visibility to **private**.
   
<img width="368" height="500" alt="67f6586f-a06f-4fb6-ac38-6ef5a18767aa" src="https://github.com/user-attachments/assets/d730f239-1bfa-4966-885c-6bd2e9e5b61e" />

3. Once you have your repository created based on our JDH template, you can clone it to your computer by using Git. Click on the `<> Code` green button. If you do not have any SSH configure for GitHub, you can copy/paste the HTTPS link and add it to `git clone <https link>` in your terminal. Or you can use GitHub Desktop.
   
<img width="372" height="342" alt="1a1d2267-c514-4ee2-a5eb-2582c76b140f" src="https://github.com/user-attachments/assets/2e340d92-3783-4969-9f4c-c99ce1062ced" />

Do not hesitate, to familiarize yourself with the **README file** (written in Markdown). - You can even create your own markdown file in your new Github repository - A good resource to be familiar with the [Markdown syntax](https://www.markdownguide.org/basic-syntax/)

> **💡 Hint:** Markdown is a simple formatting language. Use `#` for headings, `**text**` for bold, `*text*` for italic, and `-` for bullet points. We can also create Tables in Markdown or add links (actually this whole tutorial is written in Markdown) 😉

You can launch a Binder environment using the button in the README.

<img width="176" height="52" alt="Screenshot 2026-10-14 at 09 20 23" src="https://github.com/user-attachments/assets/a1e9d859-39a8-43a9-bd62-b856c9d5c8c1" />

> **💡 Hint:** The Binder button lets you run code in the cloud without installing anything locally!

## Part 2: One notebook, many homes - your setup

**What you need to do:** Choose your setup approach.

| Approach                                                                                      | Best For                                         | Core value                                                                                                                                                    |
| --------------------------------------------------------------------------------------------- | ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Local installation](https://github.com/C2DH/template_repo_JDH/wiki/The-Avatars-of-Colonial-Discourse-2026-%E2%80%90-Workshop#part-3--writing-environments-for-jdh-notebooks---advantages-and-limitations)                                                                            | Hands-on/DIY                                    | Control, but you own the setup and dependencies                                                                                                               |
| [Jupyter Stack with Docker](https://github.com/C2DH/template_repo_JDH/wiki/The-Avatars-of-Colonial-Discourse-2026-%E2%80%90-Workshop#2-jupyter-stack-with-docker) | Reproducible/Containerized                     | Isolation, portability, a methodology that lasts                                                                                                              |
| [Google Colab](https://github.com/C2DH/template_repo_JDH/wiki/The-Avatars-of-Colonial-Discourse-2026-%E2%80%90-Workshop#3-google-collab)                                            | TurnKey                                          | Convenience, support, Gemini, GPU, cloud                                                                                                                      |
| [Positron](https://github.com/C2DH/template_repo_JDH/wiki/The-Avatars-of-Colonial-Discourse-2026-%E2%80%90-Workshop#4-positron)                                                        | Analyst-first/Polyglot IDE                     | A native data-science IDE for Python and R users: variable and data explorer, plots, console and notebooks in one place, with environment management built in |
| [JupyterHub](https://github.com/C2DH/template_repo_JDH/wiki/The-Avatars-of-Colonial-Discourse-2026-%E2%80%90-Workshop#5-jupyterhub)                                                                                    | Teams/institutions with a shared, managed server | One managed server for many users: centralized setup, authentication and resources, so each person gets a ready-made environment without installing anything |
| [Notebook.link](https://github.com/C2DH/template_repo_JDH/wiki/The-Avatars-of-Colonial-Discourse-2026-%E2%80%90-Workshop#6-notebooklink)                                                                                   | Authors, teachers and readers who want to run or share a notebook with nothing to install | Notebooks run entirely in the browser through JupyterLite and WebAssembly, with cloud-stored projects, permalinks to shareable notebooks, and no server or setup. |

> 💡 If at some point you are lost during the workshop, do not forget to ask for help 😃

### 1. Local installation

> ⚠️ _If you choose local installation then you have to install Python_.

#### How to install Python?

You can use different tools to install Python on your machine. Choose one of them:

- [Python](https://www.python.org/downloads/) - the official website
- [uv](https://docs.astral.sh/uv/guides/install-python/) - a very fast installer (see the dedicated page on [using it with Jupyter](https://docs.astral.sh/uv/guides/integration/jupyter/#using-jupyter-with-a-non-project-environment))
- [Conda](https://docs.conda.io/projects/conda/en/latest/index.html) can help manage [Python](https://www.python.org/downloads/) environments if you prefer a graphical user interface (UI).

Once you have installed Git on your computer (see above for links), you can directly `git clone` the repository into the directory of your choice.

#### How to write in a Jupyter Notebook?

You will have to write your article in `article.ipynb`.

There are several ways to write inside a `.ipynb` file:

- you can use an integrated development environment (IDE) like [VS Code](https://code.visualstudio.com/download?_exp_download=d53503e735), [PyCharm](https://www.jetbrains.com/pycharm/), etc.
- or you can use the Jupyter Notebook interface by launching it from the terminal:
  - if you choose a **Python** installation, according to the official [Jupyter documentation](https://jupyter.org/install), just run `pip install notebook` and then `jupyter notebook` to launch it.
  - if you choose **[uv](https://docs.astral.sh/uv/guides/integration/jupyter/)**, run `uv run --with jupyter jupyter lab`.
  - if you choose **[Conda](https://anaconda.org/channels/conda-forge/packages/jupyterlab/overview)**, you also need to install JupyterLab with `conda install conda-forge::jupyterlab`, or use the Anaconda Navigator app.

### 2. Jupyter stack with Docker

1. Install [Docker Desktop](https://www.docker.com/products/docker-desktop/)

> ⚠️ _If you choose the Docker installation, then Python is already integrated inside the container_ 😉

> **💡 Hint:** You can also check our guidelines and follow the video tutorial :
>
> - [Mac OS / Linux](https://journalofdigitalhistory.org/en/guidelines/AuthorGuideline-mac)
> - [Windows](https://journalofdigitalhistory.org/en/guidelines/AuthorGuideline-windows)

2. You need then to **clone the Jupyter stack**. You can find the repository [here](https://github.com/C2DH/journal-of-digital-history-jupyter-stack). Follow the instruction described above to know how to clone it.

3. Then with the terminal goes to the directory where you cloned with `cd ~/path/to/your/directory`.

4. And then do a `docker compose up` in the terminal, once you are in the right directory. It will launch the container.

5. Launch the Docker Desktop app. You should have a list of containers running (or not). Normally the container `journal-of-digital-history-jupyter-stack` should be listed there.

<img width="700" height="392" alt="11c08868-2449-4a5a-b65f-7185e0523212" src="https://github.com/user-attachments/assets/96af5764-a6d9-452d-83c7-dac12a09870f" />

6. Launch the jupyterlab by clicking on the localhost port in the Docker Desktop app.

<img width="700" height="57" alt="Screenshot 2026-10-13 at 12 22 33" src="https://github.com/user-attachments/assets/a737684a-308a-48d8-86d6-dfa0925eeb8a" />

7. In your browser, you should have a window opened which ask you for a token.

<img width="700" height="464" alt="Screenshot 2026-10-13 at 12 24 42" src="https://github.com/user-attachments/assets/875cf727-bdb6-4e71-9d1f-237a8ba3d750" />

8. To find the token, go back to Docker Desktop app, click on the 3 vertical dots `Show container actions` and then select `View details`

<img width="700" height="178" alt="Screenshot 2026-10-13 at 12 26 59" src="https://github.com/user-attachments/assets/73ad64a0-6625-48f2-ba07-c68ff3add18d" />

9. Then copy/paste the token to previous browser window (see on following screenshot where you can find the token.)

<img width="700" height="432" alt="Screenshot 2026-10-13 at 12 28 05" src="https://github.com/user-attachments/assets/42a3f338-e08c-4595-8118-6cc6038a398c" />

10. And normally, then you should see the jupyter notebook in the Jupyter Lab interface :)

<img width="650" height="500" alt="Screenshot 2026-10-13 at 12 30 16" src="https://github.com/user-attachments/assets/5fcfc839-c52f-484c-a924-2267f0a68749" />

### 3. Google Collab

1. Create your own repository based on the [JDH's template](https://github.com/C2DH/template_repo_JDH) (see above in the Git section).
2. Go on [Google Colab](https://colab.research.google.com/).
3. Link your account with your GitHub account.
4. Click on **Upload notebook**, select **GitHub** and select your repository.

   ![collab_open_github](https://raw.githubusercontent.com/C2DH/jdh-notebook/master/examples/img/collab_open_github.png)

5. Select the `article.ipynb` to open it.
6. Edit it.

> [!WARNING]  
> Colab opens only the `.ipynb` file from a GitHub repository, not the full repository. Therefore the `media` folder is not available in the runtime and assets must be loaded through their absolute `raw.githubusercontent.com` URL. Please have a look on this example from the JDH guidelines.
> ![example_path](https://raw.githubusercontent.com/C2DH/jdh-notebook/master/examples/img/example_path.png)
> On Drive, mounting it (`drive.mount('/content/drive')`) would work, but it asks each reader to authorize access to their own Google Drive, and the assets would have to be copied there first, which breaks the idea of a self-contained article.

7. Resynchronize with GitHub.

   ![collab_github](https://raw.githubusercontent.com/C2DH/jdh-notebook/master/examples/img/collab_github.png)

### 4. Positron

1. Download and install [Positron](https://positron.posit.co/download.html)
2. From file, **New folder from Git**
3. Click on **start Session**

![positron_start_session](https://raw.githubusercontent.com/C2DH/jdh-notebook/master/examples/img/positron_start_session.png)

4. Trust the repository

![positron_trust](https://raw.githubusercontent.com/C2DH/jdh-notebook/master/examples/img/positron_trust.png)

5. Virtual environnement created

![positron](https://raw.githubusercontent.com/C2DH/jdh-notebook/master/examples/img/positron.png)

Documentation [here](https://positron.posit.co/tutorial-get-started-ipynb.html)

### 5. JupyterHub

1. Create your own repository based on the [JDH's template](https://github.com/C2DH/template_repo_JDH)(see above in the Git section).

2. Log in to your institution's or organization's JupyterHub instance (_for the workshop, we have two users account available, do not hesitate to ask to us_)

3. Open a terminal from the Jupyter interface!

<img width="700" height="432" alt="Screenshot 2026-10-13 at 14 37 53" src="https://github.com/user-attachments/assets/0b7cb388-326b-4c69-86f0-9ab869149e6f" />

4. Clone your repository with `git clone <repo-url>`(see above for more details)
   
![github_clone](https://raw.githubusercontent.com/C2DH/jdh-notebook/master/examples/img/github_clone.png)

5. Install dependencies with `pip install -r requirements.txt`

6. Install the citation-manager plugin by using the command line with `pip install jupyterlab-citation-manager`.

7. Open `article.ipynb` from the file explorer and run it.

8. Resynchronize with GitHub repository - you need to create a personal access tokens (classic).
   
![github_token](https://raw.githubusercontent.com/C2DH/jdh-notebook/master/examples/img/github_token.png)

9. Do `git add`, `git commit` and `git push` from the terminal.
   
![github_terminal](https://raw.githubusercontent.com/C2DH/jdh-notebook/master/examples/img/github_terminal.png)

### 6. Notebook.link

You can have an overlook of the template by clicking on the badge
[![JDH template](https://img.shields.io/badge/notebook-link-e2d610?logo=jupyter&logoColor=white)](https://notebook.link/github/C2DH/template_repo_JDH/commit/94d533eaae132d9b1d0b093d80c1525cdf15c9aa/lab/)

1. Open your browser to the page [Notebook.link](https://notebook.link/)
2. Connect with your GitHub account
3. In the home page, clik on New Link button 

![homepage](https://raw.githubusercontent.com/C2DH/jdh-notebook/master/examples/img/notebook_link_home.png)

4. Fill the form with the information related to your repository created with the JDH's template

![notebook_link_github](https://raw.githubusercontent.com/C2DH/jdh-notebook/master/examples/img/notebook_link_github.png)

5. Click after to open it 

![notebook_link_jupyter_view](https://raw.githubusercontent.com/C2DH/jdh-notebook/master/examples/img/notebook_link_jupyter_view.png)

## Part 3 : Writing Environments for JDH Notebooks - Advantages and Limitations



  | JupyterHub | Local installation | JupyterLab in Docker | Google Colab | Positron | Notebook.link
-- | -- | -- | -- | -- | -- | --
Supported languages | Python , R | Python , R | Python , R | Python | Python, R | Python,R
Asset insertion | relative/absolute | relative/absolute | relative/absolute | absolute url | relative/absolute | relative/absolute
Cell tags (figures, tables, hermeneutic layer) | ✅ | ✅ | ✅ | ❌  no native UI - edit JSON | ✅ | ✅
Metadata used for labelling | ✅ | ✅ | ✅ | ❌ no native UI - edit JSON | ❌ no native UI - edit JSON | ✅
AI assistant | plugin to install - Jupyter AI | plugin to install - Jupyter AI | plugin to install- Jupyter AI | Gemini ✅ | Positron assistant ✅ | JupyterLite-AI, using your own API key from most LLM providers
Insertion citation | zotero plugin to install | zotero plugin to install | zotero plugin just to insert API key | BibTeX key in a md cell | BibTeX key in a md cell | BibTeX key in a md cell
GPU | Depends on server | Depends on your machine | Depends on your machine | ✅ Free tier | Depends on your machine | ❌  Runs in the browser
Who manages the environment | Institution | You | You (container) | Google | You | Platform (WebAssembly packages) - Git not available - Cloud storage - Repository limited to 50 MB





## Part 4: Notebook presentations and wrap up !

### JDH notebook viewer

If you want to see how your Jupyter Notebook is rendering on Journal Of Digital History website, then you can use our [Preview Notebook page](https://journalofdigitalhistory.org/en/notebook-viewer-form).

<img width="700" height="330" alt="Screenshot 2026-05-29 at 14 52 41" src="https://github.com/user-attachments/assets/5df8347c-9e65-4f4d-99c4-bda47444982a"/>

Now, it is time for you to present what you have done to the rest of the participants 🚀.

---

## Annexes

### Jupyter Lab interface

- Explore the **Tag Palette** in Jupyter Lab (click on the 2 wheels icon in right-top corner)

<img width="460" height="500" alt="palette_tag" src="https://github.com/user-attachments/assets/cd14ff01-88ee-4513-827e-c2cbffa3bb2b" />

### For the citations : Zotero and citation-manager

Zotero is a tool that can be used to collect and manage your citations whereas Citation-manager is a plugin for the JupyterLab interface which helps to insert the citation into your Jupyter notebook.

**What you need to do for Zotero:**

- **Install the Zotero app** on your computer : https://www.zotero.org/
- **Generate your API key** by visiting [https://www.zotero.org/settings/security](https://www.zotero.org/settings/security)

> **💡 Hint:** The API key is like a password for your Zotero library— it allows your code to access your references programmatically.

**What you need to do for citation-manager:**

- `pip install jupyterlab-citation-manager`
- or install it from JupyterLab store by clicking on the puzzle piece icon and select `Yes`. Then you can look in the search for **jupyterlab-citation-manager**.
  
<img width="700" height="524" alt="Screenshot 2026-10-13 at 14 45 09" src="https://github.com/user-attachments/assets/8b2cf982-3cc6-4f01-9fae-d4d69c4d7ff1" />

> [!WARNING]  
> The installation of the JupyterLab store does not work if you are using JupyterHub. Then you need, to use the command line with `pip`.

### Technical review pipeline

| Stage | What we do | Output |
|---|---|---|
| **1. Repository check** :writing_hand: | Confirm the GitHub repository is accessible, follows the JDH template and stays within size limits. | Repository validated |
| **2. Environment reconstruction** :gear: :writing_hand: | Collect all package versions, including undeclared imports found by scanning the notebook. Fix the Python version and check package compatibility. | Pinned `requirements.txt` - automatic check GitHub action Nbconvert |
| **3. Clean execution** :gear: | Run the notebook top to bottom in a fresh environment (Binder or Docker), never in my own environment. Keep partial outputs and error traces. | Execution log |
| **4. Output comparison**  :writing_hand: | Compare the re-executed outputs with the author's saved outputs, cell by cell with ReviewNB. | List of identical and different cells - Manual|
| **5. Resource check** :gear: :writing_hand: | Verify that all URLs, GitHub links and datasets exist and load. Flag hardcoded local paths and personal credentials, and encourage generic, project-level accounts instead of personal ones. | Link and data report  |
| **6. Reference check**  :writing_hand:  | Verify that every cited reference have mandatory Zotero fields  | Verified bibliography |
| **7. JDH compliance** :gear: :writing_hand: | Check tags, metadata and asset paths against the guidelines. | Compliance checklist |
| **8. Feedback to the author by email or on the Github issue**  :writing_hand:| Iterate until the notebook runs cleanly. | Reviewed, reproducible article |