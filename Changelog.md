
# Change Log

## Version 6 - Final Demo Deployment and Presentation Preparation
**Release Date**: Sprint 7 (Completed 22/10/2024)

### Overview
This version prepares the application for the final demo deployment, focusing on polishing, presentation preparation, and finalizing functionalities. The emphasis is on delivering a complete, user-ready product with all core features and a polished interface for client review.

### Key Features
- **Demo-Ready Deployment**: The application is polished and deployed with all essential functionalities for a seamless user experience.
- **Enhanced Inbox & Account Balance Updates**: Addressed sorting issues in account and transaction presets and implemented the ability to edit user passwords.
- **Polished Presentation Materials**: Created presentation script, slides, and flow to effectively demonstrate project highlights and achievements.
- **UI/UX Improvements**: Restyled admin pages, improved pagination, and fixed bugs related to account and card sorting.

### Key Changes
- feature development from user story [demo-ready deployment, enhanced inbox & account balance updates]
- feature development from user story [UI/UX improvements: polished admin pages and final pagination adjustments]
- feature development from user story [final presentation materials: script, slides, flow]
- bugfix at user story [sorting issues in account presets and admin dashboard]
- feature development from user story [interactive QR codes for presentation engagement]

### Improvements
- **Interactive Presentation Elements**: QR codes and resource videos added to enhance presentation engagement and usability.
- **Final Bug Fixes and Polishing**: Addressed critical issues and refined UI consistency for an improved client demonstration.

### Known Issues
- **Pending Inbox Notifications**: Inbox notifications for scheduled and recurring payments will need further work post-demo.
- **Late-Stage Bug Fixes**: Last-minute bugs in admin dashboard and account management were managed, but further proactive testing was noted as an improvement area for future projects.

---

## Version 5 - Complete Admin Functionality and Demo Deployment Preparation
**Release Date**: Sprint 6 (Completed 11/10/2024)

### Overview
This version finalizes all admin functionalities, addresses remaining client feedback, and prepares the application for a demo deployment. The focus is on ensuring a polished, user-ready product with seamless admin controls and improved user experience.

### Key Features
- **Admin User Management**: Fully functional Admin Dashboard with options to manage user accounts, transactions, and presets.
- **Auto Deletion of Inactive Accounts**: Inactive accounts are now automatically deleted after 10 weeks, aiding in user data management.
- **Polishing and Bug Fixes**: UI consistency improvements and major bug fixes for validation, zero-transaction issues, and general app stability.
- **Schedule and Recurring Payments**: Enhanced support for scheduled and recurring payments, though inbox notifications are still pending.

### Key Changes
- feature development from user story [fully functional admin dashboard, user management enhancements]
- feature development from user story [auto-delete for inactive accounts]
- feature development from user story [scheduled & recurring payment support]
- bugfix at user story [zero-transaction validation]
- bugfix at user story [UI consistency improvements and stability fixes]

### Improvements
- **Increased UI Consistency**: Ensured a visually cohesive experience across all admin pages and polished the main user interface.
- **Test Case Expansion**: Additional test cases for newly added features and bug fixes.

### Known Issues
- **Incomplete Inbox Notifications for Scheduled Payments**: Inbox notifications for scheduled and recurring payments remain partially implemented.
- **Limited Time for Final Bug Fixes**: Some critical bug fixes were delayed, pushing additional testing needs to the next sprint.

---

## Version 4 - Addressing Client Feedback and Expanding Admin Functionality
**Release Date**: Sprint 5 (Completed 04/10/2024)

### Overview
This version focuses on enhancing user experience by addressing client feedback, polishing existing features, and expanding admin functionalities. Key banking pages like Inbox and Card Payments are completed, with significant progress made on the admin system, though some functionality is still pending.

### Key Features
- **Client Feedback Updates**: Improved text readability, differentiated account types, updated authentication, and added a footer for clarity.
- **Inbox Page**: Fully functional Inbox with notifications for user actions.
- **Card Payment Functionality**: Users can now pay bills using card payment options.
- **Admin Dashboard & Bill Management**: Admin users can create and assign bills and manage user accounts with preset options.
- **Recurring and Scheduled Payments**: Implemented cron jobs to handle recurring payments and manage overdue bills automatically.

### Key Changes
- feature development from user story [feedback-driven updates: text readability, account distinctions, footer]
- feature development from user story [fully functional inbox page]
- feature development from user story [card payment functionality]
- feature development from user story [admin dashboard and bill management]
- feature development from user story [scheduled & recurring payment cron jobs]
- bugfix at user story [UI consistency across pages]

### Improvements
- **Admin Features**: Major strides in admin system development, with key static admin pages added and partially functional for user management.
- **Enhanced Testing**: Additional test cases added, though ongoing improvements in testing coverage are planned for future versions.

