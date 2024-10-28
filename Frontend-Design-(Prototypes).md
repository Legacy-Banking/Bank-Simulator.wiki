# Main Website
The following page is a compilation of the designs located on the team [Figma page](https://www.figma.com/design/tLgStoL4TO9wtZyUiRh9XG/Prototyping-LearntoBank?node-id=240-683&t=eNW2AMIbnksY5cfi-1).
### `Home Page`
<img width="1438" alt="Screenshot 2024-10-22 at 8 39 56 PM" src="https://github.com/user-attachments/assets/79cb2aff-6067-40f0-8c26-71fd19c9ecd3">

- Simple Top Navigation Bar 
- Clear Login and Signup Buttons
- Consists three links to different pages at the bottom
### `Login Page`
![image](https://github.com/user-attachments/assets/aabd69d1-64f8-460c-aee1-3e583c61c84d)
- Login using a unique username and password
- Signup link at the bottom that redirects to Sign Up page
### `Signup Page`
![image](https://github.com/user-attachments/assets/b1469b9c-f088-4413-a893-75e873856d0f)
- Users can choose to enter their email (optional)
### `About Us Page`
![image](https://github.com/user-attachments/assets/e4ac27bb-f4ba-4962-9895-1ba2fc30f988)
- Brief overview of the main purpose of the website
### `Dashboard Page`
<img width="1438" alt="Screenshot 2024-10-22 at 8 46 54 PM" src="https://github.com/user-attachments/assets/84851a03-52e3-462e-8a37-2289a4bc9b63">

- There will be two Default Accounts when an account is created
- The dashboard is a clear way to see balances and details about accounts
- Users can click on tab to view more information about the account. This will redirect them into the transaction history page
### `Transaction History Page`
![image](https://github.com/user-attachments/assets/81962040-bf6b-416b-b112-c7ba79815873)
- There will be some default transactions already loaded when an account is created
- Highlighted rows indicate a significant transaction
- Colors represent a positive or negative transaction
- Top right, there's a drop down menu where users can select the account they want to view
- Users are able download a pdf of transaction history using the button above the table
- Users can click on a transaction to view more details about it. They can also download the specific receipt of that transaction
### `Transfer Funds Page`
![image](https://github.com/user-attachments/assets/939df4bf-e2ed-4a5f-a974-019d746f0606)
- Users are able to transfer funds from one of their account to another
- "Select Account" is a dropdown menu to see their accounts
### `Pay Anyone Page`
![image](https://github.com/user-attachments/assets/dcf419d6-e9a8-4ee8-98d4-dcfcb8b27a5c)
- Users are able to pay anyone in the LearntoBank system
- User enters the recipient BSB and Account number to pay
### `BPAY page`
![image](https://github.com/user-attachments/assets/75bd57dc-3932-4917-89fa-22c57ed84217)
![image](https://github.com/user-attachments/assets/9fd4048d-fd11-4132-97ff-6e005b8c0bac)
- Users can either select a biller from a default list or enter the details manually
- User can choose to save the billers information
- If users select a saved biller, it's information will be automatically filled out
- User can choose which account they would like to pay from and enter the amount
- Users can scroll down the page to continue the payment process
- Users can select to pay now, schedule payment or a recurring payment
- Users can enter the date manually or click the calendar icon which then pops up a calendar where they can select the date
### `View Bills Page`
![image](https://github.com/user-attachments/assets/aed6c5bc-5a91-4653-ae36-7cbaa686aa4e)
- Users check their upcoming, pending, paid and overdue bills
- Users can view more information about each bill by click on it
- Users are able to view the Biller's icon (grey circle beside biller name)
### `Bills Invoice Section`
<img width="1440" alt="Screenshot 2024-10-22 at 8 42 59 PM" src="https://github.com/user-attachments/assets/db61c860-9892-40c6-b2ca-1e251da472cd">

- Users are able to view the bill invoice slip corresponding to the bills assigned to them 
- Important details of the bill invoice: Biller Name, Invoice Number, Reference Number, Total Amount due 
### `Inbox Page`
![image](https://github.com/user-attachments/assets/3277dea4-dfdf-42f7-b419-5c299bbb34e5)
- When a new payment has been received or billed, it will notify the user and be placed in the inbox
- Read messages are grey and unread are highlighted white
- Users can get more information by clicking on the corresponding message
### `Inbox Message`
<img width="1439" alt="Screenshot 2024-10-22 at 8 44 13 PM" src="https://github.com/user-attachments/assets/58dec1fb-3722-45d5-b186-2dc61cf6d26b">

- Users can click onto one of the inbox messages to view its message information 
- Message includes the bill information status, option to either view the bill or pay it directly 
### `Cards`
<img width="1440" alt="Screenshot 2024-10-22 at 8 49 20 PM" src="https://github.com/user-attachments/assets/ff897817-1876-4b66-86e3-2bf69ffa2d7c">

- Users are able to view all of their cards details here 

# Admin System
### `Admin Dashboard`
![image](https://github.com/user-attachments/assets/6a043caf-a563-4a77-99e3-1aa1c1015e07)
![image](https://github.com/user-attachments/assets/580e2869-afe9-4f79-be5b-8fce65812fcf)
![image](https://github.com/user-attachments/assets/2a9da98d-e62e-41cf-9447-5d63294d900a)
- With an admin account, admin can view information about student accounts
- There is a side navigation bar to go to the different admin pages
- Admin can delete or update password of an account using the action icons on the right
### `Default Presets`
![image](https://github.com/user-attachments/assets/81d8cf1f-c477-4427-8456-6cfe74d3fa0e) 
![image](https://github.com/user-attachments/assets/5675b52b-cf37-44c6-8c07-9e55ed7c2085)
- With an admin account, admin can edit default presets 
- There are 3 types of presets: Accounts, Transaction and Billers. These are tabs are located above the table.
  - Accounts: You can edit the number of accounts, balances of each account and the duration of inactive period before an account is automatically 
    deleted (Default is set to 2 accounts; personal and savings)
  - Transaction: You can edit, add, delete default transactions that all accounts have when an account is created
  - Billers: You can edit, add, delete default billers that are saved to all accounts
### `Admin Bills Page`
![image](https://github.com/user-attachments/assets/4a208f91-4fc6-49a8-a578-d85b940474f6)
- Admin will be first landed on this bills page where it shows the billers name 
- Admin can either delete the bill, assign or unassign a user
### `Bills Details`
![image](https://github.com/user-attachments/assets/1a8b7566-c538-4be0-920c-dba24c2a03ef)
- Admin can click into each of the billers to view its bill details 
- This includes the users that have been assigned to that specific bill, showing their payment status 
### `Create Bills`
![image](https://github.com/user-attachments/assets/57af4d1a-dd56-494a-b392-c56b461ef836)
- Create a bill by assigning it to a biller account and fill in the bill details
- After that, a new page will be prompted where admin can assign bills to selected or all accounts
### `Assign Bills`
![image](https://github.com/user-attachments/assets/b6be0894-ff05-4d5a-bdb8-30d423964a65)
- Click on the check boxes on the right to select accounts that you want to assign bills for
- Admin can search for specific accounts with the search bar
### `Unassign Bills`
![image](https://github.com/user-attachments/assets/df611cb2-ba65-4b3c-a3da-d4a646740205)
- Click on the check boxes on the right to select accounts that you want to unassign bills for
- Admin can search for specific accounts with the search bar
### `Additional Funds`
![image](https://github.com/user-attachments/assets/01f7a433-3851-4dbd-9578-8eea7ba8fe84)
- In the Admin Dashboard, Admin can give students money by selecting their account by opening the user sheet which has multiple accounts to transfer money
### `Content Management`
<img width="1439" alt="Screenshot 2024-10-22 at 8 50 14 PM" src="https://github.com/user-attachments/assets/1a550b33-a618-4f08-83f4-72d1029898f5">

- Admin can edit any content on the client side immediately 
