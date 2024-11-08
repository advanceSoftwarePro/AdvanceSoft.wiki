# Rental Process Overview 🏠📦💳

The rental process involves several key steps to ensure the seamless management of rentals, payments, and deliveries. This document outlines the workflow in detail.

## 1. Rental Request Validation and Creation 📋✅
- **Request Data Validation**: When a renter initiates a rental, the system validates essential information, including the item ID, rental dates, delivery option (Pickup or Delivery), and payment method. This step ensures that all necessary details are accurate and complete, preventing rental creation with missing or invalid data.
- **Rental Period Calculation**: The rental duration is computed based on the provided start and end dates. The system validates these dates to ensure they are in the correct order and feasible for the rental.
- **Item Availability Check**: The system verifies the availability of the item for rental. If the item is unavailable, the request is declined, ensuring that renters can only request items that are currently offered.


## 2. Delivery Option Handling and Fee Calculation 🚚💲
- **Delivery vs. Pickup**: If the renter selects the delivery option, they must provide a delivery address. The system then calculates a delivery fee based on the distance between the owner’s and renter’s addresses.
- **Geocoding and Route Calculation**: Utilizing the HERE Platform, the system geocodes addresses to convert them into latitude and longitude. It calculates the route distance, which informs the delivery fee.
- **Delivery Fee**: The delivery fee is calculated at a rate of $0.10 per kilometer and added to the total rental cost.

## 3. Total Price and Promotion Calculation 💰🔖
- The total rental price includes the daily rental rate, rental duration, and any applicable delivery fees. The system checks for active promotions and applies any eligible discounts to lower the final price for the renter.

# 4. Payment Processing (Cash and Visa) 💳💵

Our system supports Cash and Visa (Card) payment methods for rentals. A security deposit is required for all rentals, with specific steps depending on the chosen payment method. Here’s how each process works:

## 🔐 Security Deposit Requirement

### Cash Payment 💵

- **Owner Approval and Notification 📬**: When the owner approves the rental request, they receive an approval email. Simultaneously, the renter receives an email with a link to pay the security deposit online via Stripe. The deposit must be paid to confirm the rental.
  
- **Rental Confirmation ✅**: Once the renter completes the security deposit payment, the rental status updates to “Approved”, finalizing the booking.

  ##### [📹 Watch this vedio to see how Renter Complete the payment for SecurityDeposite ](https://drive.google.com/file/d/1Mq_SZ4b21g1iRiXx9IsHP-eeVwwLEVJC/view?usp=sharing)

### Visa Payment 💳

- **Immediate Confirmation ⏱️**: For Visa payments, both the rental fee and security deposit are paid together during booking. Upon successful payment, the rental status is automatically updated to “Approved”.

- **Renter Notification ✉️**: When the owner approves the rental request, they receive an approval email.

## 📝 Summary of Payment Processing

- **Cash 💵**: The security deposit is paid online after owner approval. The main rental fee is collected in cash at the time of delivery. The owner receives a confirmation email once they approve the rental.
  
- **Visa 💳**: The security deposit and rental fee are paid together at the time of booking, automatically updating the rental status to “Approved”. The owner also receives an approval notification email.

This approach ensures a secure and transparent process for both renters and owners, with clear communication and status updates throughout the rental journey.

## 5. Owner and Renter Notifications 📧🔔

### Owner Notification
- **Description**: Upon the creation of a rental request, the system sends an email notification to the owner, informing them of the new rental request and prompting them to approve or reject it.
   ##### [Example Owner Email 📧](https://drive.google.com/file/d/1N3SR6ZryDBJHIt5OeYnWsiqI8IsiVG4N/view?usp=sharing)

### Renter Notification
- **Description**: Renters receive updates regarding their rental status.

  - **Approve Email for Cash Payment**: If the rental is approved and requires a security deposit, renters receive an email with a link to pay the deposit via Stripe.  
   ##### [Example Approve Email for Cash Payment 📧](https://drive.google.com/file/d/1N3SR6ZryDBJHIt5OeYnWsiqI8IsiVG4N/view?usp=sharing)
 
  - **Approve Email for Visa Payment**: If the rental is approved and the full payment (including the security deposit) is made via Visa, renters receive an email confirming the approval and payment.  
   ##### [Example Approve Email for Visa Payment 📧](https://drive.google.com/file/d/1Es-XgknoupkpuG8T_-aJhOOhnE1VR4Jp/view?usp=sharing)

  - **Reject Email**: If the rental request is rejected, renters receive an email notifying them that their request has been declined, with an invitation to try again with a different rental.  
      ##### [Example Approve Email for Both 📧](https://drive.google.com/file/d/17TUlsQIAzqXaWhtJupLGrCg88LiAB8MI/view?usp=sharing)

 
## 6. Deposit Refund and Rental Completion 💵🔄
- **Refund Process**: For rentals that require a security deposit, the owner can initiate a refund after confirming the item’s safe return. This ensures compliance with the rental agreement and builds trust between parties.
- **Finalizing the Rental**: Once all payments are confirmed and the delivery is completed, the rental status is updated to “Completed,” closing the rental transaction.
