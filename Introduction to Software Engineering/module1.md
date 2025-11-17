# Meet the Experts (Notes)

- Course includes insights from experts in various Software Engineering roles.

## Experts
- **Kadesha** — Developer advocate at GitHub.
- **Liseidy Bueno** — Software Engineer at Blend (Blend Labs).
- **Tommy Young** — Software engineer at Google; Uber Technical Lead for publisher video ads.
- **Diane Panagiotopoulos** — Research and development engineer at Bandwidth.
- **Zubin Pratap** — Software engineer and developer advocate at a Web3 startup.
- **Daniel Rudnitski** — Full stack software engineer at IBM.
- **James Reeve** — Full stack software engineer at IBM.
- **Rupinder** — Chief Solutions Architect at Skillup Technologies.
- **Upkar Lidder** — Developer advocate at IBM.
- **Yann Stoneham** — Solution architect at Smartronics.

## Role Descriptions (Key Points)
- **Developer Advocate (GitHub)**:
  - Enables developers to be successful with a product.
  - Creates content: blog posts, workshops, conference talks.
  - Showcases open-source developers.
  - Communicates technical concepts in digestible ways.
  - Background: software engineer (front end), using Git, Docker, GraphQL, React, JavaScript, Node.js.

- **Junior Software Engineer (Blend)**:
  - Creates new features, fixes bugs, and addresses customer concerns.

- **Software Engineer / Technical Lead (Google)**:
  - Works on tools for large video publishers (e.g., ESPN, Disney).
  - Focus on monetization, distribution, targeting, reporting, analytics.
  - Background includes Google, startup experience, 15+ years as corporate lawyer/executive, self-taught coder.

- **Developer Advocate (Web3 startup)**:
  - Writes code and produces educational content.
  - Helps onboard developers to Web3 and related technologies.
  - Connects product teams with developer ecosystems through code, content, education, and community.
 
--------

# ▣ 1. What Is Software Engineering? (Notes)

## Definition
- Software Engineering = application of scientific principles to design and create software.
- Uses a systematic approach to collect/analyze business requirements and design, build, test software to satisfy them.

## Historical Context
- Late 1950s: discipline undefined.
- 1960s: became a formal engineering field; movement from ad hoc programming to standardized methods.

## Software Crisis (mid-1960s to mid-1980s)
- Caused by lack of formal processes.
- Symptoms: over budget, behind schedule, unmanageable/buggy code.
- Small-system solutions failed to scale to large, complex projects.
- New technologies outpaced completed software → required refactoring or redesign.

## Improvements
- Engineering principles applied consistently reduced these issues.
- Wider availability of computing resources.
- Standardized development methodologies enabled scalable solutions.
- Growth of CASE (Computer-Aided Software Engineering) tools (mid-1980s):
  - Business analysis/modeling  
  - Development tools (debugging)  
  - Verification/validation  
  - Configuration management  
  - Metrics/measurement  
  - Project management  

## Software Engineer vs Software Developer
- Used interchangeably, but differences exist:
  - Software engineer = broader knowledge, systematic big-picture approach.
  - Developer = narrower scope, more creative approach.
  - Engineers build entire systems; developers implement specific functionality.
  - Engineers work on larger-scale projects and focus on overall structure.

## Responsibilities of a Software Engineer
- Designing, building, maintaining software systems.
- Writing/testing code.
- Consulting with clients, vendors, security specialists, and team members.

## SDLC
- Modern development guided by SDLC (Software Development Lifecycle).
- SDLC identifies steps to develop high-quality software.
- Later sections cover SDLC phases, traits of high-quality software, and common roles.

## Key Takeaways
- Software engineering = systematic approach to software design and development.
- Responsibilities include system design, building, maintenance, coding, testing, stakeholder consultation.
- Engineers build systems; developers implement functionalities.

-------


# ▣ 2. Insiders' Viewpoint: What Is Software Engineering? (Notes)

## What Software Engineering Is
- Process of using programming languages and engineering principles to build products (web, mobile, desktop apps, OS, networking systems).
- Integral to modern society; technology enables most essential tasks.
- Very broad field with roles: front end, back end, security, mobile, test, full stack, DevOps, cloud, data, machine learning.

## Expert Perspectives on Definition
- Building and improving software from design/architecture to UI to bug fixing.
- Viewed as a creative process: designing, envisioning, implementing, supporting, and maintaining software through its full lifecycle.
- Not only writing code—includes thinking before coding, implementing, launching, maintaining, evolving.

