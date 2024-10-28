# Sprint 5 Plan

**Prepared on**: 21/09/2024  
**Link to Meeting**: [Client Meeting & Sprint 5 Planning Meeting 20‐09‐2024](https://github.com/Legacy-Banking/Bank-Simulator/wiki/Meeting-20‐09‐2024)

## Overview

Sprint 5 focuses on addressing client feedback and completing key banking functionalities while making significant progress on the admin system. The primary objectives include refining the user experience based on the client's input and advancing admin-related features. This sprint will last for **2 weeks**, giving the team enough time to implement the required changes and build static admin pages, adding functionality as time permits.

## Tasks

During the Sprint 5 planning meeting, the team identified the following key tasks:

### 1. **Addressing Client Feedback**:
   - The client highlighted several areas for improvement, such as text readability, account distinctions, and authentication behavior. These changes are crucial for improving the overall user experience.

### 2. **Finalizing Key Banking Pages**:
   - **Inbox Page**: Complete the Inbox page with backend functionality.
   - **Card Payment**: Implement payment functionality using cards, ensuring it works seamlessly with the rest of the banking features.
   - **Recurring and Scheduled Payments**: Begin working on cron jobs to handle recurring and scheduled payments and update overdue bills automatically.
   - **Inactive Account Deletion**: Add functionality to delete accounts that are inactive for 10 weeks.

### 3. **Developing Admin System**:
   - **Admin Dashboard**: Build a dashboard for administrators to manage the banking system.
   - **Assigning and Creating Bills**: Implement functionality to create and assign bills to users.
   - **Additional Admin Pages**: Develop static admin pages like Additional Funds and Default Preset Pages, with functionality to be added later.
   - **User Group Separation**: Separate user groups for proper permissions and role management.

### 4. **Exploring Deployment Options**:
   - Explore additional deployment options to ensure the system can handle scaling and future growth effectively.

## Action Items

The following tasks were assigned to specific team members, with deadlines and workload estimations using the T-shirt sizing system:

1. **Authentication Session**:
   - **Assigned to**: Seth
   - **Due by**: 23/09/2024
   - **Description**: Implement a feature that logs users out after being idle for a certain period or upon closing the browser.
   - **Workload Estimation**: **Small (S)** – Estimated **1-4 hours**.

2. **Refactor Text Visibility**:
   - **Assigned to**: Aidan
   - **Due by**: 23/09/2024
   - **Description**: Improve text readability by increasing font size and ensuring better contrast between text and background.
   - **Workload Estimation**: **Small (S)** – Estimated **1-4 hours**.

3. **Distinguish Savings and Personal Accounts**:
   - **Assigned to**: Khye
   - **Due by**: 23/09/2024
   - **Description**: Ensure savings and personal accounts are clearly distinguished, adding features like interest rates for savings accounts and restrictions on bill payments.
   - **Workload Estimation**: **Medium (M)** – Estimated **4-8 hours**.

4. **Credit Account**:
   - **Assigned to**: Khye
   - **Due by**: 23/09/2024
   - **Description**: Add a credit account that interacts with the credit card for more realistic financial simulations.
   - **Workload Estimation**: **Medium (M)** – Estimated **4-8 hours**.

5. **Download Statement Time Filter**:
   - **Assigned to**: Fredrick
   - **Due by**: 23/09/2024
   - **Description**: Add functionality to filter and download account statements by month.
   - **Workload Estimation**: **Small (S)** – Estimated **1-4 hours**.

6. **Default Transaction History Reflect on Account Balance**:
   - **Assigned to**: Fredrick
   - **Due by**: 23/09/2024
   - **Description**: Ensure that the default transaction history accurately reflects account balances.
   - **Workload Estimation**: **Small (S)** – Estimated **1-4 hours**.

7. **Inbox Page**:
   - **Assigned to**: Sam
   - **Due by**: 23/09/2024
   - **Description**: Complete the Inbox page with backend integration.
   - **Workload Estimation**: **Medium (M)** – Estimated **4-8 hours**.

8. **Card Payment Functionality**:
   - **Assigned to**: Khye
   - **Due by**: 25/09/2024
   - **Description**: Implement card payment functionality to ensure users can pay bills using their credit or debit cards.
   - **Workload Estimation**: **Medium (M)** – Estimated **4-8 hours**.

9. **Recurring and Scheduled Payments**:
   - **Assigned to**: Seth
   - **Due by**: 30/09/2024
   - **Description**: Implement cron jobs to handle recurring payments and scheduled bill payments, as well as updating overdue bills.
   - **Workload Estimation**: **Medium (M)** – Estimated **4-8 hours**.

10. **Creating and Assigning Bills**:
    - **Assigned to**: Khye & Aidan
    - **Due by**: 04/10/2024
    - **Description**: Develop functionality for creating bills and assigning them to users.
    - **Workload Estimation**: **Large (L)** – Estimated **9-16 hours**.

11. **Admin Dashboard**:
    - **Assigned to**: Fredrick
    - **Due by**: 04/10/2024
    - **Description**: Build a static version of the admin dashboard, with functionality to be added later.
    - **Workload Estimation**: **Medium (M)** – Estimated **4-8 hours**.

12. **Additional Funds Page**:
    - **Assigned to**: Sam
    - **Due by**: 04/10/2024
    - **Description**: Build the Additional Funds page, allowing administrators to add funds to user accounts.
    - **Workload Estimation**: **Medium (M)** – Estimated **4-8 hours**.

13. **Default Preset Page**:
    - **Assigned to**: Fredrick
    - **Due by**: 04/10/2024
    - **Description**: Develop the Default Preset Page to allow administrators to preset user account settings.
    - **Workload Estimation**: **Large (L)** – Estimated **9-16 hours**.

14. **Deletion of Inactive Accounts**:
    - **Assigned to**: Seth
    - **Due by**: 04/10/2024
    - **Description**: Implement functionality to automatically delete accounts that have been inactive for 10 weeks.
    - **Workload Estimation**: **Medium (M)** – Estimated **4-8 hours**.

15. **Footer**:
    - **Assigned to**: Aidan
    - **Due by**: 23/09/2024
    - **Description**: Add a footer that clarifies the site is a simulation, providing important legal and informational details.
    - **Workload Estimation**: **Small (S)** – Estimated **1-4 hours**.

16. **More Test Cases**:
    - **Assigned to**: Everyone
    - **Due by**: 25/09/2024
    - **Description**: Continue adding test cases to ensure all functionality works as expected and no major bugs exist.
    - **Workload Estimation**: **Ongoing** – Contributions by all team members.

## Conclusion

Sprint 5 is crucial for refining the application based on client feedback while completing core banking pages like **Inbox** and **Card Payments**. Additionally, the team will begin work on the admin system, focusing on static page development and adding functionality where possible. The **2-week sprint** duration allows the team to address these tasks comprehensively and make significant progress toward a polished product.
