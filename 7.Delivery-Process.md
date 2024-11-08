# 🚚 Delivery Process

## Overview
Our delivery system streamlines rental deliveries with automated scheduling, real-time tracking, and secure payments. Leveraging powerful external APIs such as **HERE Geocoding** and **Stripe**, we ensure a seamless and reliable experience for renters, owners, and drivers.

### Key Highlights:
- **Automated Scheduling**: Deliveries are automatically assigned and scheduled based on user input and payment status.
- **Live Tracking**: Drivers are assigned based on proximity, and their routes are optimized.
- **Notifications**: Timely email reminders keep all parties informed.
- **Secure Payments**: Integrated with **Stripe** for Visa payments and email notifications for cash-based security deposits.

---

## 📝 Delivery Workflow

### 1. **Scheduling Deliveries**
Once the renter selects the delivery option, the system **automatically schedules** the delivery, pending owner approval and payment status.

#### Process:
1. **Renter Delivery Option**: The renter selects "Delivery" during the rental request.
2. **Owner Approval**: After the request, the system notifies the owner, who must approve the rental.
3. **Driver Assignment**: The system finds the **nearest available driver** based on the renter’s delivery address.

---

# 🚗 Nearest Driver Selection Process

## 🎯 Purpose
The system dynamically finds the closest available driver for each delivery, ensuring timely and efficient service. Using the HERE Routing API, it calculates the route distance between each active driver’s location and the delivery location, selecting the driver with the shortest route.

## 📋 Step-by-Step Process

1. **🔍 Retrieve Active Drivers**  
   The system queries the database for all drivers with a status of "Active," ensuring that only currently available drivers are considered.

2. **📍 Initialize Tracking for the Closest Driver**  
   - **Closest Driver**: A variable is set to keep track of the nearest driver.
   - **Shortest Distance**: Initially set to infinity, this variable will be updated whenever a shorter route is found.

3. **🌐 Geocode Each Driver’s Location**  
   For each active driver, the system converts the driver's area (address) into geographic coordinates. This step ensures precise routing based on actual location data.
   - **⚠️ Error Handling**: If a driver’s address cannot be geocoded (for example, due to an invalid address), an error is logged, and the system skips that driver.

4. **🛣️ Calculate Route Distance**  
   Using the HERE Routing API, the system calculates the route distance from each driver’s location to the delivery location. If a route is found, the system checks if the distance is shorter than the currently stored shortest distance.

5. **🏆 Identify the Closest Driver**  
   The driver with the shortest route distance to the delivery point is selected. The system updates the stored distance and driver information whenever a shorter route is found.

6. **📬 Return the Closest Driver or Error**  
   - **✅ Driver Found**: If a driver with a valid route is identified, the system assigns this driver to the delivery.
   - **❌ No Driver Available**: If no suitable drivers are found, the system returns a message indicating that no active drivers are available.

---

### 3. **Email Notifications** 📧
Notifications are sent at key stages:
- **Driver Reminder**: Sent 24 hours before the scheduled delivery with details including pickup/drop-off locations, rental ID, and a Google Maps route.
  
  #### **Driver Reminder Email**:
##### 📧[Driver Reminder Email](https://drive.google.com/file/d/16iwUaC2_Lq1wpL9TkYspeUrzrIDQB0U8/view?usp=sharing)
##### 📹[Watch the video to see the map and how the driver copmlete the delivery](https://drive.google.com/file/d/1zOJnnbxpeszS9yx3dxTHHL4ztHWGVgQZ/view?usp=sharing)
---

### 6. **Completion of Delivery**
Upon successful delivery, the driver marks the delivery as "Completed" via the driver dashboard:
- **Delivery Status Update**: The delivery status is updated to 'Completed' in the database.
- **Payment Status**: The payment status of the associated rental is updated to "Paid" after delivery completion.

---

## 🚚 **Conclusion**
By ensuring the assignment of the nearest driver, our delivery process optimizes efficiency and minimizes delays. The use of **HERE API** for real-time geolocation and routing, combined with **Stripe** for secure payments, ensures a smooth, secure, and timely delivery experience for both renters and owners.
