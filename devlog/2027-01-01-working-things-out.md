[← Development log](DEVLOG.md)

# Working things out

## 1 January 2027 ##

During my retrospective, I had overlooked a project that was particularly relevant to the development of Yapp.

I had previously developed a way of using Codex to help me search and apply for NHS jobs. At some point, I decided I wanted to share this with a colleague.

I wanted them to benefit from what I had already learnt without having to go through the process of developing the workflow themselves.

With the help of Codex, I consolidated everything into two Markdown files.

- `NHS-APPLICATION-PILOT-START.md`
- `NHS-APPLICATION-GUIDE.md`

The intention was that somebody could attach these files to a new conversation in Codex and ask it to set up the project for them.

Codex would create the necessary files and folders, establish their professional experience and preferences through a guided conversation, and use that information to help them find vacancies, prepare applications and practise for interviews.

Looking back through the project, I was surprised by how much of what I wanted Yapp to do I had already described.

I had even written 18 acceptance test scenarios covering how the workflow should behave in different circumstances.

This was my first attempt at sharing something I had developed for myself with somebody else.

### What I want to build

For now, what I want to do is relatively straightforward to explain.

I want to turn the workflow I tried to share with my colleague into an application that can be downloaded onto a phone.

I want to be able to use it on both iOS and Android and, for simplicity, I'd like to use my existing ChatGPT account to provide the AI functionality.

During the conversation, Codex asked me how I wanted to approach development.

I selected:

> Build it together, one working feature at a time.

Shortly afterwards, I found myself asking:

> What are you doing?

By this point, Codex had selected a development framework, created a project, installed dependencies, written some of the application logic and produced an illustration of the London skyline.

It had also written and successfully run six tests.

I hadn't written a single line of code.

I asked it to delete everything it had created.

### Establishing how I want to work with Codex

In my previous entry, I wrote about cognitive debt and the circumstances that had led me to start Yapp again.

I had almost immediately found myself in a similar position.

This made me realise that I needed to give considerably more thought to how I intended to use Codex throughout the development of Yapp.

There will be occasions when I want Codex to build something for me. There will also be occasions when I want to discuss an idea, understand how something works or attempt to solve a problem myself.

I decided to introduce an `AGENTS.md` file to the repository.

This allows me to provide Codex with instructions specific to the project.

Two of those instructions are:

> Default to discussion, discovery, education and guidance.

> Do not create, modify, move or delete files, install dependencies, initialise projects or implement functionality without my explicit instruction.

### Keeping things simple

When I asked Codex how to create the `AGENTS.md` file, it suggested creating the file in PowerShell and subsequently opening it in VS Code.

I asked whether I could simply use:

```powershell
code AGENTS.md
```

I could.

However, when VS Code opened, I couldn't see the rest of my project.

I then asked whether I could open the project folder and create the file at the same time.

```powershell
code . AGENTS.md
```

I could do that too.

So why hadn't it suggested that in the first place?

I found myself asking similar questions on several occasions throughout the conversation. I subsequently added another instruction to `AGENTS.md`.

> Default to the simplest approach that fully achieves the objective. Apply this to solutions, instructions, explanations, code and documentation. Minimise unnecessary steps, commands and complexity. I will ask if I need further detail.

### Continuing to learn Git

I also decided to move the development log index into the `devlog` directory.

When I ran `git status`, Git reported that I had deleted `DEVLOG.md` and identified `devlog/DEVLOG.md` as an untracked file.

After staging my changes, Git reported:

```text
renamed:    DEVLOG.md -> devlog/DEVLOG.md
```

I learnt that Git can recognise that a file has been moved by comparing its contents with those of a newly added file.

I then ran:

```bash
git diff
```

Nothing appeared.

I tried:

```bash
git diff --status
```

This returned an error.

Interestingly, in my previous development log entry, I had already described what `git diff` does.

> Review changes I hadn't staged.

I had just staged all my changes.

What I needed to use was:

```bash
git diff --staged
```

I'm beginning to develop a better understanding of the relationship between the working directory, the staging area and the repository.

Moving the development log also broke three Markdown links, which gave me an opportunity to understand how relative file paths work and correct them myself.

### Creating a Codex skill

Having established that I wanted to take greater responsibility for developing Yapp myself, I identified something I was quite happy for Codex to do for me.

Write my development log.

I intend to use this log as a personal journal. One of the reasons I've decided to make it public is that doing so forces me to take it more seriously.

Given how much of my learning takes place through conversations with Codex, it makes sense to use those conversations to help document the process.

I wanted a consistent way of capturing what I had done, what I had learnt and what I was still struggling to understand. I also wanted to avoid repeatedly documenting things I had already covered.

Codex suggested creating a skill.

The initial proposal involved six files, including editorial guidelines, acceptance tests and two Python scripts.

I questioned whether this was unnecessarily complicated.

The version I eventually created consists of two files.

```text
.agents/
└── skills/
    └── yapp-devlog/
        ├── SKILL.md
        └── openai.yaml
```

The Markdown file contains the instructions for writing the entry, and the YAML file contains the configuration for the skill.

I can invoke it using:

```text
$yapp-devlog
```

This is the first entry I've asked it to draft.

The first time I used the skill, it presented the draft in the conversation. I wanted to be able to open the entry in VS Code and edit it myself, so I changed the instructions to create the Markdown file and update the index.

I'll review each entry myself, make any necessary changes and decide when I'm happy to publish it.

### What I've learnt

I'm beginning to appreciate that learning how to use AI effectively is going to be a significant part of learning how to develop software.

I'm also finding that I need to question the solutions I'm presented with, even when they appear to work.

On several occasions, simply asking whether something was necessary resulted in a considerably simpler solution.

### Where I go from here

My next step is to set up my development environment.

Codex has suggested React Native, Expo and TypeScript. I don't yet understand enough about any of them to decide whether they're appropriate for what I want to build.

I want to understand what each of these technologies does, how they work together, what alternatives exist and what I need to develop and test an application on both iOS and Android.