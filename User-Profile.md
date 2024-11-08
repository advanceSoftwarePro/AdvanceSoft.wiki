## User Profile Feature Overview📋
The User Profile feature serves as a fundamental element of our application, allowing users to manage their personal information, account settings, and preferences. It enhances user engagement and ensures a streamlined and secure experience when interacting with the application.


***
## Core Functionalities🎯
###  1. **User Profile Retrieval**
* **Endpoint**: `GET /api/profile`
* **Description**: Users can retrieve their profile details using this endpoint. The application fetches data from the database based on the user’s ID, which is obtained from the authentication token.
* **Response Data**:
> * **Full Name**: Displays the user's registered name.
> * **Email Address**: Shows the primary email associated with the account.
> * **Phone Number**: Displays the user's contact number.
> * **Address**: Presents the physical address linked to the account.
> * **Profile Picture**: Displays the user's uploaded photo or a default image if none is set.
> * **User Rating**: Shows the user’s rating, reflecting feedback from other users.
> * **Role**: Indicates the user's role within the application (e.g., admin, renter).

### **2. User Profile Editing**
* **Endpoint**: `PUT /api/profile`
* **Description**: Users can update their profile information using this endpoint. This includes modifications to personal details and the option to upload a new profile picture.
* **Input Fields**:
> * **Full Name**: Editable field for the user’s name.
> * **Email Address**: Editable field for the user’s email; email validation is performed to ensure uniqueness.
> * **Phone Number**: Editable field for the user's contact number.
> * **Address**: Editable field for the user's physical address.
> * **Profile Picture**: File upload for users to change their profile picture.
* **Validation**:
> * Email uniqueness is checked against existing records in the database to prevent conflicts.
> * Required fields are validated to ensure data integrity.

### **3. Password Management**
* **Endpoint**: `PUT /api/profile/change-password`
* **Description**: This functionality allows users to securely change their passwords.
* **Input Fields**:
> * **Old Password**: User’s current password for verification.
> * **New Password**: User’s desired new password, which must meet specific complexity criteria (e.g., minimum length, inclusion of special characters).
> * **Confirm Password**: A field to confirm the new password matches the previous entry.
* **Validation**:
> * The old password is verified against the stored hashed password.
> * Password confirmation is checked to ensure both entries match.

***
## Additional Features➕  


