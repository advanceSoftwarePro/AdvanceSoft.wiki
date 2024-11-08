

## **Admin Responsibilities👩🏻‍💻✍🏻**

The Admin role is crucial for the management and smooth operation of the platform. Admins oversee tasks such as category organization, report generation, promotion management, accessing platform statistics, and enforcing security measures. This document outlines the responsibilities, workflows, tools, and external integrations that support the admin role.

---

### **1. Category Management📂➕**

Admins manage and organize categories, ensuring that items are well-organized and easy to find for users.

#### **Owner Requests for New Categories 👀➕**  
- **Purpose**: Allows owners to request new categories for unique items that don’t fit into existing ones.
- **Process**:
  1. **Owner Request📝**: Owners submit requests for new categories.
  2. **Admin Review🔍**: Admin reviews and evaluates these requests.
  3. **Category Creation📄**: Approved categories are added, enhancing organization and discoverability.

#### **Category Creation Workflow✨✔️**  
- **Route🛣️**: Admins access the `createCategory` route, restricted to admins.
- **Validation🔒**: The platform validates admin privileges to restrict access.
- **Database Update💾**: Approved categories are saved, ensuring a well-organized item database.

---

### **2. Report Generation📈📊**

Admins can generate various reports to gain insights into platform performance, user engagement, and revenue. These reports are available as downloadable PDF files and include charts and visual elements for easy data analysis.

#### **Types of Reports📑**  

1. **PDF Summary Report**  
   - **Purpose**: Provides a high-level overview of platform statistics, such as user counts and completed rentals.
   - **Link**: [View PDF Summary Report](https://drive.google.com/file/d/1jToDN2pS34Uh6QmDiKrIE_bFjEWsWD1n/view?usp=sharing)

2. **Revenue Report💰**  
   - **Purpose**: Summarizes revenue data, including total revenue, rental counts, and average revenue per rental.
   - **Link**: [View Revenue Report](https://drive.google.com/file/d/1S9yxqYKZgAahP3VfjUK_V8U4tV5Tg93j/view?usp=sharing)  
   - **Note**: Returns a PDF or data file with revenue insights.

3. **User-Specific Report👤**  
   - **Purpose**: Provides data on individual users, such as rental history, revenue contributions, and reviews.
   - **Link**: [Click to view User Report](https://drive.google.com/file/d/1sJCgcLyNxYgSn-qpjIhSBCqn9elM63n3/view) (Replace `:UserId` with the actual user ID)  
   - **Note**: This endpoint returns a PDF file specific to each user.

#### **Report Creation Process⚙️**  
- **Data Retrieval🛠️**: SQL queries or ORM methods gather relevant statistics.
- **Chart Generation📊**: The **QuickChart API** provides charts for visual data representation.
- **PDF Generation🖨️**: **PDFKit** is used to create structured PDFs with embedded charts.

---

### **3. Promotion Management🎉📢**

Admins can create and manage promotions to increase engagement, offering incentives like discounts or special offers.

#### **Promotion Creation Workflow**  
- **Route**: Admins access the `/create` route in the PromotionController.
- **Process**:
  1. **Define Promotion📋**: Admins specify details like title, discount, and dates.
  2. **Validation🔍**: Ensures promotion details are accurate and dates are valid.
  3. **Database Update💾**: The promotion is saved in the database and becomes active based on the specified dates.

**Purpose**: Promotions are a tool for driving engagement, attracting new users, and retaining existing ones.

---

### **4. Accessing Platform Statistics📊🖥️**

Admins have access to real-time statistics, allowing them to monitor platform health, engagement, and rental activities.

#### **Key Metrics📉**  
- **Total Users👥**: Current user count on the platform.
- **Total Rentals📦**: Total number of rentals processed.
- **Completed Rentals✅**: Number of rentals successfully fulfilled.

#### **Route and Access Control🚦**  
- **Route**: `/statistics` for accessing these metrics.
- **Security🔐**: Restricted to admin users to ensure only authorized personnel can view sensitive statistics.

---

### **5. Security and Access Control🔐**

The platform uses strict access control to secure admin functionalities and enforce role-based permissions.

#### **Role-Based Access Control (RBAC)🛡️**  
- Only users with an "Admin" role can access critical routes like category creation, report generation, promotion management, and statistics viewing.
- Middleware checks ensure only authorized users can perform these actions.

#### **Request Validation✅**  
- Routes like `createCategory` and `createPromotion` validate admin access, preventing unauthorized actions and enhancing security.

---

### **Summary of External Integrations🌐**

External APIs provide additional features, making the admin experience more powerful and data-rich:

1. **QuickChart API📊**: Used to create real-time charts, embedded in reports for visual data analysis.
2. **PDFKit🖨️**: Allows the generation of downloadable PDF reports that include charts and summaries.
3. **Axios🌐**: Facilitates HTTP requests to external APIs, enabling seamless integration of charts in reports.

---

### **Admin Collection Overview**

1. **Messages**
   - **Send Message to User**: `POST http://localhost:3000/api/messages`
   - **Read Message History**: `GET http://localhost:3000/api/messages/history/:otherUserIdToFindMessage`
   - **Mark Message as Read**: `PATCH http://localhost:3000/api/messages/:messageId/read`
   - **Reply to Message**: `POST http://localhost:3000/api/messages/:messageId/reply`

2. **User Management**
   - **Get All Users**: `GET http://localhost:3000/api/admin/users/users`
   - **Update User**: `PUT http://localhost:3000/api/admin/users/users/:userid`
   - **Ban User**: `PUT http://localhost:3000/api/admin/users/users/:userId/ban`

3. **Rentals**
   - **Get Completed Rentals**: `GET http://localhost:3000/api/admin/users/rentals/completed`

4. **Promotions**
   - **Create Promotion**: `POST http://localhost:3000/api/admin/promotions/create`

5. **Statistics**
   - **Get Statistics**: `GET http://localhost:3000/api/admin/statistics`
   - **Get Statistics Report PDF**: `GET http://localhost:3000/api/pdf-report`  
     **Link**: [View PDF Statistics Report](https://drive.google.com/file/d/1jToDN2pS34Uh6QmDiKrIE_bFjEWsWD1n/view)
6. **Revenue Report**
   - **Get Revenue Report**: `GET http://localhost:3000/api/revenue-report`  
     **Link**: [View PDF Revenue Report](https://drive.google.com/file/d/1S9yxqYKZgAahP3VfjUK_V8U4tV5Tg93j/view)

7. **User Report**
   - **Get User Report**: `GET http://localhost:3000/api/user-report/:UserId`  
     **Link**: [View PDF User Report](https://drive.google.com/file/d/1sJCgcLyNxYgSn-qpjIhSBCqn9elM63n3/view) (Replace `:UserId` with the actual user ID)

8. **Category Management**
   - **Add Category**: `POST http://localhost:3000/api/Category/create`

9. **Admin Login**
   - **Login**: `POST http://localhost:3000/api/User/login`

---

### **Conclusion🎯**

Admins play a key role in ensuring that the platform remains organized, secure, and responsive to user needs. Through effective category management📂, detailed reporting📊, promotion creation🎉, real-time statistics monitoring📉, and robust security protocols🔐, admins can ensure the platform operates smoothly. Integrating external APIs like QuickChart and PDFKit enhances the platform’s capabilities, providing admins with comprehensive tools to manage and scale the platform effectively. 

---