<h1 align="center">
<picture>
<source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.webp">
<img src=".github/assets/banner.webp" width="100%" alt="AgentWorks: a flexible software workflow that shapes itself around what your project actually needs. Animated banner: the AgentWorks wordmark sits at the center of two orbits. The stages that always run (Workspace Scan, Requirements Analysis, Delivery Planning, Implementation, Build and Verify) are fixed dots whose labels stay small and faint until a satellite reaches the dot, then grow; the stages that run only when needed grow in from small seeds as the satellite passes, then settle back.">
</picture>
</h1>

<p align="center"><b>Business Analyst, Project Manager, Architect, Developer, Tester: one agent, every role.</b></p>

<h2 align="center">Get started</h2>

AgentWorks is a `.kiro/` folder of steering and rule files. You copy it into your project; this repository is only where you get it from.

<picture>
<source media="(prefers-color-scheme: dark)" srcset=".github/assets/get-started-dark.webp">
<img src=".github/assets/get-started.webp" width="100%" alt="Three steps, with dotted arrows that flow from one to the next. 1, clone this repository: the agentworks folder holds .github/, .kiro/ and README.md and is cloned outside your project; an orange warning under it says not to open this folder in Kiro, and to open your project instead. 2, copy its .kiro/ folder into your project: either an existing project, which keeps its own files such as src/, or a new, empty folder. 3, open your project in Kiro: you type what you want built in the chat, and the workflow starts with a Workspace Scan.">
</picture>

1. Clone this repository into a folder outside your project.

   ```sh
   git clone https://github.com/the-khiem7/agentworks.git
   ```

2. Copy its `.kiro/` folder into the root of your project, new and empty or existing. Files your project already has under `.kiro/` stay where they are.

   macOS or Linux:

   ```sh
   cp -R agentworks/.kiro/. /path/to/your-project/.kiro/
   ```

   Windows PowerShell:

   ```powershell
   New-Item -ItemType Directory -Force C:\path\to\your-project\.kiro | Out-Null
   Copy-Item -Recurse -Force agentworks\.kiro\* C:\path\to\your-project\.kiro\
   ```

3. Open your project folder in Kiro and ask for what you want built, in the chat. AgentWorks shows its greeting once, then starts with a Workspace Scan.

> [!WARNING]
> Open your project in Kiro, not the cloned `agentworks` folder: the workflow would treat this repository as your project.

> [!NOTE]
> If your project's `.kiro/steering/` already holds another workflow that claims precedence over Kiro's built-in workflows, remove it before you start. Two such workflows give the agent conflicting instructions.

<h2 align="center">Add the <a href="https://github.com/the-khiem7/AWSketch"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/awsketch-logo-dark.webp"><img src=".github/assets/awsketch-logo.webp" height="20" alt="awsketch"></picture></a> skill</h2>

