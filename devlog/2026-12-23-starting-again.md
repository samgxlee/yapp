[← Development log](../DEVLOG.md)

# Starting again

## 23 December 2026 ##

Over the last few months, I've been using Codex to experiment with different ideas and explore what I could build without knowing how to write software.

One of those ideas was to turn the way I search and apply for jobs into my own personal recruitment consultant.

What started as a relatively simple idea developed into multiple projects, prototypes and experiments. I was producing a considerable amount of work, but I was beginning to realise that I didn't necessarily understand how any of it worked.

During a conversation with Codex, I was introduced to a term that described what I was experiencing.

**Cognitive debt.**

I had accumulated more work than I could reasonably understand, explain or maintain. Even navigating my own development environment had become difficult.

Before continuing with development, I decided to conduct a retrospective.

I wanted to understand what I had built, how the different projects related to one another, what I had learnt and what was worth carrying forward.

I also wanted to use the process of consolidating my work as an opportunity to learn how to use Git and GitHub properly.

### Consolidating my work

By this point, I had accumulated 24 repositories on GitHub. Some were associated with projects I was still interested in developing, others were experiments I had abandoned, and several were different iterations of the same idea.

There were also unresolved issues, open pull requests, unmerged branches and local copies of projects that didn't necessarily reflect what was on GitHub.

With the help of Codex, I reviewed the repositories and their corresponding folders on my Mac to establish what each contained and whether I still needed it.

Six projects were associated with the development of what I'm now calling Yapp.

- Career Companion
- Yasz
- Yasz Product Definition
- Career Companion App
- Yapp public prototype
- Yapp website and application

I wanted to preserve the history of these projects because, although I had decided to start again, a considerable amount of thinking and experimentation had gone into them.

Using the available Git history, previous conversations, documentation, screenshots and backups, Codex helped me reconstruct a development timeline for each project.

As part of the consolidation, we:

- Recovered previously unpublished work, including 192 Yapp commits.
- Reviewed and retired redundant development branches.
- Closed 20 discontinued issues and an unmerged pull request.
- Archived three historical repositories.
- Preserved earlier implementations and experiments for future reference.
- Reorganised my local project folders and checked that they corresponded with their GitHub repositories.

I also reviewed the rest of my GitHub account and identified which repositories I wanted to keep, archive or remove.

One of the more interesting things I discovered during this process was that preserving everything could itself contribute to the problem I was trying to solve. There was a considerable difference between having access to previous work and being able to make sense of it.

### Starting Yapp again

I decided to give Yapp a slightly different purpose.

I still want to build my own personal recruitment consultant, but I'm also going to use the project to teach myself how to develop software.

I started again with a clean public repository containing two files.

```text
yapp/
├── .gitignore
└── README.md
```

I wrote a new README explaining what I was trying to achieve and why I had decided to start again.

I also created a separate repository for my GitHub profile and updated it to reflect where I am in my development.

I wanted my profile to be an accurate representation of what I'm doing, particularly given how much of my previous work had been produced with AI assistance.

### Learning to use Git and GitHub

Up until this point, I had largely relied on Codex to manage Git and GitHub for me.

I decided to start performing some of these tasks myself, using Codex to explain what I needed to do and why.

I practised:

- Navigating directories using the terminal.
- Creating and cloning a GitHub repository.
- Writing and formatting documentation using Markdown.
- Checking the status of a repository.
- Reviewing changes to files.
- Staging, committing and pushing changes.
- Working with two independent local repositories.
- Checking that my local changes had been published successfully.

These are some of the commands I used.

| Command | What I used it for |
|---|---|
| `cd` | Navigate between directories. |
| `git clone` | Create a local copy of a remote repository. |
| `git status` | Check the current state of my repository. |
| `git diff` | Review changes I hadn't staged. |
| `git add` | Select changes to include in my next commit. |
| `git commit` | Record a snapshot of my staged changes locally. |
| `git push` | Publish my local commits to GitHub. |

### Things I got wrong

When I first tried to update the Yapp README, I entered:

```bash
git add. readme
```

Git returned an error because I hadn't included a space between `add` and the full stop.

I subsequently tried to stage the file using `git add readme.md`, followed by:

```bash
git commit -m "Update to readme.md"
git push
```

Git told me that there were no changes added to the commit and that everything was up to date.

I found this confusing because I knew I had made changes to the README.

This was when I started to understand the distinction between saving a file, staging a change, committing it and pushing it to GitHub.

Later, while updating my GitHub profile, I ran:

```bash
git commit -a
```

This opened a text editor called Vim. I had no idea what had happened, how to use it or how to close it.

I ended up asking Codex how to get out.

I eventually managed to commit and push the changes to my profile successfully and verified that the local and remote versions matched.

### What I've learnt

One of the first things I needed to understand was the difference between the tools I was using.

I had been using Git, GitHub, the terminal and VS Code without fully appreciating the relationship between them.

I now have a better understanding of how they work together.

- **Git** manages the version history of my projects.
- **GitHub** hosts repositories and provides tools for managing and collaborating on projects.
- **The terminal** allows me to interact with my computer through commands.
- **VS Code** is an editor that also allows me to interact with Git through a graphical interface.
- **Markdown** allows me to write formatted documentation using plain text.

I've also started to understand how branches, commits, pull requests, issues and tags can be used to manage the development of a project over time.

Perhaps the most important thing I've learnt is how easy it is to follow instructions successfully without understanding what you've actually done.

This was happening when I was using Codex to develop software, and I noticed it happening again when I started learning Git commands.

Being able to enter a command and get the desired result doesn't necessarily mean I could explain why it worked, recognise when something went wrong or resolve the problem independently.

### What I still want to understand

- How Git tracks changes to files.
- How the staging area works.
- When and why I should create branches.
- How to resolve merge conflicts.
- How to use the terminal more confidently.
- How to integrate Git, GitHub and VS Code into my development workflow.
- How to manage a software development project as it grows.

### Where I go from here

I'm currently working through freeCodeCamp's full-stack development curriculum and intend to apply what I learn to Yapp as I go.

I want to continue using Codex, particularly when I encounter something I don't understand, but I also want to take greater responsibility for writing the code, managing the project and understanding the decisions I make.

During one of my conversations with Codex, I described what I was trying to do.

> Instead of trying to learn and then do, I'm doing to learn.

That's the approach I want to take with Yapp.

I'm also going to use this development log to document what I've attempted, what I've learnt, what I've found difficult and what I still don't understand.

Hopefully, as the project develops, I'll be able to look back at these entries and see how my understanding of software development has changed alongside the software itself.


[def]: ../DEVLOG.md