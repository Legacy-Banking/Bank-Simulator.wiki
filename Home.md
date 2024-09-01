## Table of Contents

1. [About the Project](#about-the-project)
2. [Team Members](#team-members)
3. [Coding Practices](#coding-practices)
4. [Tools and Technologies](#tools-and-technologies)
5. [Decision Making](#decision-making)
6. [Development Workflow](#development-workflow)
7. [Branching Strategy](#branching-strategy)

---

## About the Project

### Project Description

The Banking Simulator is a web application designed to help seniors learn how to use an online banking system. The application provides a safe and user-friendly environment to practice essential banking tasks such as paying bills, transferring funds, logging in and signing up, and managing multiple accounts like personal, business, and savings. Our aim is to empower users by enhancing their digital literacy and boosting their confidence in using online banking services. By simulating a real-world online banking experience, we enable users to practice and master these tasks at their own pace.

### Project Features

The Banking Simulator offers a comprehensive set of features designed to simulate real-world banking scenarios:

- **Account Management**
  - Open a bank account with a client name and password.
  - Manage multiple bank accounts (personal, business, savings).
  - View unique BSB and account numbers for each account.

- **User Interface**
  - Simple and modern design for easy navigation.
  - Mobile-friendly UI for accessibility on various devices.

- **Transaction Capabilities**
  - View recent transactions.
  - Transfer funds between accounts.
  - Pay anyone using transfer methods.
  - Use BPAY for bill payments.
  - Receive notifications for upcoming bills.

- **Additional Features**
  - Schedule payments and manage recurring transactions.
  - Download PDF statements for record-keeping.
  - Admin system for managing accounts and transactions, including:
    - Creating and uploading bills.
    - Adding extra funds to accounts.
    - Editing default transactions.
    - Deleting and creating accounts.

### Goals and Objectives

- **Goal 1**: Develop an intuitive user interface that closely mimics real-world online banking systems, making it easier for users to navigate and learn.

- **Goal 2**: Create interactive tutorials that cover essential banking tasks, such as bill payments and fund transfers, to guide users through the learning process.

- **Goal 3**: Implement a secure and accessible system that accommodates users with varying levels of technical expertise, ensuring that everyone can benefit from the application.

### Roadmap

Here's a phased approach to our project timeline:

- **Phase 1: Research and Gather User Requirements**  
  - Duration: **Week 1 - Week 3**
  - Activities: Conduct user research, identify user needs and preferences, and gather requirements for the application.

- **Phase 2: Develop Core Features**  
  - Duration: **Week 4 - Week 6**
  - Activities: Implement login/signup functionality, account management features, and establish the basic framework for the application.

- **Phase 3: Implement Tutorial Modules and User Testing**  
  - Duration: **Week 7 - Week 8**
  - Activities: Develop interactive tutorials, conduct user testing sessions to gather feedback, and make necessary improvements.

- **Phase 4: Launch and Gather User Feedback**  
  - Duration: **Week 9 - Week 12**
  - Activities: Launch the application, collect user feedback, analyze usage patterns, and make iterative improvements based on feedback.

---

## Team Members

| Name          | Role          | Contact Information                                           |Photo               |
|---------------|---------------|---------------------------------------------------------------|--------------------|
| Khye Shen Tan | Project Owner | [khyeshent@student.unimelb.edu.au](mailto:khyeshent@student.unimelb.edu.au) | ![image](https://github.com/user-attachments/assets/48ef43d0-68a4-40a0-aadc-91d78dbb9289) |
| Aidan Chong   | Scrum Master  | [aidankahhoc@student.unimelb.edu.au](mailto:aidankahhoc@student.unimelb.edu.au) | ![image](https://github.com/user-attachments/assets/2225c956-9cee-47d5-9adf-e9ca10e4407e) |
| Samuel Qi     | Quality Assurance      | [samuelq@student.unimelb.edu.au](mailto:samuelq@student.unimelb.edu.au)                             | ![image](https://github.com/user-attachments/assets/67d180e9-881a-4dd7-b305-20852baa8e97) |
| Fredrick Yang     | Frontend Developer        | [fredrick@student.unimelb.edu.au](mailto:fredrick@student.unimelb.edu.au)                             |![image](https://github.com/user-attachments/assets/f0ef7f49-5f8e-409b-b7e9-9f84e30211e0) |
| Saite Guo      | Full stack Developer        | [saiteg@student.unimelb.edu.au](mailto:saiteg@student.unimelb.edu.au)                           | ![image](https://github.com/user-attachments/assets/3f5a891c-c183-43ba-9825-c47023f58c02) |

---

## Coding Practices

### Code Style Guide

We follow the PEP 8 style guide for Python and the Airbnb style guide for JavaScript to ensure consistent code quality and readability.

### Naming Conventions

- **Variables**: Use `camelCase` for JavaScript and `snake_case` for Python.
- **Functions**: Use `camelCase` for function names.
- **Classes**: Use `PascalCase` for class names.

### Code Review Process

All code changes are reviewed through GitHub pull requests. At least one team member must review and approve a pull request before it can be merged. Code reviews focus on code quality, functionality, and adherence to coding standards.

---

## Tools and Technologies

### Development Tools

- **IDE/Editor**: Visual Studio Code
- **Version Control**: Git and GitHub
- **Project Management**: GitHub Projects

### Technology Stack

- **Frontend**: React, Tailwind, Shadcn, Next.js
- **Backend**: Supabase
- **Database**: MongoDB
- **Testing**: Jest for unit testing

---

## Decision Making
Our project does decision making based on the following practices:
1. Clearly define the problem we're trying to solve. Identify the requirements, time constraints, and expected outcomes.
2. Research for potential solutions to these features.
3. Discuss the potential solutions in a team meeting, where each member advocate for a potential solution, state its advantages and disadvantages.
4. Choose the best solution that the most members agree on.


---

## Development Workflow

### Sprint Duration

Our project follows an Agile sprint-based workflow with sprints lasting **2 to 3 weeks**. Each sprint is dedicated to delivering a specific set of features or tasks outlined in the sprint plan. The duration is chosen to balance flexibility with the need for consistent progress, ensuring that the team can adapt to changes while maintaining a steady pace of development. At the end of each sprint, we conduct a review to assess progress, gather feedback, and plan for the next sprint.

### Sprint Planning

- **Sprint Planning Meeting**: Before each sprint, the team holds a Sprint Planning Meeting. During this meeting:
  - **Sprint Goals**: The team defines clear and achievable goals for the sprint, aligning them with the overall project objectives.
  - **Task Selection**: Tasks are selected from the product backlog based on priority and the team's capacity. Each task is broken down into manageable sub-tasks if necessary.
  - **Responsibility Assignment**: Team members are assigned specific tasks based on their expertise and availability, ensuring a balanced workload across the team.

### Sprint Retrospective

At the end of each sprint, a Sprint Retrospective meeting is held. This meeting serves two key purposes: evaluating the sprint's outcomes and identifying opportunities for improvement.

  - **Demonstration of Work**: The team presents the work completed during the sprint, showcasing new features, updates, or any significant changes to the project.
  - **Assessment of Achievements**: The team reflects on whether the sprint goals were met and discusses any deviations from the plan. This assessment helps the team understand what contributed to the success or challenges of the sprint.
  - **Reflection on the Sprint**: Team members provide feedback on the completed work. This feedback is crucial for refining future tasks, adjusting project direction, and ensuring that the project meets its goals. The team then discusses what went well during the sprint, what didn’t go as planned, and where improvements can be made. This reflection allows the team to identify both successes and areas for growth.
  - **Identification of Action Items**: The team collaborates to identify specific actions that can be taken to enhance processes, address recurring issues, or improve team dynamics. These action items are then incorporated into the planning for the next sprint.

By combining the Sprint Review and Retrospective, the team not only assesses the sprint’s outcomes but also continuously improves their workflow. This integrated approach ensures that feedback and reflections are immediately acted upon, leading to more effective and efficient future sprints.

### Meeting Frequency

- **Team Meetings**: We hold regular team meetings at least once a week. These meetings are used to discuss ongoing tasks, address any issues, and ensure that everyone is aligned with the project goals.
- **Ad-Hoc Meetings**: Additional meetings may be scheduled as needed for urgent issues, client reviews, or specific project discussions.

### Standups

- **Weekly Standups**: A weekly standup is facilitated by the Scrum Master, typically lasting around **15 minutes**. The purpose of standups is to:
  - **Review Progress**: Each team member briefly shares what they have accomplished since the last standup.
  - **Identify Blockers**: Any obstacles or challenges that may impede progress are identified, allowing the team to collaborate on solutions.
  - **Plan Tasks**: The team discusses the tasks for the upcoming week, ensuring everyone knows their responsibilities and the overall plan for the sprint.
  
Standups are essential for maintaining clear communication and ensuring that the team remains aligned with the sprint's objectives.

***

## Branching Strategy

We use the Gitflow branching strategy to manage our development process. This includes the following branches:

- **Main**: Contains production-ready code.
- **Develop**: Integration branch for features.
- **Feature**: Individual branches for new features.
- **Hotfix**: Quick fixes for the production version.



### Workflow:

**1. Creating a Feature Branch:**

When starting work on a new feature, create a new branch from develop.
The naming convention for feature branches is `feature-name`. For example, `user-authentication`.

**2. Developing a Feature:**

Commit all changes to the feature branch following the commit message guidelines outlined below.
Keep the branch up-to-date with the develop branch by regularly merging or rebasing the latest changes from develop into our feature branch.

**3. Commit Messages**

Commit messages should be clear and descriptive, following this structure:

```console

[Type] Short description of the commit

* Detailed description of what was changed.
* Reference to any relevant issues or pull requests.
```

Examples of types include:

- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (e.g., formatting, missing semicolons)
- `refactor`: Code refactoring without adding new features or fixing bugs
- `test`: Adding or updating tests
- `chore`: Maintenance tasks (e.g., build process, tooling)

**4. Pull Requests (PRs):**

Once a feature is complete, create a pull request (PR) to merge the feature branch into the `develop` branch.
The PR should include a summary of the work done, a list of changes, and references to any relevant issues or discussions.
Before merging, the PR must be reviewed and approved by at least one other developer.

**5. Peer Review and Code Proofreading:**

During the PR review, the reviewer(s) should focus on code quality, adherence to coding standards, and overall functionality.
Use peer coding sessions to collaboratively work through complex changes or resolve any issues raised during the review.
The reviewer(s) should also proofread the code for clarity and maintainability, suggesting improvements where necessary.
Once all feedback has been addressed, and the PR has been approved, the feature branch can be merged into develop.

**6. Merging and Finalization:**

After the PR is approved, merge the feature branch into develop using the "Squash and Merge" option to create a clean commit history.
_**Delete the feature branch**_ after it has been merged to keep the repository clean.

**7. Releasing to Production:**

Once all features intended for the release are merged into develop, a final review is conducted before merging develop into main.
Tag the release on the main branch with a version number.