[awsketch](https://github.com/the-khiem7/AWSketch) is an agent skill that draws an AWS architecture diagram as an interactive HTML page. With awsketch in your project, AgentWorks draws every AWS architecture diagram with it, such as the deployment architecture in Infrastructure Design.

<picture>
<source media="(prefers-color-scheme: dark)" srcset=".github/assets/skills-dark.webp">
<img src=".github/assets/skills.webp" width="100%" alt="The awsketch install command in a terminal opened in your project: npx skills add the-khiem7/AWSketch -a kiro-cli -s awsketch -y. Animated: a satellite runs from the terminal into your project, where the awsketch/ folder lights up under .kiro/skills/, beside the agentworks/ and steering/ folders that came from AgentWorks, and skills-lock.json, the install record, lights up at the project root. In Kiro, which loads every skill in .kiro/skills/, an AWS architecture diagram is drawn by awsketch as an interactive HTML page, and every other diagram is drawn in text, as before. Without awsketch, every diagram is drawn in text.">
</picture>

- To install: Node.js 22.20 or later.
- To run: uv and a browser.

Run this in the root folder of your project, after step 2 of Get started:

```sh
npx skills add the-khiem7/AWSketch -a kiro-cli -s awsketch -y
```

> [!NOTE]
> Run the command in your project, not in the cloned `agentworks` folder, or `npx skills update` in your project will not find the skill.

<details>
<summary>What the command does</summary>

- Installs the skill for this project only, into `.kiro/skills/awsketch/`.
- Records the install in `skills-lock.json` at the project root.
- Leaves the AgentWorks files under `.kiro/` as they are.
- Do not add `-g`: it installs the skill for every project on your machine instead.
- To update the skill later, run `npx skills update` in the same folder.
- A skill runs with the agent's permissions, so read it before you use it.

</details>

<h2 align="center">What it is</h2>
<p align="center"><b>AgentWorks makes Kiro's agent work through a software request the way a delivery team does, instead of going straight to code.
</b></p>

<picture>
<source media="(prefers-color-scheme: dark)" srcset=".github/assets/what-dark.webp">
<img src=".github/assets/what.webp" width="100%" alt="Your request does not go straight to code. Animated: a satellite travels from your request to the code, lighting each step it reaches and dropping its result into agentworks-docs/. The path of steps is Scan, Ask, Specify, Plan, Design, Implement, Build and test, with your approval after each step from Specify on, before it reaches code. Every step writes into agentworks-docs/, where every request and answer is written down in your project.">
</picture>

<h2 align="center">How it works</h2>

- The workflow runs in two phases, Define and Deliver, each a series of stages.
- Five stages always run. The agent picks the others from what you asked for, the code that already exists, the size and complexity of the change, and its risk.
- In the pictures, solid blocks are the stages that always run; pale blocks grow up when a stage is needed.

<picture>
<source media="(prefers-color-scheme: dark)" srcset=".github/assets/phase-define-dark.webp">
<img src=".github/assets/phase-define.webp" width="100%" alt="The Define phase as an isometric road with seven blocks: Workspace Scan, Codebase Analysis, Requirements Analysis, User Stories, Delivery Planning, Solution Design and Work Breakdown. Workspace Scan, Requirements Analysis and Delivery Planning are solid blocks that always run; the other four are pale blocks that grow up as a satellite travels the road and reaches them.">
</picture>

### Define: what to build and why

- **Workspace Scan**, always. Looks for earlier AgentWorks work to resume, and decides whether the workspace already has code.
- **Codebase Analysis**, when the workspace has code and no earlier analysis of it exists.
- **Requirements Analysis**, always, at a level of detail that follows how clear and complex the request is.
- **User Stories**, when the change touches users: user-facing features, several kinds of users, or business rules that need acceptance criteria.
- **Delivery Planning**, always. Shows you which stages will run or be skipped, with the reason for each; you can override it before you approve.
- **Solution Design**, when new components or services, their methods or business rules have to be defined.
- **Work Breakdown**, when the system has to be split into several units of work.

<picture>
<source media="(prefers-color-scheme: dark)" srcset=".github/assets/phase-deliver-dark.webp">
<img src=".github/assets/phase-deliver.webp" width="100%" alt="The Deliver phase as an isometric loop that repeats for each unit of work: Functional Design, Non-Functional Requirements, Non-Functional Requirements Design and Infrastructure Design are pale blocks that grow up when needed, and Implementation is a solid block. A satellite goes round the loop twice, then leaves it for Build and Verify, a solid block.">
</picture>

### Deliver: how to build it, one unit at a time

The first five stages repeat for each unit of work. Build and Verify runs once, after every unit is done.

- **Functional Design**, when the unit brings new data models, complex business logic or business rules that need detailed design.
- **Non-Functional Requirements**, when performance, security or scalability need attention, or a tech stack has to be chosen.
- **Non-Functional Requirements Design**, when Non-Functional Requirements ran and its patterns have to be built into the design.
- **Infrastructure Design**, when infrastructure services, a deployment architecture or cloud resources have to be specified.
- **Implementation**, always: a plan with checkboxes for your approval, then the code.
- **Build and Verify**, always: build instructions and test instructions for the project.

<h2 align="center">
<picture>
<source media="(prefers-color-scheme: dark)" srcset=".github/assets/practices-dark.webp">
<img src=".github/assets/practices.webp" width="100%" alt="Works like a BA and a PM. Analyst and project manager practices, written into the stages of the workflow. Beside the title, sixteen practice icons sit on one orbit around a center dot; a satellite travels the orbit and each icon grows a little as it passes.">
</picture>
</h2>

- Each practice is part of a stage's instructions: the agent applies it whenever that stage runs, and leaves a file you can review in `agentworks-docs/`.
- Practices are listed under the stage that applies them; How it works above says when each stage runs.

#### Requirements Analysis

- <img src=".github/assets/icons/icon-requirements.webp" width="20" height="20" alt=""> **Functional and non-functional requirements**: `requirements.md`, opening with an intent check of your request, at one of three levels of detail: Lean, Balanced or Thorough.

#### User Stories

- <img src=".github/assets/icons/icon-personas.webp" width="20" height="20" alt=""> **User personas**: Roles, traits and goals of the people who use the system in `personas.md`, each linked to its stories.
- <img src=".github/assets/icons/icon-stories.webp" width="20" height="20" alt=""> **User stories and INVEST**: `stories.md`, checked against Independent, Negotiable, Valuable, Estimable, Small and Testable.
- <img src=".github/assets/icons/icon-traceability.webp" width="20" height="20" alt=""> **Traceability and acceptance criteria**: Acceptance criteria on every user story, and story traceability in each implementation plan.

#### Delivery Planning

- <img src=".github/assets/icons/icon-impact.webp" width="20" height="20" alt=""> **Scope, impact and risk analysis**: The impact on users, structure, data model, APIs and non-functional qualities, with a risk rating from Low to Critical.
- <img src=".github/assets/icons/icon-plan.webp" width="20" height="20" alt=""> **Execution plan and estimate**: `execution-plan.md`: every stage run or skipped with its rationale, a diagram, an estimated timeline and the success criteria.

#### Work Breakdown

- <img src=".github/assets/icons/icon-breakdown.webp" width="20" height="20" alt=""> **Work breakdown and story map**: The units of work, their dependencies, and which stories each unit delivers.

#### Functional Design

- <img src=".github/assets/icons/icon-domain.webp" width="20" height="20" alt=""> **Domain model and business rules**: Domain entities, business rules and business logic for each unit, before any technology is chosen.

#### Non-Functional Requirements

- <img src=".github/assets/icons/icon-nfr.webp" width="20" height="20" alt=""> **Non-functional requirements by category**: Scalability, performance, availability, security, reliability, maintainability and usability, plus the choice of tech stack.

#### Build and Verify

- <img src=".github/assets/icons/icon-testing.webp" width="20" height="20" alt=""> **Test strategy**: Build instructions plus instructions for each kind of test the project needs: unit, integration, performance, end-to-end, contract or security.

#### Every stage

- <img src=".github/assets/icons/icon-elicitation.webp" width="20" height="20" alt=""> **Requirements elicitation**: Multiple-choice clarifying questions you answer with a letter; the agent checks your answers for contradictions and asks follow-ups until they are resolved.
- <img src=".github/assets/icons/icon-approval.webp" width="20" height="20" alt=""> **Approval gates and audit trail**: Each stage after the Workspace Scan waits for your approval; every request and reply goes into `audit.md` with a timestamp, and `state.md` lets a session resume where it stopped.
- <img src=".github/assets/icons/icon-change.webp" width="20" height="20" alt=""> **Change requests mid-flow**: Add, skip or restart a stage, change its level of detail, pause, or change units of work; the agent explains what has to be redone and logs the revision.
- <img src=".github/assets/icons/icon-right-size.webp" width="20" height="20" alt=""> **Right-sized detail**: A stage runs with all of its documents or is skipped, and their depth follows the request's clarity, complexity, scope and risk.

#### Optional, when you turn them on

- <img src=".github/assets/icons/icon-security.webp" width="20" height="20" alt=""> **Security rules**: SEC-01 to SEC-15, such as encryption, logging, input validation and access control; when on, a stage with an unresolved finding can only be revised.
- <img src=".github/assets/icons/icon-property.webp" width="20" height="20" alt=""> **Property-based testing**: PROPTEST rules for tests that hunt for a counterexample with generated inputs, enforced fully, only for pure functions and serialization round-trips, or not at all.
