# Sprint 4 Retrospective

**Date**: 20/09/2024  
**Attendees**:  
- Khye Shen Tan  
- Aidan Chong  
- Saite Guo  
- Fredrick Yang  
- Samuel Qi  

## Overview

Sprint 4 focused on finalizing the core features of the banking application and preparing it for the first client-facing deployment. The team successfully deployed the website with the intended features, including BPAY, Bills, and card functionality. While most tasks were completed, a few areas for improvement were identified, particularly around testing and bug fixing.

## Key Accomplishments

1. **Successful Deployment**:
   - The website was successfully deployed using Vercel, with CI/CD pipelines set up through GitHub Actions. This allowed the team to automate deployments and ensure that changes were integrated smoothly into the production environment.
   - **Outcome**: The deployment was smooth, and the team was able to meet the sprint goal of delivering a client-ready version of the application.

2. **BPAY and Bills Functionality**:
   - Although the full BPAY and Bills functionality was prioritized, the team made significant progress in integrating bills with user-specific reference numbers and ensuring users could manage and partially pay bills. Some additional features, such as bill scheduling, are still in development.
   - **Outcome**: BPAY and Bills are functional, though further polishing is needed for complete integration with all intended features.

3. **Card and Transaction Integration**:
   - The **Card Page** was dynamically integrated with the backend, allowing users to view card details. Transaction functionality was also linked, ensuring correct associations with user accounts.
   - **Outcome**: Card and transaction data is now properly fetched from the database, enhancing the functionality of the application.

4. **Polishing and Bug Fixes**:
   - Existing pages like the Dashboard, Transaction History, and Landing Pages were polished and tested for bugs, ensuring a smoother user experience.
   - **Outcome**: The pages are now user-friendly, but testing took longer than anticipated due to unexpected bugs that arose during the final stages.

## Challenges

1. **Polishing and Testing**:
   - One of the main challenges during Sprint 4 was the amount of time spent polishing and testing for bugs. This process took longer than expected, delaying the completion of other tasks. The team recognized that their initial test cases were not comprehensive enough to catch all the potential issues.
   - **Lesson Learned**: Moving forward, the team aims to improve their testing process by writing more thorough test cases to identify potential bugs earlier in the development cycle.

## Conclusion

Sprint 4 was a success, with the website being deployed and key features like BPAY, Bills, and card payments functioning as expected. However, the team encountered challenges related to testing and bug fixing, which they plan to address by improving their approach to writing test cases. By focusing on more comprehensive testing in future sprints, the team aims to avoid delays and ensure a smoother development process.
