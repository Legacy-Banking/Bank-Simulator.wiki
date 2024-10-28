# Sprint 4 Plan

**Prepared on**: 13/09/2024  
**Link to Meeting**: [Sprint 4 Planning Meeting 13‐09‐2024](https://github.com/Legacy-Banking/Bank-Simulator/wiki/Meeting-13‐09‐2024) 

## Overview

Sprint 4 focuses on completing key functionality and preparing the banking application for its first deployment. The team aims to have a version of the website ready for the client to interact with, enabling more feedback before the final implementation stages. This sprint will ensure critical features like **BPAY** and **Bills payment** are fully functional, alongside polishing existing pages (Dashboard, Transaction History, Landing Pages) to make them bug-free. **Sprint duration** was agreed to be **1 week** to allow for rapid feedback and iteration.

## Tasks

During the Sprint 4 planning meeting, the team discussed the following key tasks:

1. **Finalize BPAY and Bills Functionality**:
   - BPAY and Bills payment are top priorities, focusing on enabling users to manage bills, make payments, and handle unique reference numbers for each user and biller. Partial payments and bill scheduling are included.
   
2. **Frontend and Backend Integration for Cards and Transactions**:
   - Ensure the **Card Page** is fully dynamic, fetching card data from the database and connecting to payment functionality. Transaction names should also be correctly tied to users and their payments.

3. **Website Preparation for First Deployment**:
   - Polish existing pages, ensure bug-free operation, and establish continuous integration/continuous deployment (CI/CD) pipelines. Vercel will be used for deployment with GitHub Actions to automate the process.

4. **Testing and Debugging**:
   - Start writing test cases for working pages to identify bugs early and ensure smooth functionality before deployment.

## Action Items

The following tasks were assigned to specific team members, with clear deadlines and workload estimations using the T-shirt sizing system:

1. **BPAY and Bills Interaction**:
   - **Assigned to**: Seth
   - **Due by**: 20/09/2024
   - **Description**: Ensure full interaction for BPAY and bills, focusing on reference numbers, user-specific bill interactions, and scheduled payments.
   - **Workload Estimation**: **Medium (M)** – Estimated **4-8 hours**.

2. **Save Biller Functionality**:
   - **Assigned to**: Khye
   - **Due by**: 20/09/2024
   - **Description**: Implement functionality for saving billers when creating a user account and handling biller reference numbers uniquely for each user.
   - **Workload Estimation**: **Medium (M)** – Estimated **4-8 hours**.

3. **Login/Logout Button**:
   - **Assigned to**: Sam
   - **Due by**: 20/09/2024
   - **Description**: Update the login/logout button to reflect the authentication state, ensuring users see the correct UI based on their login status.
   - **Workload Estimation**: **Small (S)** – Estimated **1-4 hours**.

4. **Card Page Dynamic Data**:
   - **Assigned to**: Fredrick
   - **Due by**: 20/09/2024
   - **Description**: Connect the Card Page to the database, ensuring that card details (e.g., card numbers, CVCs) are dynamically fetched.
   - **Workload Estimation**: **Medium (M)** – Estimated **4-8 hours**.

5. **Test Cases for Working Pages**:
   - **Assigned to**: Sam
   - **Due by**: 20/09/2024
   - **Description**: Begin creating test cases for functional pages to ensure the application runs smoothly and identify any bugs early.
   - **Workload Estimation**: **Large (L)** – Estimated **9-16 hours**.

6. **Deployment Setup with Vercel**:
   - **Assigned to**: Fredrick
   - **Due by**: 20/09/2024
   - **Description**: Set up deployment for the project using Vercel and integrate CI/CD pipelines with GitHub Actions to automate the deployment process.
   - **Workload Estimation**: **Small (S)** – Estimated **1-4 hours**.

7. **Bill Sheet Styling**:
   - **Assigned to**: Aidan
   - **Due by**: 20/09/2024
   - **Description**: Polish the design and styling of the bill sheets, ensuring it is user-friendly and visually consistent with the rest of the application.
   - **Workload Estimation**: **Small (S)** – Estimated **1-4 hours**.

8. **Inbox with Functionality**:
   - **Assigned to**: Sam
   - **Due by**: 20/09/2024
   - **Description**: Ensure the inbox page is fully functional, allowing users to receive messages related to scheduled payments and new bills.
   - **Workload Estimation**: **Medium (M)** – Estimated **4-8 hours**.

9. **Cards and Payment on Sign-up**:
   - **Assigned to**: Khye & Fredrick
   - **Due by**: 20/09/2024
   - **Description**: Implement the logic to create default cards and transactions on sign-up and ensure payment functionality is linked to the created cards.
   - **Workload Estimation**: **Large (L)** – Estimated **9-16 hours**.

## Conclusion

Sprint 4 is a critical step towards getting the banking application ready for its first client-facing deployment. By prioritizing BPAY, bills, and card functionality, as well as focusing on testing and polishing, the team aims to deliver a smooth and functional user experience. The **1-week sprint duration** provides a quick turnaround for feedback and iteration before finalizing the project’s main features.