### Known Issues
- **Partially Functional Admin Dashboard**: Some admin dashboard functionalities are still in progress.
- **Testing and Bug Fixes**: Testing coverage was expanded but identified additional bugs requiring attention in future sprints.

---

## Version 3 - Core Functionality and Deployment Preparation
**Release Date**: Sprint 4 (Completed 20/09/2024)

### Overview
This version marks the first client-facing deployment of the application. Key functionalities for BPAY, Bills, and Cards are finalized, with an emphasis on user experience improvements and debugging. CI/CD pipelines are set up for streamlined deployment.

### Key Features
- **BPAY and Bills Functionality**: Enabled bill payments, user-specific reference numbers, partial payments, and bill scheduling.
- **Card Page Dynamic Integration**: Users can view and interact with their saved card information (card numbers, CVCs, etc.).
- **Polishing and UI Improvements**: Enhanced styling and user-friendly navigation on the Dashboard, Transaction History, and Landing Pages.
- **Login/Logout Button Update**: Visual cues based on user authentication state.
- **Save Biller Functionality**: Billers can now be saved upon user creation, with unique reference numbers.
- **Deployment Setup**: Initial deployment on Vercel with GitHub Actions CI/CD integration for seamless updates.

### Key Changes
- feature development from user story [BPAY, Bills, and card integration]
- feature development from user story [dynamic card page and user authentication]
- feature development from user story [save biller functionality]
- bugfix at user story [UI inconsistencies]
- feature development from user story [Vercel deployment setup with CI/CD pipeline]

### Improvements
- **Bug Fixes**: Fixed minor UI inconsistencies and resolved navigation issues.
- **Initial Test Cases**: Limited test cases implemented for early bug identification; additional tests to be added in subsequent versions.

### Known Issues
- **Testing Delays**: Testing for deployment took longer than expected due to limited initial test cases; future sprints to focus on comprehensive test development.
- **Incomplete Inbox and BPAY Functionality**: The Inbox page uses mock data, and some additional bill payment features remain to be polished for full integration.

---

## Version 2 - UI Enhancements and Backend Integration Preparation
**Release Date**: Sprint 3 (Completed 13/09/2024)

### Overview
This version introduces core banking pages with preliminary backend connections, laying the foundation for full functionality. Integration between the frontend and backend begins, setting up user interactions for account management and transactions.

### Key Features
- **Functional Dashboard**: Users can view key banking information on a completed and fully integrated dashboard.
- **Transaction Pages**: PayAnyone and Transfer Funds pages are completed and fully functional.
- **Page Styling for BPAY, Inbox, View Bills, and Card**: Core UI styling for additional banking pages with partial backend integration.
- **About Us Page**: Informative and styled About Us page added as requested by the client.

### Key Changes
- feature development from user story [dashboard and transaction functionality]
- feature development from user story [page styling for BPAY, Inbox, and View Bills]
- feature development from user story [initial backend integration for transaction history]
- bugfix at user story [navigation and UI adjustments]
- feature development from user story [About Us page for client information]

### Improvements
- **Backend Integration Preparation**: Initial backend integration for some pages, including the Transaction History page and Dashboard, providing partial backend data for UI testing and user interaction.

### Known Issues
- **Incomplete Backend Integration**: BPAY, Inbox, View Bills, and Card pages require further integration with the backend to provide real-time data.
- **Communication Challenges**: Integration delays due to unclear requirements between frontend and backend; processes for integration to be improved in upcoming sprints.

---

## Version 1 - Initial Setup and UI Development
**Release Date**: Sprint 2 (Completed 30/08/2024)

### Overview
The initial version focuses on foundational setup and core UI components, establishing the basic structure of the application. This release includes initial user interface designs and preliminary backend configurations to support future integration with the frontend.

### Key Features
- **Basic Account Management UI**: Developed landing, sign-in, sign-up, dashboard, and transaction history pages.
- **User Authentication**: Setup basic authentication with a connection to Supabase for user login.
- **Backend Configuration**: Database setup and authentication configuration on Supabase, establishing data structures to support future feature development.
- **Project Documentation**: Initial setup of the project documentation on GitHub, including basic user stories and the Do-Be-Feel list for project vision alignment.

### Key Changes
- feature development from user story [basic account management UI, landing, sign-in/sign-up, dashboard, transaction history]
- feature development from user story [user authentication with Supabase]
- feature development from user story [project documentation setup on GitHub]
- bugfix at user story [project wiki organization]
- feature development from user story [Do-Be-Feel and user stories for alignment]

### Known Issues
- **Unfinished Pages**: Main bank UI and other core functionality pages are still in progress and not connected to the backend.
- **Basic Testing Only**: Limited test cases at this stage; a more robust testing framework to be implemented in later versions.
