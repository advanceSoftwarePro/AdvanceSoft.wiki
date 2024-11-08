
# **Category & Item Management System📂📦**

The **Category & Item Management System** organizes items within a structured hierarchy of categories, allowing for clear role-based management and intuitive navigation. Admins create and manage categories, item owners add and manage their items, and renters can explore categories, search for specific items, and view detailed item information.

---

## **Roles and Permissions🔑**

- **Admin**:
  - **Permissions**: Can create and manage categories only.
  - **Responsibilities**: Organizes the platform’s category structure by adding main and subcategories, such as **Electronics** or **Laptops**.

- **Item Owner**:
  - **Permissions**: Can add, update, delete, view, and filter items but cannot add or edit categories.
  - **Responsibilities**: Manages item listings within predefined categories, ensuring accurate and up-to-date item details.

- **Renter**:
  - **Permissions**: Can view categories, search for items, and access item details.
  - **Responsibilities**: Browses categories, filters items by specific criteria, and views detailed information about items to aid in decision-making.

---

## **Category Hierarchy 🌲**

The **Category System** uses a hierarchical structure with parent and subcategories, enabling users to navigate from broad groupings to specific categories:

### **Example Structure**
- **Electronics** ➔ **Laptops** ➔ **HP**
- **Sports Equipment** ➔ **Bicycles** ➔ **Mountain Bikes**

This tree-like organization, established by admins, makes it easier for renters to browse and item owners to categorize their listings effectively.

---

## **Admin Functionality: Adding Categories📂**

Admins have exclusive rights to create and manage the category structure, maintaining a consistent organization across the platform:

1. **Add Parent Categories**: High-level categories (e.g., **Electronics**).
2. **Add Subcategories**: Nested categories under a parent (e.g., **Laptops** under **Electronics**).

This structure helps renters find items more efficiently by narrowing down to specific categories.

---

## **Item Owner Functionality: Managing Items🛠️**

Item owners can manage their items but cannot alter categories. They can perform the following actions on their items within existing categories:

1. **Create Items**: Add new items with details such as title, description, price, condition, and availability.
2. **Update Items**: Modify existing items, including details like price or delivery options.
3. **Delete Items**: Remove items no longer available, ensuring their inventory remains current.
4. **Filter Items**: Find items within categories based on criteria like condition or price.

By allowing only item-related actions, owners maintain their listings while adhering to the platform’s category structure.

---

## **Renter Functionality: Exploring and Searching Items 🔍**

Renters can view categories, search for items, and access item details, making the platform easy to navigate and explore:

1. **Viewing Categories**:
   - **Access**: Renters can browse all categories and subcategories created by the admin.
   - **Purpose**: Helps renters find relevant categories quickly.

2. **Searching for Items**:
   - **Search by Title**: Renters can search for specific items by name within categories.
   - **Filter by Criteria**: They can filter items based on criteria like condition (new/used), price, and availability.

3. **Viewing Item Details**:
   - **Access**: Renters can click on an item to view its full details, including the title, description, daily price, security deposit, condition, availability status, and delivery options.
   - **Purpose**: Detailed information supports informed decision-making.

These functionalities help renters quickly locate and review items they’re interested in.

---

## **Interaction Between Categories and Items 🔄**

- **Organized Browsing**: Categories set by admins establish a structured browsing experience for renters, while items managed by owners populate each category with relevant listings.
- **Search and Filtering**: Renters can efficiently navigate items within categories, applying filters or directly searching by name to find items that meet their needs.

---

## **Error Handling🚫**

Error handling is implemented across all endpoints to ensure consistent responses:
- **403 Forbidden**: Returned if an unauthorized user attempts a restricted action (e.g., a renter attempting to add an item).
- **404 Not Found**: Returned if a requested category or item doesn’t exist.
- **500 Server Error**: Returned for unexpected server issues, maintaining feedback consistency.

---

## **Examples of Usage 💡**

1. **Admin Adds Categories**:
   - Admin creates **Electronics** as a parent category, with **Laptops** as a subcategory under it.

2. **Owner Adds Items in Categories**:
   - An owner lists an **HP Laptop** in the **Laptops** category, including details like price and availability.

3. **Renter Searches for an Item**:
   - A renter searches for “Mountain Bike” and filters results by condition to see only new bikes within their budget.

4. **Renter Views Item Details**:
   - Upon finding the desired item, a renter views detailed information on the item, like rental price, deposit, and availability.

---

The **Category & Item Management System** provides a clear division of roles, with admins managing the category structure, item owners listing and managing items, and renters browsing and searching within these categories. This structured approach ensures a smooth and intuitive user experience for all roles on the platform.