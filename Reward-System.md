

# **Reward System🎉🏆**

The **Reward System** identifies and rewards the most active users on the platform every two months. Through scheduled tasks and notifications, the system recognizes the **"Top Owner"** and **"Top Renter"** based on their completed rentals. This documentation outlines the reward process, scheduled task setup, and notification method, including details of the exclusive 40% discount awarded to top users.

---

## **Overview of the Reward System💡**

The Reward System is designed to boost user engagement by recognizing and rewarding users who contribute the most to the platform. Every two months, a cron job runs to identify and notify the top owner and top renter. The most active owner and renter are determined based on their completed rentals, with each receiving a congratulatory email and a 40% discount as a token of appreciation.

---

## **1. Identifying the Top Users🎖️**

The reward process identifies the **Top Owner** and **Top Renter** using SQL queries that count completed rentals:

- **Top Owner👑**: The user with the "Owner" role who has completed the most rentals.
- **Top Renter🚴**: The user with the "Renter" role who has completed the most rentals.

Each query counts the completed rentals and selects the user with the highest count. If a top owner and renter are found, they receive a congratulatory email with their exclusive reward details.

---

## **2. Scheduled Task (Cron Job)⏰**

### **Cron Schedule📅**

The reward identification process is automated through a cron job that runs on the **1st day of every two months** at midnight. 

- **Cron Expression🕛**: `0 0 1 */2 *` — Runs at midnight (00:00) on the 1st day of every two months.

### **Implementation Details💻**
- **File📂**: `rewardScheduler.js`
- **Function🛠️**: The cron job triggers the reward process, identifying top users and sending notifications.

---

## **3. Reward Notification System📧**

### **Notification Process**
- **Purpose📜**: Sends a congratulatory email to each identified top user (owner and renter).
- **Email Content✉️**:
  - **Subject**: Personalized to recognize the user as the "Top Owner" or "Top Renter."
  - **Message**: Congratulates the user on their achievement and informs them of their exclusive 40% discount on their next rental as a reward.
  - **Visuals**: Includes a celebratory image in the email, adding a festive touch to the notification.
  - **[View Email Image Example](https://drive.google.com/file/d/1xvBfinm6x1_q622GIAtvYLWXQOUSMxCp/view?usp=sharing)**

---

## **Exclusive 40% Discount Reward🎁**

As part of the reward, top users receive an exclusive **40% discount** on their next rental. This discount is mentioned in the email to emphasize their valued contribution and incentivize continued engagement.

---

## **4. Error Handling🚫**

Each part of the reward system includes error handling to ensure smooth operation and clear error reporting:

- **Error in Identifying Users❗**: Logs an error if there is an issue with the SQL queries or database connection.
- **Email Sending Error🚨**: Logs an error if there is a failure in sending email notifications.
- **Cron Job Errors🛠️**: Logs an error if the scheduled cron job encounters an issue.

Errors are logged with specific messages to make troubleshooting easy.

---

## **Summary📜**

The **Reward System** is a scheduled process that runs every two months to identify and reward the top owner and renter. By sending timely notifications and offering a 40% discount, the system encourages user engagement and rewards users who make the most of the platform. This structured approach to user recognition strengthens the community and incentivizes active participation.

---