# Table of Contents

- [**Landing Page Tests**](#landing-page-tests)
- [**About Us Page Tests**](#about-us-page-tests)
- [**Root Navbar Tests**](#root-navbar-tests)
- [**Login Page Tests**](#login-page-tests)
- [**Sign-Up Page Tests**](#sign-up-page-tests)
- [**User Navbar Tests**](#user-navbar-tests)
- [**Dashboard Tests**](#dashboard-page-tests)
- [**Transaction History Tests**](#transaction-history-page-tests)
- [**Cards Page Tests**](#cards-page-tests)
- [**Transfer Funds Page Tests**](#transfer-funds-page-tests)
- [**Pay Anyone Page Tests**](#pay-anyone-page-tests)
- [**BPAY Form Tests**](#bpay-page-tests)
- [**View Bills Tests**](#view-bills-page-tests)
- [**Inbox Tests**](#inbox-page-tests)
- [**Admin Page Tests**](#admin-page-tests)


## **Landing Page Tests**

1. Landing page title rendering
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that the content embedding is fetched and rendered correctly on the landing page
* Setup: None
* Preconditions: None
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.10
* Number: TC 1.01

2. Landing page unauthorized user button rendering
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that unauthorized users see "Login" and "Sign up" buttons
* Setup: Render the landing page
* Preconditions: Unauthenticated user
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.13
* Number: TC 1.02
* Landing page authorized user button rendering

3. Test Type: Integration
* Execution Type: Automated
* Objective: Verify that authorized users see "Dashboard" button
* Setup: Render the landing page
* Preconditions: Authenticated user
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.13
* Number: TC 1.03

4. Landing page image rendering
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that the image renders the correct image (homecard.png)
* Setup: Render the landing page
* Preconditions: None
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.10
* Number: TC 1.04

5. Landing page link (Resources)
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that the "Resources" link redirects correctly
* Setup: Render the landing page
* Preconditions: None
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.10
* Number: TC 1.05

6. Landing page link image (Resources)
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that the page renders the correct image (demo.png)
* Setup: Render the landing page
* Preconditions: None
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.10
* Number: TC 1.06

7. Landing page link (Phishing)
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that the phishing link redirects correctly
* Setup: Render the landing page
* Preconditions: None
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.10
* Number: TC 1.07

8. Landing page link image (Phishing)
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that the page renders the correct image (phishing.png)
* Setup: Render the landing page
* Preconditions: None
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.10
* Number: TC 1.08

9. Landing page link (SeniorsIT)
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that the SeniorsIT link redirects correctly
* Setup: Render the landing page
* Preconditions: None
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.10
* Number: TC 1.09

10. Landing page link image (SeniorsIT)
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that the page renders the correct image (oldlady.png)
* Setup: Render the landing page
* Preconditions: None
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.10
* Number: TC 1.10

## **About Us Page Tests**

11. About us page image (Senior)
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that the page renders the correct image (senior.png)
* Setup: Render the about us page
* Preconditions: None
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.11
* Number: TC 2.01

11. About us page image (Khye)
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that the page renders the correct image (khye.png)
* Setup: Render the about us page
* Preconditions: None
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.11
* Number: TC 2.02

12.About us page image (Aidan)
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that the page renders the correct image (aidan.png)
* Setup: Render the about us page
* Preconditions: None
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.11
* Number: TC 2.03

13. About us page image (Sam)
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that the page renders the correct image (sam.png)
* Setup: Render the about us page
* Preconditions: None
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.11
* Number: TC 2.04

14. About us page image (Fred)
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that the page renders the correct image (fred.png)
* Setup: Render the about us page
* Preconditions: None
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.11
* Number: TC 2.05

15. About us page image (Seth)
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that the page renders the correct image (seth.png)
* Setup: Render the about us page
* Preconditions: None
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.11
* Number: TC 2.06

## **Root Navbar Tests**

16. Root pages unauthorized user navbar rendering
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that unauthorized users see the RootNavbar
* Setup: Render the landing page
* Preconditions: Unauthenticated user
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.10
* Number: TC 3.01

17. Root pages authorized user navbar rendering
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that authorized users see the SpecialNavbar
* Setup: Render the landing page
* Preconditions: Authenticated user
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.13
* Number: TC 3.02

18. Root navbar link (Home)
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that "Home" link redirects correctly
* Setup: Render a root page
* Preconditions: None
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.10
* Number: TC 3.03

19. Root navbar link (About Us)
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that "About Us" link redirects correctly
* Setup: Render a root page
* Preconditions: None
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.10
* Number: TC 3.04

20.Root navbar link (Resources)
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that "Resources" link redirects correctly
* Setup: Render a root page
* Preconditions: None
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.10
* Number: TC 3.05

21. Root navbar link (Log in)
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that "Log in" link redirects correctly
* Setup: Render a root page
* Preconditions: None
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.13
* Number: TC 3.06

22. Root navbar simulation warning
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that the simulation warning text is correctly rendered
* Setup: Render a root page
* Preconditions: None
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.10
* Number: TC 3.07

23. Special navbar simulation warning
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that the simulation warning text is correctly rendered for authenticated users
* Setup: Render a root page
* Preconditions: Authenticated user
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.13
* Number: TC 3.08

## **Login Page Tests**

24. Login form submission with valid credentials
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that the login form is submitted successfully with valid credentials
* Setup: The user owns an account registered in the database
* Preconditions: The user provides correct credentials
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.13
* Number: TC 4.01

25. Login form submission with invalid credentials
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that the login form is submitted unsuccessfully with invalid credentials
* Setup: The user owns an account registered in the database
* Preconditions: The user provides incorrect credentials
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.13
* Number: TC 4.02

26. Rendering error message on invalid login
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that an error message is displayed for invalid login
* Setup: The user owns an account registered in the database
* Preconditions: The user provides incorrect credentials
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.13
* Number: TC 4.03

27. Login button loading state
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that the "Login" button displays the loading state when submitting
* Setup: The user owns an account registered in the database
* Preconditions: The user attempts to log in
* Time Constraint Max: 10 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.13
* Number: TC 4.04

28. Login page link (Sign Up)
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that the "Sign Up" button redirects the user to the sign-up page
* Setup: Render the login component
* Preconditions: User clicks on the "Sign Up" link
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.12
* Number: TC 4.05

## **Sign-Up Page Tests**

29. Sign-up form submission with empty username
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that a blank username prompts an error message
* Setup: Render the sign-up form
* Preconditions: User does not input a username
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.12
* Number: TC 5.01

30. Sign-up form submission with username longer than 245 characters
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that a long username prompts an error message
* Setup: Render the sign-up form
* Preconditions: User inputs a long username
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.12
* Number: TC 5.02

31. Sign-up form submission with empty password
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that a blank password prompts an error message
* Setup: Render the sign-up form
* Preconditions: User does not input a password
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.12
* Number: TC 5.03

32. Sign up form submission with password shorter than 6 characters
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that a short password prompts an error message
* Setup: Render the sign-up form
* Preconditions: User inputs a short password
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.12
* Number: TC 5.04

33. Sign up form submission with password longer than 72 characters
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that a long password prompts an error message
* Setup: Render the sign-up form
* Preconditions: User inputs a long password
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.12
* Number: TC 5.05

34. Valid sign-up form submission
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify successful signup creates a new account
* Setup: Render the sign-up form
* Preconditions: User inputs valid details
* Time Constraint Max: 10 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.12
* Number: TC 5.06

35. Sign-up page link (Login)
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that "Login" button redirects to login page
* Setup: Render the sign-up component
* Preconditions: User clicks "Login" link
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.13
* Number: TC 5.07


## **User Navbar Tests**

36. User navbar link (Dashboard)
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that "Dashboard" button redirects to dashboard
* Setup: User is authenticated
* Preconditions: "BankNavbar" component is rendered
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.13
* Number: TC 6.01

37. User navbar link (Transaction History)
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that "Transaction History" button redirects to transaction history
* Setup: User is authenticated
* Preconditions: "BankNavbar" component is rendered
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.06
* Number: TC 6.02

38. User navbar link (Cards)
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that "Cards" button redirects to cards page
* Setup: User is authenticated
* Preconditions: "BankNavbar" component is rendered
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.18
* Number: TC 6.03

39. User navbar link (Transfer & Pay)
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that "Transfer & Pay" button shows dropdown menu with options
* Setup: User is authenticated
* Preconditions: "BankNavbar" component is rendered
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.01
* Number: TC 6.04

40. User navbar link (Transfer funds)
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that "Transfer funds" button redirects to transfer funds page
* Setup: User is authenticated
* Preconditions: "BankNavbar" component is rendered
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.01
* Number: TC 6.05

41. User navbar link (Pay Anyone)
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that "Pay Anyone" button redirects to pay anyone page
* Setup: User is authenticated
* Preconditions: "BankNavbar" component is rendered
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.01
* Number: TC 6.06

42. User navbar link (BPAY)
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that "BPAY" button redirects to BPAY page
* Setup: User is authenticated
* Preconditions: "BankNavbar" component is rendered
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.02
* Number: TC 6.07

43. User navbar link (Bills)
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that "Bills" button redirects to bills page
* Setup: User is authenticated
* Preconditions: "BankNavbar" component is rendered
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.02
* Number: TC 6.08

44. User navbar link (Inbox)
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that "Inbox" button redirects to inbox page
* Setup: User is authenticated
* Preconditions: "BankNavbar" component is rendered
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.08
* Number: TC 6.09

45. User navbar link (Logo)
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that logo button redirects to landing page
* Setup: User is authenticated
* Preconditions: "BankNavbar" component is rendered
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.10
* Number: TC 6.10

46. User navbar link (Log Out)
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that "Log Out" button logs user out and redirects to landing page
* Setup: User is authenticated
* Preconditions: "BankNavbar" component is rendered
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.15
* Number: TC 6.11

47. User navbar log out user ID update
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that "Log Out" button updates the user ID to empty string
* Setup: User is authenticated
* Preconditions: "BankNavbar" component is rendered
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.15
* Number: TC 6.12

48. User navbar inbox notifications
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that notification number above inbox matches unread messages
* Setup: User is authenticated
* Preconditions: "BankNavbar" component is rendered
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.08
* Number: TC 6.13

49. User navbar simulation warning
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify simulation warning text is rendered under BankNavbar
* Setup: User is authenticated
* Preconditions: "BankNavbar" component is rendered
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.10
* Number: TC 6.14


## **Dashboard Page Tests**

50. Dashboard user ID
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify correct user ID is fetched and displayed
* Setup: Render the dashboard
* Preconditions: User is authenticated
* Time Constraint Max: 8 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.16
* Number: TC 7.01

51. Dashboard personal account BSB
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify correct personal account BSB is fetched and displayed
* Setup: Render the dashboard
* Preconditions: User is authenticated
* Time Constraint Max: 8 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.21
* Number: TC 7.02

52. Dashboard personal account number
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify correct personal account number is fetched and displayed
* Setup: Render the dashboard
* Preconditions: User is authenticated
* Time Constraint Max: 8 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.21
* Number: TC 7.03

53. Dashboard personal account balance
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify correct personal account balance is fetched and displayed
* Setup: Render the dashboard
* Preconditions: User is authenticated
* Time Constraint Max: 8 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.21
* Number: TC 7.04

54. Dashboard personal account link
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify "Personal Account" button redirects to transaction history
* Setup: Render the dashboard
* Preconditions: User is authenticated
* Time Constraint Max: 8 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.21
* Number: TC 7.05

55. Dashboard savings account BSB
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify correct savings account BSB is fetched and displayed
* Setup: Render the dashboard
* Preconditions: User is authenticated
* Time Constraint Max: 8 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.21
* Number: TC 7.06

56. Dashboard savings account number
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify correct savings account number is fetched and displayed
* Setup: Render the dashboard
* Preconditions: User is authenticated
* Time Constraint Max: 8 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.21
* Number: TC 7.07

57. Dashboard savings account balance
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify correct savings account balance is fetched and displayed
* Setup: Render the dashboard
* Preconditions: User is authenticated
* Time Constraint Max: 8 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.21
* Number: TC 7.08

58. Dashboard savings account link
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify "Savings Account" button redirects to transaction history
* Setup: Render the dashboard
* Preconditions: User is authenticated
* Time Constraint Max: 8 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.21
* Number: TC 7.09

59. Dashboard credit account balance
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify correct credit account balance is fetched and displayed
* Setup: Render the dashboard
* Preconditions: User is authenticated
* Time Constraint Max: 8 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.21
* Number: TC 7.10

60. Dashboard credit account link
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify "Credit Account" button redirects to transaction history
* Setup: Render the dashboard
* Preconditions: User is authenticated
* Time Constraint Max: 8 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.21
* Number: TC 7.11

61. Dashboard credit total balance
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify total balance is correctly calculated and rendered
* Setup: Render the dashboard
* Preconditions: User is authenticated
* Time Constraint Max: 8 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.21
* Number: TC 7.12

## **Transaction History Page Tests**

62. Transaction history account selection dropdown
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that all user's accounts appear in the dropdown and can be selected
* Setup: Render transaction history page
* Preconditions: Authenticated user
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.21
* Number: TC 8.01

63. Transaction history personal account details render
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that personal account details (BSB, account number, balance) are fetched and rendered correctly
* Setup: Render transaction history page
* Preconditions: Authenticated user and 'Personal Account' is selected from the dropdown menu
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.21
* Number: TC 8.02

64. Transaction history savings account details render
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that savings account details (BSB, account number, balance) are fetched and rendered correctly
* Setup: Render transaction history page
* Preconditions: Authenticated user and 'Savings Account' is selected from the dropdown menu
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.21
* Number: TC 8.03

65. Transaction history credit account details render
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that credit account details (Balance) are fetched and rendered correctly
* Setup: Render transaction history page
* Preconditions: Authenticated user and 'Credit Account' is selected from the dropdown menu
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.21
* Number: TC 8.04

66. Transaction history date selection
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that transactions are filtered within the selected timeframe and corresponding to the selected account
* Setup: Render transaction history page
* Preconditions: Authenticated user and a timeframe is selected
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.21
* Number: TC 8.05

67. Transaction history download statement
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that clicking the 'Download Statement' button results in downloading a PDF statement of the chosen account
* Setup: Render transaction history page
* Preconditions: Authenticated user
* Time Constraint Max: 10 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.07
* Number: TC 8.06

68. Transaction history significant change
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that significant transactions are highlighted correctly
* Setup: Render transaction history page
* Preconditions: Authenticated user
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.06
* Number: TC 8.07

69. Transaction history details
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that clicking a transaction opens a popup with transaction details
* Setup: Render transaction history page
* Preconditions: Authenticated user
* Time Constraint Max: 8 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.06
* Number: TC 8.08

## **Cards Page Tests**

70. Number of cards
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that all user-linked cards render on the page
* Setup: Render cards page
* Preconditions: Authenticated user
* Time Constraint Max: 8 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.18
* Number: TC 9.01

71. Card details (Card number)
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that the card number of each card is correctly fetched and rendered
* Setup: Render cards page
* Preconditions: Authenticated user
* Time Constraint Max: 8 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.18
* Number: TC 9.02

72. Card details (User ID)
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that the user ID of each card is correctly fetched and rendered
* Setup: Render cards page
* Preconditions: Authenticated user
* Time Constraint Max: 8 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.18
* Number: TC 9.03

73. Card details (Expiry date)
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that the expiry date of each card is correctly fetched and rendered
* Setup: Render cards page
* Preconditions: Authenticated user
* Time Constraint Max: 8 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.18
* Number: TC 9.04

74. Card details (CVV)
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that the CVV of each card is correctly fetched and rendered
* Setup: Render cards page
* Preconditions: Authenticated user
* Time Constraint Max: 8 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.18
* Number: TC 9.05

75. Card details (Type)
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that the correct card type is fetched and rendered
* Setup: Render cards page
* Preconditions: Authenticated user
* Time Constraint Max: 8 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.18
* Number: TC 9.06

76. Card max spending (Debit)
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that debit cards show linked personal account balance
* Setup: Render cards page
* Preconditions: Authenticated user
* Time Constraint Max: 8 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.21
* Number: TC 9.07

77. Card max spending (Credit)
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that credit cards show available credit balance
* Setup: Render cards page
* Preconditions: Authenticated user
* Time Constraint Max: 8 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.21
* Number: TC 9.08

## **Transfer Funds Page Tests**

78. Transfer funds from account dropdown
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that 'From Bank Account' dropdown shows all user's accounts
* Setup: Render transfer funds page
* Preconditions: Authenticated user
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.01
* Number: TC 10.01

79. Transfer funds to account dropdown
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that 'To Bank Account' dropdown shows all user's accounts
* Setup: Render transfer funds page
* Preconditions: Authenticated user
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.01
* Number: TC 10.02

80. Transfer funds form submission to the same account
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that transferring to the same account prompts an error message
* Setup: Render transfer funds page
* Preconditions: Authenticated user
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.01
* Number: TC 10.03

81. Transfer funds form submission with empty from account
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that empty from account prompts an error message
* Setup: Render transfer funds page
* Preconditions: Authenticated user
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.01
* Number: TC 10.04

82. Transfer funds form submission with empty to account
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that empty to account prompts an error message
* Setup: Render transfer funds page
* Preconditions: Authenticated user
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.01
* Number: TC 10.05

83. Transfer funds form submission with empty amount
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that empty amount prompts an error message
* Setup: Render transfer funds page
* Preconditions: Authenticated user
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.01
* Number: TC 10.06

84. Transfer funds form submission with insufficient balance
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that insufficient funds prompt an error message
* Setup: Render transfer funds page
* Preconditions: Authenticated user
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.01
* Number: TC 10.07

85. Transfer funds form submission with invalid amount
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that invalid amount prompts an error message
* Setup: Render transfer funds page
* Preconditions: Authenticated user
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.01
* Number: TC 10.08

86. Transfer funds form submission success
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify successful transfer creates a transaction and adjusts balances
* Setup: Render transfer funds page
* Preconditions: Authenticated user
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.01
* Number: TC 10.09

## **Pay Anyone Page Tests**

87. Pay anyone form submission with empty from account
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that no from account prompts an error message
* Setup: Render pay anyone page
* Preconditions: Authenticated user
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.01
* Number: TC 11.01

88. Pay anyone form submission with invalid BSB
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that invalid BSB prompts an error message
* Setup: Render pay anyone page
* Preconditions: Authenticated user
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.01
* Number: TC 11.02

89. Pay anyone form submission with invalid account number
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that invalid account number prompts an error message
* Setup: Render pay anyone page
* Preconditions: Authenticated user
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.01
* Number: TC 11.03

90. Pay anyone form submission with empty amount
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that empty amount prompts an error message
* Setup: Render pay anyone page
* Preconditions: Authenticated user
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.01
* Number: TC 11.04

91. Pay anyone form submission with invalid amount
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that invalid amount prompts an error message
* Setup: Render pay anyone page
* Preconditions: Authenticated user
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.01
* Number: TC 11.05

92. Pay anyone form submission success
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify successful payment creates a transaction and adjusts balances
* Setup: Render pay anyone page
* Preconditions: Authenticated user
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.01
* Number: TC 11.06

## **BPAY Page Tests**

93. BPAY form submission select biller
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that "Select Biller" dropdown contains all saved billers
* Setup: Render BPAY page
* Preconditions: Authenticated user
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.02
* Number: TC 12.01

94. BPAY form submission empty biller
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that empty biller prompts error messages
* Setup: Render BPAY page
* Preconditions: Authenticated user
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.02
* Number: TC 12.02

95. BPAY form submission empty from account
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that empty from account prompts an error message
* Setup: Render BPAY page
* Preconditions: Authenticated user
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.02
* Number: TC 12.03

96. BPAY form submission invalid amount
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that invalid amount prompts an error message
* Setup: Render BPAY page
* Preconditions: Authenticated user
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.02
* Number: TC 12.04

97. BPAY form submission success
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that valid BPAY submission creates a transaction and adjusts balances
* Setup: Render BPAY page
* Preconditions: Authenticated user
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.02
* Number: TC 12.05

98. BPAY form submission schedule payment empty date
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that empty date prompts an error message
* Setup: Render BPAY page
* Preconditions: Authenticated user
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.02
* Number: TC 12.06

99. BPAY form submission recurring payment empty frequency
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that empty frequency prompts an error message
* Setup: Render BPAY page
* Preconditions: Authenticated user
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.02
* Number: TC 12.07

100. BPAY form submission recurring payment empty date
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that empty start date prompts an error message
* Setup: Render BPAY page
* Preconditions: Authenticated user
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.02
* Number: TC 12.08

101. BPAY form submission recurring payment empty payment number
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that missing payment number prompts an error message
* Setup: Render BPAY page
* Preconditions: Authenticated user
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.02
* Number: TC 12.09

102. BPAY form submission recurring payment number of payments
* Test Type: Integrated
* Execution Type: Automated
* Objective: Verify that the correct type of scheduled payment is created
* Setup: Render BPAY page
* Preconditions: Authenticated user
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.02
* Number: TC 12.10

## **View Bills Page Tests**

104. View Bills Component Rendering
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that the View Bills component renders correctly and displays the header and table.
* Setup: Render the View Bills component.
* Preconditions: User is authenticated.
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.05
* Number: TC 13.01

105. Loading Spinner in View Bills
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that the loading spinner is displayed while bills are being fetched.
* Setup: Render the View Bills component before fetching data.
* Preconditions: User is authenticated.
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.05
* Number: TC 13.02

106. Pagination Functionality in View Bills
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that the pagination works correctly and displays the correct number of bills per page.
* Setup: Render the View Bills component with multiple bills.
* Preconditions: User is authenticated and multiple bills are available.
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.05
* Number: TC 13.03

## **Inbox Page Tests**

107. Inbox Component Rendering
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that the Inbox component renders correctly with messages.
* Setup: Render the Inbox component.
* Preconditions: User is authenticated.
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.08
* Number: TC 14.01

108. Loading Spinner in Inbox
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that the loading spinner is displayed while messages are being fetched.
* Setup: Render the Inbox component before fetching data.
* Preconditions: User is authenticated.
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.08
* Number: TC 14.02

109. Pagination Functionality in Inbox
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that the pagination works correctly in the Inbox component.
* Setup: Render the Inbox component with multiple messages.
* Preconditions: User is authenticated and multiple messages are available.
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.08
* Number: TC 14.03

110. Inbox Message Details
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that clicking on a message opens the message details.
* Setup: Render the Inbox component with messages.
* Preconditions: User is authenticated and has messages.
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 1.08
* Number: TC 14.04

## **Admin Page Tests**

111. Admin view accounts
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that the admin accounts page shows all the users with their total balance and their last login.
* Setup: Render the admin page.
* Preconditions: User is an admin.
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 2.02
* Number: TC 15.01

112. Admin view accounts
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that the admin accounts page shows all the users with their total balance and their last login.
* Setup: Render the admin page.
* Preconditions: User is an admin.
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 2.02
* Number: TC 15.02

113. Admin change password
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that the change password option changes the password of the user.
* Setup: Render the admin page.
* Preconditions: User is an admin.
* Time Constraint Max: 8 seconds
* Time Constraint Min: 2 seconds
* User Story: US 2.03
* Number: TC 15.03

114. Admin delete account
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that the account deletion option works.
* Setup: Render the admin page.
* Preconditions: User is an admin.
* Time Constraint Max: 8 seconds
* Time Constraint Min: 2 seconds
* User Story: US 2.02
* Number: TC 15.04

115. Admin add funds
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that the add funds option works.
* Setup: Render the admin page.
* Preconditions: User is an admin.
* Time Constraint Max: 8 seconds
* Time Constraint Min: 2 seconds
* User Story: US 2.01
* Number: TC 15.05

116. Admin search user
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that searching for a user will show the users who match the search input.
* Setup: Render the admin page.
* Preconditions: User is an admin.
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 2.02
* Number: TC 15.06

117. Admin preset options
* Test Type: Unit
* Execution Type: Automated
* Objective: Verify that presets page has the Accounts, Transactions and Billers preset tabs.
* Setup: Render the admin page.
* Preconditions: User is an admin.
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 2.03
* Number: TC 15.07

118. Admin account preset edit
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that the account presets can be edited to have different values.
* Setup: Render the admin page.
* Preconditions: User is an admin.
* Time Constraint Max: 8 seconds
* Time Constraint Min: 2 seconds
* User Story: US 2.02
* Number: TC 15.08

118. Admin account preset add/delete
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that the account presets can be added or deleted.
* Setup: Render the admin page.
* Preconditions: User is an admin.
* Time Constraint Max: 8 seconds
* Time Constraint Min: 2 seconds
* User Story: US 2.02
* Number: TC 15.09

119. Admin transaction preset edit
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that the transaction presets can be edited.
* Setup: Render the admin page.
* Preconditions: User is an admin.
* Time Constraint Max: 8 seconds
* Time Constraint Min: 2 seconds
* User Story: US 2.02
* Number: TC 15.10

119. Admin transaction preset add/delete
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that the transaction presets can be added or deleted.
* Setup: Render the admin page.
* Preconditions: User is an admin.
* Time Constraint Max: 8 seconds
* Time Constraint Min: 2 seconds
* User Story: US 2.02
* Number: TC 15.11

120. Admin biller preset edit
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that the biller presets can be edited.
* Setup: Render the admin page.
* Preconditions: User is an admin.
** Time Constraint Max: 8 seconds
* Time Constraint Min: 2 seconds
* User Story: US 2.02
* Number: TC 15.12

121. Admin biller preset add/delete
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that the biller presets can be added or deleted.
* Setup: Render the admin page.
* Preconditions: User is an admin.
* Time Constraint Max: 8 seconds
* Time Constraint Min: 2 seconds
* User Story: US 2.02
* Number: TC 15.13

122. Admin create bills
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that the new bills can be created.
* Setup: Render the admin page.
* Preconditions: User is an admin.
* Time Constraint Max: 8 seconds
* Time Constraint Min: 2 seconds
* User Story: US 2.03
* Number: TC 15.14

123. Admin bill preset
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that the bills can be set be preset.
* Setup: Render the admin page.
* Preconditions: User is an admin.
* Time Constraint Max: 5 seconds
* Time Constraint Min: 2 seconds
* User Story: US 2.04
* Number: TC 15.15

124. Admin bill assign
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that the bills can be assigned to users.
* Setup: Render the admin page.
* Preconditions: User is an admin.
* Time Constraint Max: 8 seconds
* Time Constraint Min: 2 seconds
* User Story: US 2.04
* Number: TC 15.16

125. Admin bill unassign
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that the bills can be unassigned to users.
* Setup: Render the admin page.
* Preconditions: User is an admin.
* Time Constraint Max: 8 seconds
* Time Constraint Min: 2 seconds
* User Story: US 2.04
* Number: TC 15.17

126. Admin bill delete
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that the bills can be deleted.
* Setup: Render the admin page.
* Preconditions: User is an admin.
* Time Constraint Max: 8 seconds
* Time Constraint Min: 2 seconds
* User Story: US 2.04
* Number: TC 15.18

127. Admin content management add
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that new content can be added.
* Setup: Render the admin page.
* Preconditions: User is an admin.
* Time Constraint Max: 8 seconds
* Time Constraint Min: 2 seconds
* User Story: US 2.02
* Number: TC 15.19

128. Admin content management edit
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that preexisting content can be edited.
* Setup: Render the admin page.
* Preconditions: User is an admin.
* Time Constraint Max: 8 seconds
* Time Constraint Min: 2 seconds
* User Story: US 2.02
* Number: TC 15.20

128. Admin content management delete
* Test Type: Integration
* Execution Type: Automated
* Objective: Verify that preexisting content can be deleted.
* Setup: Render the admin page.
* Preconditions: User is an admin.
* Time Constraint Max: 8 seconds
* Time Constraint Min: 2 seconds
* User Story: US 2.02
* Number: TC 15.21