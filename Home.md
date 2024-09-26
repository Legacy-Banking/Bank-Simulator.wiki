## Table of Contents

1. [About the Project](#about-the-project)
2. [Team Members](#team-members)
3. [Coding Practices](#coding-practices)
4. [Tools and Technologies](#tools-and-technologies)
5. [Decision Making](#decision-making)
6. [Development Workflow](#development-workflow)
7. [Branching Strategy](#branching-strategy)
8. [Testing](#testing)
9. [Deployment](#deployment)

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

- **IDE/Editor: Visual Studio Code**
  - **Justification**: Visual Studio Code (VS Code) is a widely adopted, lightweight, and highly customizable code editor that supports various extensions and integrations essential for modern web development. For this project, its support for JavaScript, React, and Next.js extensions helps streamline the development workflow, offering features like IntelliSense, Git integration, and debugging tools. Additionally, VS Code's wide user base and strong community support make it an ideal choice for collaboration and ease of use across the team.

- **Version Control: Git and GitHub**
  - **Justification**: Git is the industry standard for version control, providing a reliable, distributed system to manage source code, track changes, and collaborate on development. GitHub is a popular platform that integrates Git with powerful tools for issue tracking, pull requests, and CI/CD pipelines. For the Banking Simulator project, Git and GitHub allow our team to collaborate effectively, maintain code integrity, and ensure smooth development processes with features like branch protection and detailed code reviews.

- **Project Management: GitHub Projects**
  - **Justification**: GitHub Projects integrates seamlessly with our version control system, enabling the team to manage tasks, track progress, and collaborate on project planning within the same platform. It supports Kanban boards, task prioritization, and backlog management, which helps us to stay agile and track sprint goals in real-time. Its integration with GitHub issues ensures that tasks are easily linked to code changes, improving visibility and accountability.

### Technology Stack

- **Frontend: React, Tailwind, Shadcn, Next.js**
  - **React**: React is a widely-used JavaScript library for building user interfaces, particularly single-page applications (SPAs). Its component-based architecture allows for modular development, improving reusability and maintainability. For the Banking Simulator, React is an excellent choice due to its flexibility, ease of integrating state management, and performance optimizations, which are crucial for building a fast, responsive banking application.
  
  - **Tailwind CSS**: Tailwind is a utility-first CSS framework that simplifies styling by allowing developers to build complex interfaces using small, reusable classes. For the Banking Simulator, Tailwind offers a highly customizable and efficient way to style the application, ensuring a consistent and modern design while reducing the need for writing custom CSS.
  
  - **Shadcn**: Shadcn is useful for implementing a design system by providing pre-configured components, which ensures consistency in design across the application. Its integration into the Banking Simulator accelerates the development process by offering reusable UI components that match the project’s design guidelines.
  
  - **Next.js**: Next.js is a popular React framework that offers server-side rendering (SSR), static site generation (SSG), and built-in routing. For the Banking Simulator, Next.js is chosen for its ability to enhance performance and SEO, provide faster page loads, and offer better user experience through its optimized rendering strategies. Its integration with React ensures seamless navigation and API routing.

- **Backend: Supabase**
  - **Justification**: Supabase is a scalable backend-as-a-service (BaaS) that provides a complete, open-source alternative to Firebase. It includes features such as a real-time Postgres database, authentication, and storage, which are essential for managing user accounts and transactions in the Banking Simulator. The platform’s integration with RESTful APIs and WebSockets ensures secure, real-time communication between the frontend and backend, which is critical for banking applications where data consistency and security are top priorities. Supabase's simplicity in setup and automatic generation of APIs also reduce development time.

- **Testing: Jest for Unit Testing**
  - **Justification**: Jest is a popular JavaScript testing framework known for its ease of use, fast performance, and comprehensive testing capabilities. Its integration with React makes it the perfect tool for unit testing the components of the Banking Simulator, ensuring that each feature works as expected before deployment. Jest's ability to handle mocking, coverage reports, and its robust community support provides confidence in maintaining a reliable and bug-free codebase.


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

### Workload Estimation

To ensure accurate and effective planning, our team employs a **T-shirt sizing** strategy for workload estimation. This approach helps us determine the effort required for each task by categorizing them into relative sizes, which correspond to a range of hours.

- **T-Shirt Sizes**:
  - **Small (S)**: Tasks estimated to take **1-3 hours**. These are typically straightforward tasks with minimal complexity.
  - **Medium (M)**: Tasks estimated to take **4-8 hours**. These involve moderate complexity, requiring more time and potentially some collaboration with other team members.
  - **Large (L)**: Tasks estimated to take **9-16 hours**. These are more complex tasks that may require significant effort, coordination with multiple team members, and a thorough understanding of the project requirements.
  - **Extra Large (XL)**: Tasks estimated to take **17+ hours**. These are highly complex tasks that might span multiple sprints. They often involve a high level of detail, cross-functional collaboration, and could potentially be broken down into smaller tasks.

### Estimation Process

- **Initial Estimation**: During the Sprint Planning Meeting, the team discusses each task in the backlog and assigns a T-shirt size based on the complexity and effort required. 
- **Consensus Building**: Team members share their insights and expertise to reach a consensus on the size of each task. This collaborative approach ensures that estimates are well-rounded and take into account different perspectives.
- **Re-estimation**: If a task’s complexity changes during the sprint, it may be re-estimated and re-categorized as needed. This flexibility allows the team to adapt to new information and maintain realistic expectations.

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

[Type] #[Kanban Card Number] Short description of the commit

* Detailed description of what was changed.
* Reference to any relevant issues or pull requests.
```

Examples of types include:

- `feat`: New feature
- `fix`: Bug fix
- `style`: Code style changes (e.g., formatting, missing semicolons, ui styling)
- `refactor`: Code refactoring without adding new features or fixing bugs
- `test`: Adding or updating tests
- `chore`: Maintenance tasks (e.g., build process, tooling, code clean up, document code)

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

---

## Testing

### Test Plan

Our banking simulator project is committed to maintaining good code quality through a testing strategy. This plan encompasses various testing techniques and tools to ensure every feature is functioning correctly and efficiently.

- **Comprehensive Test Coverage**: Every component, feature, and user interaction is tested to guarantee functionality as expected. This includes unit tests and integration tests, covering the application from its smallest unit to its broader interactions.

- **Proactive Issue Resolution**: Testing is integrated into our development pipeline from the start. This early detection and resolution approach prevents defects from reaching production, improving the stability and reliability of our releases.

- **Peer Testing**: Members of the team will perform peer testing by attempting to test and "break" the application in various ways. This collaborative approach encourages different perspectives, helps uncover edge cases, and ensures a more robust and secure product. Each team member is responsible for identifying potential weaknesses or bugs in code written by their peers.

- **Testing Types**:
  - **Unit Testing**: With Jest as our framework, each individual component, function, and module is tested in isolation to verify that it produces the expected results.
  - **Integration Testing**: These tests verify that modules and components work together smoothly. We use Jest's mocking and snapshot capabilities to simulate real interactions between different parts of the application.

- **Babel Integration**: Babel is used to transpile the codebase, ensuring our test environment is aligned with modern JavaScript features. This allows us to write tests in the latest JavaScript syntax while maintaining compatibility.

- **Test Automation**: Tests are automated using Jest and are run continuously in our CI/CD pipeline. Each time code is pushed to the repository, these tests are triggered, ensuring that new changes do not introduce regressions or defects into the existing system.

- **Test Reporting and Tracking**: Detailed reports on test outcomes are generated automatically and shared with the team. Any failed test is immediately investigated, and issues are logged in our project management system for tracking and resolution.

For more details on the test cases, please visit the [Test Cases](https://github.com/Legacy-Banking/Bank-Simulator/wiki/Test-Cases) page.

---

## Deployment

### Deployment Strategy

Deployment is a seamless process in our project, supported by comprehensive documentation and proactive issue resolution to ensure zero post-deployment issues. Our deployment strategy includes:

- **Continuous Integration and Continuous Deployment (CI/CD)**:
  - **Zero Manual Intervention**: The CI/CD pipeline is designed to deploy stable releases from the `main` branch to the production environment without the need for manual intervention. This reduces the risk of human error and speeds up the deployment process.

- **Platform as a Service (PaaS)**:
  - **Vercel**: We are using Vercel for deployment due to its seamless integration with GitHub, automatic scaling, and fast edge network performance. Vercel also provides built-in support for CI/CD pipelines, which ensures a smooth deployment process from development to production.
  - **Alternative PaaS Options**: Depending on the project and client needs, we may also explore other PaaS options to ensure the best fit for our deployment requirements.

- **Documentation**: Detailed deployment documentation is maintained to ensure that the process is transparent and easily replicable. This includes step-by-step guides, environment configurations, and troubleshooting tips.

- **Client Communication**: We actively engage with the client throughout the deployment process to ensure that the deployed application meets their expectations. Any specific deployment requirements or preferences are discussed and implemented as needed.

- **Monitoring and Post-Deployment Support**: After deployment, the application is closely monitored to ensure that it operates smoothly. Any issues that arise are addressed immediately, with the goal of maintaining a stable and reliable production environment.

By implementing this deployment strategy, we ensure that the transition from development to production is smooth and efficient, with minimal disruption to the client and end-users.



