# Project Wiki

Welcome to the Banking Simulator wiki! This is your one-stop resource for all the information you need about our project.

## Table of Contents

1. [About the Project](#about-the-project)
2. [Team Members](#team-members)
3. [Coding Practices](#coding-practices)
4. [Tools and Technologies](#tools-and-technologies)
5. [Development Workflow](#development-workflow)

---

## About the Project

### Project Description

The Banking Simulator is a web application designed to help older adults learn how to use an online banking system. The application provides a safe and user-friendly environment to practice essential banking tasks such as paying bills, transferring funds, logging in and signing up, and managing multiple accounts like personal, business, and savings. Our goal is to empower users by improving their digital literacy and confidence in using online banking services.

### Goals and Objectives

- **Goal 1**: Create an intuitive user interface that mimics real-world online banking systems.
- **Goal 2**: Develop interactive tutorials covering essential banking tasks, such as bill payments and fund transfers.
- **Goal 3**: Implement a secure and accessible system to accommodate users with varying levels of technical expertise.

### Roadmap

- **Phase 1**: Research and gather user requirements - [Week 1 - Week 3].
- **Phase 2**: Develop core features (login/signup, account management) - [Week 4 - Week 6].
- **Phase 3**: Implement tutorial modules and user testing - [Week 7 - Week 8].
- **Phase 4**: Launch and gather user feedback - [Week 9 - Week 12].

---

## Team Members

| Name          | Role          | Contact Information                                           |
|---------------|---------------|---------------------------------------------------------------|
| Khye Shen Tan | Project Owner | [khyeshent@student.unimelb.edu.au](mailto:khyeshent@student.unimelb.edu.au) |
| Aidan Chong   | Scrum Master  | [aidankahhoc@student.unimelb.edu.au](mailto:aidankahhoc@student.unimelb.edu.au) |
| Samuel Qi     | Quality Assurance      | [samuelq@student.unimelb.edu.au](mailto:samuelq@student.unimelb.edu.au)                             |
| Member 4      | Frontend Developer        | [Email](mailto:email@example.com)                             |
| Member 5      | Full stack Developer        | [Email](mailto:email@example.com)                             |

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

### Branching Strategy

We use the Gitflow branching strategy to manage our development process. This includes the following branches:

- **Main**: Contains production-ready code.
- **Develop**: Integration branch for features.
- **Feature**: Individual branches for new features.
- **Hotfix**: Quick fixes for the production version.

### Commit Messages

Commit messages should be clear and descriptive, following this structure:

[Type] Short description of the commit

* Detailed description of what was changed.
* Reference to any relevant issues or pull requests.


Examples of types include:

- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (e.g., formatting, missing semicolons)
- `refactor`: Code refactoring without adding new features or fixing bugs
- `test`: Adding or updating tests
- `chore`: Maintenance tasks (e.g., build process, tooling)

