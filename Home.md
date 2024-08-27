## Table of Contents

1. [About the Project](#about-the-project)
2. [Team Members](#team-members)
3. [Coding Practices](#coding-practices)
4. [Tools and Technologies](#tools-and-technologies)
5. [Development Workflow](#development-workflow)
6. [Branching Strategy](#branching-strategy)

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

## Development Workflow

### Sprint Duration

Our project follows a sprint-based workflow with sprints lasting 2 to 3 weeks. Each sprint focuses on delivering a set of features or tasks as outlined in the sprint plan. At the end of each sprint, we conduct a review to assess progress, gather feedback, and plan for the next sprint.

### Sprint Planning

- **Sprint Planning Meeting**: Held at the beginning of each sprint to define the sprint goals, select tasks from the backlog, and assign responsibilities.
- **Sprint Review**: Conducted at the end of the sprint to demonstrate completed work, review achievements, and discuss any challenges faced.

### Meeting Frequency

- **Team Meetings**: We hold regular team meetings at least once or twice a week. These meetings are used to discuss ongoing tasks, address any issues, and ensure that everyone is aligned with the project goals.
- **Ad-Hoc Meetings**: Additional meetings may be scheduled as needed for urgent issues, client reviews, or specific project discussions.

### Standups

- **Weekly Standups**: A weekly standup is held by the Scrum Master to provide a quick status update on the project. Standups are designed to:
  - Review progress made since the last standup.
  - Identify any blockers or challenges.
  - Plan the tasks for the coming week.
  
  Standups are typically short and focused, lasting around 15 minutes, and are attended by all team members to ensure clear communication and alignment.

***

### Branching Strategy

We use the Gitflow branching strategy to manage our development process. This includes the following branches:

- **Main**: Contains production-ready code.
- **Develop**: Integration branch for features.
- **Feature**: Individual branches for new features.
- **Hotfix**: Quick fixes for the production version.

***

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

Once a feature is complete, create a pull request (PR) to merge the feature branch into the develop branch.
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


