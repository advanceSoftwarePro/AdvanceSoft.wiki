## Overview
In addition to the **admin**, our application provides two main user roles: **owner** and **renter**, each with unique registration processes to fit their needs. Owners must make a payment to complete their registration, as they benefit directly from listing items and earning from rentals. Renters, on the other hand, can register for free and begin exploring items to rent.
***
## User Roles and Registration Process🪪
### **Owner Registration**💸
The owner registration process includes a mandatory payment to ensure that only committed owners list items. This process is set up as follows:

1. **Email Verification**: Once owners enter their registration details, they are required to verify their email address. This step ensures that the registered email is authentic and accessible, adding a layer of security and reliability to the registration process.

2. **Registration with Payment Requirement**: Owners are required to pay a fee during registration. This payment acts as a confirmation of the owner’s commitment to the platform, where they gain access to features like item listings and direct interactions with renters.

3. **Payment Processing**: Owners cannot fully register until their payment has been processed and confirmed through **Stripe**. This restriction prevents unverified or unpaid accounts from listing items, keeping the platform’s offerings reliable and secure.

4. **Finalizing Registration**: Upon successful payment and verification, the owner’s account is activated. They can now access owner-specific features, including listing items for rent and managing rentals.

### **Renter Registration**🙋🏻‍♂️
The renter registration process is simpler, with no payment required. It includes:

1. **Free Registration**: Renters can sign up without any financial commitment, making it easy to join the platform and encouraging user growth.

2. **Email Verification**: Like owners, renters must verify their email to validate their account. This ensures that each renter can receive updates, notifications, and any communication regarding their rentals.

3. **Access to Renting Features**: Once verified, renters can log in to browse items, initiate rentals, and communicate with owners.


***
## Authentication Features🛡️🔐
### **Password Management**
* **Password Hashing**: The `hashPassword` function uses bcrypt to hash passwords, which adds a layer of security to prevent plain-text password exposure. This ensures that even if the database is compromised, user passwords are encrypted.

* **Password Complexity Validation**: For changing passwords, the `validateChangePassword` function ensures the new password meets certain complexity requirements (minimum length of 6, contains at least one uppercase letter, lowercase letter, and a digit). This helps prevent weak passwords, enhancing security.

* **Password Confirmation**: In the change password feature, the `confirmPassword` validation checks that the user confirms their new password correctly, reducing potential errors and securing the process.

 ### **JWT Token-Based Authentication**
* **Token Generation and Verification**: Both `generateVerificationToken` and `generateResetToken` create JSON Web Tokens (JWT) for email verification and password reset. These tokens expire after a set time (1 day for verification, 1 hour for reset), which prevents unauthorized access.

* **Token Validation**: The `verifyToken` function checks if a token is valid and retrieves the email from the payload if it is, ensuring token integrity and user authenticity during account-related actions.

 ### **Email Verification and Password Reset**
* **Nodemailer for Sending Emails**: The `sendVerificationEmail` and `sendResetPasswordEmail` functions send emails to the user’s email address with links for verification and password reset. These links are time-sensitive and help validate ownership of the email address.

* **Link Expiration**: The tokens for email verification and password reset have short lifespans (1 day and 1 hour respectively). This limits the risk of unauthorized access if a token is intercepted.

### **Token Blacklisting**
* **Blacklist Mechanism**: Tokens are checked against the TokenBlacklist to see if they’ve been invalidated, such as after logging out. This prevents access with old tokens and enforces a re-login for added security.

* **Automated Expired Token Cleanup**: The `cleanExpiredTokens` function runs daily to remove outdated tokens from the blacklist. This keeps the system efficient and prevents a buildup of unnecessary data.

### **User Registration and Profile Validation**
* **Registration Validation with Joi**: The `validateRegister` function uses Joi to validate registration fields, enforcing rules like minimum name length, valid email format, password presence, and appropriate role selection. Role-specific checks (e.g., ‘Owner’ requiring confirm) add extra control over the signup process.

* **Profile Update Validation**: `validateUserProfile` ensures user profile updates meet the necessary format, including email normalization and phone number format checking. It also enforces proper URL structure for profile picture links, while gender and date of birth fields are restricted to appropriate values.

### **Image File Validation**
* **File Type Checking**: The `validateImageFile` function restricts uploaded profile pictures to common image formats (.jpg, .jpeg, .png, .gif). This prevents unsupported or malicious files from being uploaded, protecting the server.

### **Error Handling and Feedback**
* **User Feedback on Validation Errors**: The validators provide user feedback with custom messages if any input is invalid. This helps users understand required corrections, improving their experience while keeping security standards high.

* **Error Logging**: In cases like email sending failure, detailed error messages are logged. This can help administrators troubleshoot issues without compromising user data.


These authentication and validation features together create a robust security layer that not only prevents unauthorized access but also provides users with a secure and reliable experience.
***









 

 

