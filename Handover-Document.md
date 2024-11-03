# LeanrtoBank Handover Document

## Table of Contents
1. [Project Overview](#1-project-overview)
2. [Demo Link](#2-demo-link)
3. [Features](#3-features)
4. [Documentation](#4-documentation)
5. [System Requirements](#5-system-requirements)
6. [Changelog](#6-changelog)
7. [Traceability Matrix](#7-traceability-matrix)
8. [Key Algorithms](#8-key-algorithms)
9. [System Architecture and Key Classes](#9-system-architecture-and-key-classes)
10. [Database Structure](#10-database-structure)
11. [Deployment Guidelines](#11-deployment-guidelines)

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
This section documents notable updates throughout the project, organized by sprint milestones. Key changes, bug fixes, and feature additions are detailed in the `CHANGELOG.md` file in the root directory and also [here in the wiki](https://github.com/Legacy-Banking/Bank-Simulator/wiki/Changelog).

## 7. Traceability Matrix
A traceability matrix connecting requirements, user stories, test cases, and code files is provided in `docs/traceability_matrix.pdf`. This ensures each feature and requirement is accounted for in development and testing.

## 8. Key Algorithms

idk

## 9. System Architecture and Key Classes

idk

### Key Classes:

maybe list of the actions?

## 10. Database Structure
The database schema, implemented in Supabase, includes tables for accounts, transactions, users, and many more. An Entity-Relationship Diagram (ERD) is available in `docs/database_erd.pdf`. View the Supabase for more information.

## 11. Deployment Guidelines
For deployment and configuration instructions, please refer to the more comprehensive information in the `README.md` file.