## Engineer vs Developer (Opinions)
- Some see terms as similar; others see differences.
- Engineering = broader, full lifecycle; development = subset focused on writing code.
- Developers often get tasks to implement modules; engineers think long before coding and continue long after deployment.
- Some believe distinctions are mostly semantics and gatekeeping; roles vary by company.
- Tools and technologies are the same regardless of title.
- Another viewpoint:
  - Engineers responsible for system design, architecture, and data flow.
  - Developers focus more on building apps/features.

## Regional and Contextual Differences
- In Canada, “software engineer” implies formal engineering education, ethics courses, and regulated standards; differs from “software developer.”
- Titles matter in immigration contexts but used interchangeably in job descriptions.

## Summary
- Terms often overlap but engineering usually implies broader scope, longer time horizon, and more responsibilities across the software lifecycle.


-------


# ▣ 3. Introduction to the SDLC (Notes)

## Definition
- SDLC = systematic process to develop high-quality software within predictable time and budget.
- Goal: produce software that meets a client’s business requirements.
- Defines phases with their own processes and deliverables.
- Cycle of planning, design, development; can be iterative.
- Minimizes risks and costs.

## History
- Began mid-1960s as software grew more complex.
- Provided a more detailed, deliberate approach for large corporations and complex business systems.
- Initially used the **waterfall method**: linear stages.
- Evolved into more iterative methods to handle changing requirements.

## Advantages
- Provides a defined process instead of ad hoc development → improved efficiency, reduced risks.
- Discrete, well-defined phases tell team members what to work on and when.
- Improves communication among customers, stakeholders, and development teams.
- Helps stakeholders understand where they fit in the process.
- Cross-domain teams know when tasks are complete and when to move to next phase.
- Allows iteration—cycle can return to incorporate additional requirements.
- Encourages early problem solving (addressed in design instead of during coding).
- Clearly defined roles reduce conflict and overlap.

## Key Takeaways
- SDLC = systematic approach developed due to increasing software complexity.
- Advantages include: roadmap, reduced risk, efficient communication, defined responsibilities, and iterative adaptability.


----------

# ▣ 4. Phases of the SDLC (Notes)

## Overview
- Six phases: **planning, design, development, testing, deployment, maintenance**.
- Each phase is discrete; original SDLC used linear waterfall but later adapted for iteration.
- Organizations may rename phases or adjust the number of stages.

## 1. Planning
- Requirements gathered, analyzed, documented, prioritized.
- Considerations: users, purpose, data inputs/outputs, legal/regulatory compliance, risk, QA needs, resource allocation, scheduling.
- Estimate labor/material costs vs timelines.
- Identify project teams and propose roles.
- Prototyping used when stakeholders struggle to define requirements.
- Prototype = small-scale replica to gather feedback and clarify requirements.
- Requirements are compiled into the **SRS (Software Requirements Specification)**, which must be approved by all stakeholders.

## 2. Design
- Requirements from SRS used to develop the software architecture.
- Team collaborates to design architecture; reviewed by stakeholders.
- Prototypes may be created.
- Output: **design document**, used by developers in next phase.

## 3. Development
- Also called **building** or **implementation**.
- Coding starts after design document is complete.
- Planners assign coding tasks.
- Requires programming languages, tools, software stacks, and adherence to internal standards.

## 4. Testing
- Begins after coding is complete; some projects have dedicated testing teams.
- Code tested for stability, security, and alignment with SRS requirements.
- Testing may be manual, automated, or hybrid.
- Bugs reported, tracked, fixed, and retested.
- Common testing levels: **unit**, **integration**, **system**, **acceptance**.

## 5. Deployment
- Application released to production and made available to users.
- Often staged: released first to **UAT** (User Acceptance Testing), then to production upon customer approval.
- Applies to websites, mobile app stores, or corporate distribution servers.

## 6. Maintenance
- Begins after deployment.
- Identifies remaining bugs, UI issues, and missing requirements.
- Code enhancements proposed.
- High-priority fixes addressed immediately; other fixes may feed into future releases.
- Cycle may start again.

## Key Takeaways
- SDLC has six structured phases.
- Planning → SRS; Design → design document; Development → coding; Testing → issue resolution; Deployment → production release; Maintenance → feedback, fixes, enhancements.



--------








