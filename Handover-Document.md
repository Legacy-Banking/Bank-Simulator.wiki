# LeanrtoBank Handover Document

## Table of Contents
1. [Project Overview](#1-project-overview)
2. [Demo Link](#2-demo-link)
3. [Features](#3-features)
4. [Documentation](#4-documentation)
5. [System Requirements](#5-system-requirements)
6. [Changelog](#6-changelog)
7. [Traceability Matrix](#7-traceability-matrix)
8. [Repository Structure](#8-repository-structure)
9. [Database Structure](#9-database-structure)
10. [Deployment Guidelines](#10-deployment-guidelines)

---

## 1. Project Overview
The **Banking Simulator** is a web application developed to help seniors learn to navigate and use online banking systems. It provides a secure, realistic environment to simulate online banking tasks such as logging in, managing accounts, making transactions, and scheduling payments. The application aims to boost digital literacy and user confidence, enabling older adults to manage their finances independently.

## 2. Demo Link
Access the live demo here: [LearntoBank](https://learn-to-bank.vercel.app)

## 3. Features

The Banking Simulator provides a comprehensive set of features that simulate real-world banking scenarios in a secure, user-friendly environment:

- **Account Management**:
  - Users can view and manage multiple accounts (personal, savings, and credit), each with unique balances, BSB, and account numbers.
  - Access to detailed transaction history for each account, with options to filter by month and download history as needed.

- **Transactions**:
  - **Transfer Funds**: Allows users to transfer money between their own accounts, facilitating internal account management.
  - **Pay Anyone**: Enables payments to other users’ accounts, supporting secure peer-to-peer transfers.
  - **BPAY**: Users can pay bills using BPAY, manage and save billers, and set up scheduled payments for convenience.

- **Bill and Inbox Management**:
  - **Bill Viewing**: Users can view and track the status of their bills, including pending, paid, and overdue bills.
  - **Inbox Notifications**: Users receive inbox messages for critical updates, such as new bill assignments or completed scheduled payments, helping them stay informed.

- **Admin System**:
  - **User Account Management**: Admins have oversight over all user accounts, with abilities to create, edit, and manage users' financial data.
  - **Bill Creation and Assignment**: Admins can create and assign bills to user accounts, ensuring accurate and timely billing.
  - **Content Management System (CMS)**: Admins can edit and manage content within the simulator, keeping information current and relevant.
  - **Preset Account Management**: Admins can define preset account configurations for new accounts during the sign-up process.

- **Landing Page Resources**:
  - The landing page provides users with helpful resources, including instructional videos that guide them through various features of the website, enhancing their learning experience and confidence in online banking.

Full list of user stories are provided [here](https://github.com/Legacy-Banking/Bank-Simulator/wiki/User-Stories).

## 4. Documentation
- **User Stories, Personas, and Models**: Available in the [Models](https://github.com/Legacy-Banking/Bank-Simulator/wiki/Models)
- **Test Cases**: Detailed test cases, including unit and integration tests, are available in the `__test_cases__` repository and document in [Test Cases](https://github.com/Legacy-Banking/Bank-Simulator/wiki/Test-Cases).

## 5. System Requirements
- **Frontend**: React (18.x), Next.js (13.x), Tailwind CSS, Shadcn
- **Backend**: Supabase
- **Testing**: Jest
- **Deployment**: Vercel (CI/CD integration with GitHub)
- **Other Tools**: Visual Studio Code, Git, GitHub Projects

## 6. Changelog
This section documents notable updates throughout the project, organized by sprint milestones. Key changes, bug fixes, and feature additions are detailed in the `CHANGELOG.md` file in the root directory and also [here in the wiki](https://github.com/Legacy-Banking/Bank-Simulator/wiki/Changelog).

## 7. Traceability Matrix
A traceability matrix connecting requirements, user stories, test cases, and code files is provided in [Traceability Matrix](https://github.com/Legacy-Banking/Bank-Simulator/wiki/Traceability-Matrix). This ensures each feature and requirement is accounted for in development and testing.

## 8. Repository Structure

The **LearntoBank** codebase is organized into multiple directories, each serving a specific purpose in the project's development and functionality. Below, we focus on the three key directories: `__test_cases__`, `app`, and `lib`, which contain important files and logic that drive the project's core features.

### 1. `__test_cases__` Directory

The `__test_cases__` folder is critical for maintaining the quality and reliability of the application. It contains unit tests, integration tests, and potentially end-to-end tests that ensure various features and components behave as expected.

#### Key Points:
- **Unit Tests**: Cover individual components and functions to ensure that each part of the system works in isolation.
- **Integration Tests**: Test how different components work together, ensuring that functions that span multiple files or modules interact properly.
- **Test Framework**: The project uses **Jest** as the testing framework, making it easier to mock data, test asynchronous code, and write clear, maintainable test cases.

Example files in this folder:
- **`transaction.test.ts`**: Verifies that the transaction logic (including transfers, payment methods, and balance calculations) behaves correctly under various scenarios.
- **`user.test.ts`**: Ensures that user actions like sign-up, login, and authentication flow are implemented securely and functionally.

By having a dedicated `__test_cases__` folder, we maintain a high standard of test coverage, ensuring minimal bugs and a smooth user experience.

### 2. `app` Directory

The `app` directory houses all the frontend-related components, layouts, and configurations that structure the application's user interface. This directory holds crucial files that define the UI, routes, types, and styles.

#### Important Subdirectories and Files:
- **`public` and `protected`**: These folders manage the routes that correspond to pages that are either publicly accessible (like login or landing pages) or require authentication (like the dashboard and account management pages).
  
- **`admin`**: Houses pages and components specific to the admin users. Admins can manage bills, users, and accounts through this interface.

- **`types/index.d.ts`**: This file defines TypeScript types used throughout the application, such as:
  - `Account`, `Transaction`, `Bill`, `User`, `Message`, and more.
  - Types in this file ensure that all data structures across the project are strongly typed, improving both code quality and reducing errors during development.
  - Example: The `Account` type is defined here and is used across the app to describe account properties like `id`, `balance`, `owner`, `bsb`, and `acc`.

- **`layout.tsx`**: This file provides a layout structure for the entire application. It controls the structure for multiple pages (headers, footers, and page content) and applies consistent design elements, ensuring the app has a cohesive look and feel across all pages.

- **`globals.css`**: Global CSS styles that apply throughout the project. This file includes foundational styles like resets, scroll behaviors, and other utility classes that the entire application uses. Additionally, it's tightly integrated with **TailwindCSS** for streamlined and responsive styling.

- **TailwindCSS configuration (`tailwind.config.ts`)**: This file customizes TailwindCSS for the project. It aligns with the app’s color palette, typography, and overall design, ensuring consistency in the UI.

### 3. `lib` Directory

The `lib` directory is where the core business logic and project functionality live. This includes the action files responsible for interacting with the **Supabase** backend, handling data fetching, and performing actions like account management, transaction handling, and user-related logic.

#### Key Subdirectory: `actions`

The `actions` subdirectory contains crucial functions that interface with the Supabase database. Each file in this folder corresponds to a specific feature or entity, allowing for modular and clean organization of business logic.

##### Important Files:

- **`accountAction.ts`**: This file handles all logic related to bank accounts, such as:
  - Fetching accounts by user ID.
  - Fetching the total balance for a user.
  - Creating new accounts (e.g., during sign-up initialization).
  - **Example**: `fetchAccountsbyUserId` retrieves a user’s bank accounts, which are displayed on their dashboard.

- **`billAction.ts`**: Contains methods for fetching, creating, and updating bills. Bills can be assigned to users, marked as paid, or linked to transactions.

- **`billerAction.ts`**: Manages billers in the system. This includes fetching biller information, saving billers, and managing biller associations with user accounts.

- **`transactionAction.ts`**: Responsible for creating, fetching, and managing transactions. This includes internal transfers, BPAY payments, and card payments. It also handles logic around preset transactions for easier account management.

- **`scheduleAction.ts`**: Deals with scheduled and recurring transactions. This file enables users to schedule future payments, automate recurring bills, and fetch scheduling details.

Each action file is essential for connecting the frontend UI to the backend Supabase database. These files abstract away the complexities of data fetching and updates, making it easier to maintain and scale the application’s core logic.

#### `utils` Subdirectory

This folder holds utility functions that simplify repetitive tasks across the project, such as generating unique BSB numbers for accounts or formatting dates and amounts.

- **`accbsbGenerator.ts`**: A utility function that generates random and unique BSB and account numbers for users when they create new accounts.

- **`randomNameGenerator.ts`**: Creates random names, potentially used for testing or assigning default values.

- **`utils.ts`**: Contains general utility functions like data formatting, API error handling, or commonly used mathematical operations.

---

### How It All Comes Together

1. **UI Layer (`app`)**: This layer interacts with the user, managing the look and feel of the application through components, layouts, and styles. Types are defined in `index.d.ts` to ensure consistency and reduce errors.

2. **Business Logic (`lib/actions`)**: This layer connects the user interface to the backend. Files in the `actions` folder contain logic for fetching and updating data from Supabase, ensuring that all user actions (like viewing accounts or paying bills) are processed securely and correctly.

3. **Testing (`__test_cases__`)**: This layer ensures that the codebase is reliable, scalable, and free of critical bugs by running comprehensive tests on both individual components and system-wide integrations.

## 9. Database Structure
The database schema, implemented in Supabase, includes tables for accounts, transactions, users, and many more. A Database Diagram is available in `assets/Database Diagram.pdf` or in the [models](https://github.com/Legacy-Banking/Bank-Simulator/wiki/Models#Database-Diagram) page.

## 10. Deployment Guidelines
For deployment and configuration instructions, please refer to the more comprehensive information in the `README.md` file [here](https://github.com/Legacy-Banking/Bank-Simulator/blob/main/README.md).
