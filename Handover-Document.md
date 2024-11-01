# LeanrtoBank Handover Document

## Table of Contents
1. [Project Overview](#project-overview)
2. [Demo Link](#demo-link)
3. [Features and User Stories](#features-and-user-stories)
4. [Documentation](#documentation)
5. [System Requirements](#system-requirements)
6. [Changelog](#changelog)
7. [Traceability Matrix](#traceability-matrix)
8. [Key Algorithms](#key-algorithms)
9. [System Architecture and Key Classes](#system-architecture-and-key-classes)
10. [Database Structure](#database-structure)
11. [Deployment Guidelines](#deployment-guidelines)

---

## 1. Project Overview
The **Banking Simulator** is a web application developed to help seniors learn to navigate and use online banking systems. It provides a secure, realistic environment to simulate online banking tasks such as logging in, managing accounts, making transactions, and scheduling payments. The application aims to boost digital literacy and user confidence, enabling older adults to manage their finances independently.

## 2. Demo Link
Access the live demo here: [Banking Simulator](https://example.vercel.app)

## 3. Features and User Stories
Key features of the Bank Simulator are organized by user stories across sprints:

- **Account Management**: Create, view, and manage multiple accounts (personal, business, savings).
- **User Interface**: Modern, user-friendly, and mobile-responsive UI design.
- **Transactions**: View transaction history, transfer funds, Pay Anyone, BPAY, and bill notifications.
- **Scheduled Payments**: Set up and manage recurring transactions.
- **Admin Features**: Admin dashboard to manage accounts, transactions, and system settings.

For a full list of user stories, refer to the exported PDF document in `docs/user_stories.pdf`.

## 4. Documentation
- **User Stories, Personas, and Models**: Available in the `docs/` directory as PDFs.
- **Test Cases**: Detailed test cases, including unit and integration tests, are available in the `tests/` directory.

## 5. System Requirements
- **Frontend**: React (18.x), Next.js (13.x), Tailwind CSS, Shadcn
- **Backend**: Supabase
- **Testing**: Jest
- **Deployment**: Vercel (CI/CD integration with GitHub)
- **Other Tools**: Visual Studio Code, Git, GitHub Projects

## 6. Changelog
This section documents notable updates throughout the project, organized by sprint milestones. Key changes, bug fixes, and feature additions are detailed in the `CHANGELOG.md` file in the root directory.

## 7. Traceability Matrix
A traceability matrix connecting requirements, user stories, test cases, and code files is provided in `docs/traceability_matrix.pdf`. This ensures each feature and requirement is accounted for in development and testing.

## 8. Key Algorithms
1. **Account Management Logic**: Code in `src/utils/accountManagement.js` governs actions like account creation, retrieval, and deletion.
2. **Transaction Validation**: Located in `src/utils/transactionValidation.js`, this algorithm checks user inputs, ensuring validity for fund transfers.
3. **Recurring Payment System**: `src/utils/recurringPayment.js` manages scheduled and recurring payments, with notifications for due dates.
4. **Data Import from Supabase**: Integration of third-party data from Supabase occurs in `src/services/supabaseIntegration.js`, managing API calls and updates.

## 9. System Architecture and Key Classes
The application is organized by layers:

- **Presentation Layer**: UI components managed in `src/components/`.
- **Application Layer**: Business logic implemented in `src/services/` and `src/utils/`.
- **Data Layer**: Database models and API calls managed in `src/database/`.

### Key Classes:
- **UserService**: Manages authentication and session control.
- **TransactionService**: Controls fund transfer and payment functions.
- **AccountService**: Oversees account-related operations (creating, updating, viewing).

## 10. Database Structure
The database schema, implemented in Supabase, includes tables for accounts, transactions, users, and notifications, and is connected by foreign keys where appropriate. An Entity-Relationship Diagram (ERD) is available in `docs/database_erd.pdf`.

## 11. Deployment Guidelines
For deployment and configuration instructions, please refer to the more comprehensive information in the `README.md` file.
