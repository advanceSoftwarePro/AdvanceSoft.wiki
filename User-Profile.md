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
##  **1. Wishlist Management**
* **Endpoint:** POST /api/wishlist
* **Description:** Users can add items to their wishlist using this endpoint. The application checks for duplicates before adding the item, ensuring a user can save an item only once.

* **Input Fields:**
> **Item ID:** The unique identifier of the item to be added to the wishlist.
* **Validation:**
> The application verifies that the item ID exists in the database.
> Checks if the item is already in the user's wishlist to prevent duplicates.

***

* **Endpoint:** GET /api/wishlist
* **Description:** Users can retrieve all items in their wishlist using this endpoint. The application fetches the wishlist items associated with the authenticated user.

* **Response Data:**
> **Items List:** An array of items saved in the user's wishlist, including item details such as name, description, and price.

***

* **Endpoint:** DELETE /api/wishlist/
* **Description:** Users can remove an item from their wishlist using this endpoint. The application verifies ownership before deletion.

**Parameters:**
>  **Item ID:** The unique identifier of the item to be removed from the wishlist.
 * **Validation:**
>  The application checks if the item exists in the user's wishlist before deletion.

***

## **2. Favorites Management**
* **Endpoint:** POST /api/favorites
* **Description:** Users can add items to their favorites using this endpoint. The application checks for duplicates to ensure that each item can only be favorited once.

* **Input Fields:**
> **Item ID:** The unique identifier of the item to be added to favorites.
* **Validation:**
> The application verifies that the item ID exists in the database.
> Checks if the item is already in the user's favorites to prevent duplicates.

***

* **Endpoint:** GET /api/favorites
* **Description:** Users can retrieve all items in their favorites using this endpoint. The application fetches the favorite items associated with the authenticated user.

* **Response Data:**
> **Items List:** An array of items saved in the user's favorites, including item details such as name, description, and price.

***

* **Endpoint:** DELETE /api/favorites/
* **Description:** Users can remove an item from their favorites using this endpoint. The application verifies ownership before deletion.

* **Parameters:**
> **Item ID:** The unique identifier of the item to be removed from favorites.
* **Validation:**
> The application checks if the item exists in the user's favorites before deletion.

***

## **3. Rating Management**
* **Endpoint:** POST /api/ratings
* **Description:** Users can submit a rating for an item using this endpoint. The application validates the rating to ensure it is within the acceptable range and prevents self-rating.

* **Input Fields:**
> **Item ID:** The unique identifier of the item being rated.
> **Rating:** The numerical rating given to the item, must be between 1 and 5.
* **Validation:**
> The application checks if the user is rating themselves and prevents it.
> Ensures the rating value is between 1 and 5.

***

* **Endpoint:** GET /api/ratings/
* **Description:** Users can retrieve all ratings given by a specific user using this endpoint. The application fetches the ratings associated with the specified user ID.

* **Response Data:**
> **Ratings List:** An array of ratings submitted by the user, including item details and the rating score.

***

* **Endpoint:** PUT /api/ratings/
* **Description:** Users can update their existing rating for an item using this endpoint. The application ensures the new rating is valid and checks authorization.

* **Parameters:**
> **Rating ID:** The unique identifier of the rating to be updated.
> **New Rating:** The updated numerical rating, must be between 1 and 5.
* **Validation:**
> The application checks if the new rating value is valid and ensures the user has authorization to update.

***

* **Endpoint:** DELETE /api/ratings/
* **Description:** Users can delete their rating for an item using this endpoint. The application verifies ownership before deletion.

* **Parameters:**
> **Rating ID:** The unique identifier of the rating to be deleted.
* **Validation:**
> The application checks if the rating exists and belongs to the authenticated user.

***

## **4. Account Deactivation** 
* **Endpoint:** PUT /api/account/deactivate
* **Description:** Users can deactivate their accounts. This updates the account status to 'Deactivated' and sets a deactivation date. The account will be deleted if not reactivated within one month.

* **Response Data:**
> **Success Message:** Indicates successful deactivation.
> **Error Message:** User not found or account already deactivated.

***

## **5. Account Reactivation**
* **Endpoint:** PUT /api/account/reactivate/
* **Description:** Users can reactivate their accounts if they are deactivated within the last month. This updates the account status back to 'Active'.

* **Response Data:**
> **Success Message:** Indicates successful reactivation.
> **Error Message:** User not found, account not deactivated, or reactivation period expired.

***

