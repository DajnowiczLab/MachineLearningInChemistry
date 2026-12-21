# Setting Up GitHub and Google Colab

All of the material for this course lives on GitHub, and we run it in Google Colab. This tutorial walks you through creating a GitHub account, opening the course notebooks in Colab, and saving your own work. Plan on about 20 minutes.

You do not need to install anything. Everything in this tutorial happens in your web browser.

By the end you will be able to:

- Sign in to GitHub and Google Colab
- Open any course notebook in Colab
- Load the course datasets inside a notebook
- Save your work to Google Drive and to your own GitHub repository

---

## 1. What Are Git, GitHub, and Colab?

**Git** is an open-source version control system. It tracks every change made to a set of files over time, so you can see what changed, when, and why, and go back to an earlier version if something breaks.

**GitHub** is a cloud-based platform built on top of Git. It hosts Git projects (called **repositories**, or "repos") and adds a web interface and collaboration features.

**Google Colab** is a free service that runs Jupyter notebooks on Google's computers. You write and run Python in your browser, and Colab supplies the processor, memory, and (when you need one) a GPU. Most of the Python packages we use are already installed.

In this course, GitHub is where the material is stored and Colab is where you run it.

---

## 2. Create Your GitHub Account

1. Go to [github.com](https://github.com) and click **Sign up**.
2. Enter your email address. Use your **@utoledo.edu** address: a school email is what qualifies you for the free student benefits in Section 3.
3. Choose a password and a username. Your username is public and appears in the address of everything you publish, so pick something professional that you would be comfortable putting on a resume (for example, `jsmith-chem` rather than `xX_gamer_Xx`).
4. Complete the verification puzzle and enter the code GitHub emails to you.
5. Choose the **Free** plan if you are asked to pick one. It has everything you need for this course.

**Recommended:** turn on two-factor authentication under **Settings → Password and authentication**. GitHub requires it for many accounts, and setting it up now avoids being locked out later.

---

## 3. Get the Free Student Benefits (Optional)

[GitHub Education](https://education.github.com/) gives verified students free access to developer tools.

1. Go to [education.github.com](https://education.github.com/) and sign in with your new account.
2. Apply for the student benefits and follow the prompts to verify that you are a student. Having your @utoledo.edu email on your account makes this faster.
3. Approval can take a few days. You do not need to wait for it to continue with this tutorial.

---

## 4. Sign In to Google Colab

Colab needs a Google account. Any Google account works, including a personal Gmail address.

1. Go to [colab.research.google.com](https://colab.research.google.com).
2. Click **Sign in** in the top right and sign in with your Google account.

The free version of Colab is all you need for this course. For your end of year project we will add pro accounts to train models and analyze data.

---

## 5. Open a Course Notebook in Colab

Course notebooks are the files ending in `.ipynb` in the `lectures/` and `tutorials/` folders. There are two ways to open one.

### Option A: From Colab

1. In Colab, choose **File → Open notebook**.
2. Click the **GitHub** tab.
3. Paste the course address into the search box and press **Enter**:
   ```
   https://github.com/DajnowiczLab/MachineLearningInChemistry
   ```
4. Pick the notebook you want from the list.

### Option B: From GitHub

Open the notebook on GitHub, then change the start of the address in your browser from `github.com` to `colab.research.google.com/github`. For example:

```
https://github.com/DajnowiczLab/MachineLearningInChemistry/blob/main/tutorials/example.ipynb
```

becomes

```
https://colab.research.google.com/github/DajnowiczLab/MachineLearningInChemistry/blob/main/tutorials/example.ipynb
```

Some notebooks also have an **Open in Colab** button at the top. Clicking it does the same thing.

Either way, you always get the latest version of the notebook, so there is nothing to update.

---

## 6. Save Your Own Copy First

A notebook opened from GitHub is a temporary view. You can run it and edit it, but **your changes are not saved** until you make your own copy.

Before you start working, choose **File → Save a copy in Drive**. Colab opens your copy in a new tab and stores it in a **Colab Notebooks** folder in your Google Drive. From then on your edits save automatically, and you can reopen the notebook from Drive at any time.

---

## 7. Load the Course Datasets

Opening a notebook gives you only that one file. To use the datasets in the `data/` folder, download the whole course repository into your Colab session. Downloading a repository is called **cloning**.

Run this in a code cell (the `!` tells Colab to run a terminal command rather than Python):

```python
!git clone https://github.com/DajnowiczLab/MachineLearningInChemistry.git
```

The course files are now in `/content/MachineLearningInChemistry`. Click the **folder icon** in the left sidebar to browse them. In your code, read a dataset with a path like this:

```python
import pandas as pd

data = pd.read_csv("/content/MachineLearningInChemistry/data/example.csv")
```

**Colab sessions are temporary.** When you close the tab or are idle for too long, Colab shuts the session down and deletes everything in `/content`, including the cloned repository and any files your code wrote there. Your notebook in Drive is safe, but you need to run the `git clone` cell again each time you start a new session. Each new clone picks up the latest course material.

If you already cloned in the current session and want the newest material without restarting, run:

```python
!git -C /content/MachineLearningInChemistry pull
```

---

## 8. Keep Files Between Sessions (Optional)

To keep results, figures, or trained models after a session ends, save them to Google Drive. Connect your Drive in a code cell:

```python
from google.colab import drive

drive.mount("/content/drive")
```

Approve the access request that pops up. Your Drive now appears at `/content/drive/MyDrive`, and anything you write there stays after the session ends.

---

## 9. Save Your Work to Your Own GitHub Repository

Keeping your coursework on GitHub gives you a full history of your changes and a portfolio you can show to others.

### Step 1: Create a repository

1. On GitHub, click the **+** in the top right, then **New repository**.
2. Give it a name (for example, `ml-chem-coursework_{last_name}`).
3. Choose **Private** if the repository will hold graded work.
4. Tick **Add a README file**, then click **Create repository**.
5. Add me (bouye91) as a viewer to your repo.

### Step 2: Save a notebook to it

1. In Colab, with your notebook open, choose **File → Save a copy in GitHub**.
2. The first time, a window asks you to sign in to GitHub and authorize Colab. Approve it. To save to a private repository, also tick **Include private repos** on the GitHub tab of **File → Open notebook**.
3. Pick your repository and branch (`main`).
4. Write a short commit message that says what changed (for example, "Finish linear regression exercise"), then click **OK**.

Each save creates a **commit**: a snapshot of the notebook that you can go back to later. Write commit messages in the imperative mood ("Add", "Fix", "Finish") and keep them short.

---

## 10. Using a GPU (When a Tutorial Asks for One)

Some later tutorials train models that run much faster on a GPU.

1. Choose **Runtime → Change runtime type**.
2. Under **Hardware accelerator**, pick a GPU and click **Save**.

Changing the runtime type restarts the session, so do it before you run anything and then re-run your cells from the top. Free GPU time is limited, so switch back to the standard runtime when you do not need it.

---

## 11. Troubleshooting

| Problem | What to do |
| --- | --- |
| My edits disappeared | You were working in the temporary view. Use **File → Save a copy in Drive** before editing (Section 6) |
| `No such file or directory` when reading data | The session restarted and the cloned repository is gone. Run the `git clone` cell again (Section 7) |
| `destination path ... already exists` when cloning | The repository is already cloned in this session. Use the `git pull` command in Section 7 instead |
| Colab cannot find the course repository | Check the address for typos. If it is correct, contact the instructor |
| `git clone` asks for a username or password | Contact the instructor: your account may not have access to the repository |
| Colab says the session crashed or ran out of memory | Choose **Runtime → Restart session**, then re-run your cells from the top |
| No GPU is available | Free GPU time is limited. Try again later, or run without a GPU |
| Did not receive the GitHub verification email | Check your spam folder, then use **Resend** on the GitHub sign-up page |

**Do not hesitate to ask the instructor for assistance.**

Further reading: [Colab's welcome notebook](https://colab.research.google.com/notebooks/intro.ipynb), [Colab FAQ](https://research.google.com/colaboratory/faq.html), and [GitHub's getting started docs](https://docs.github.com/en/get-started).
