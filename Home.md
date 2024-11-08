
#      Welcome to the Rental Platform for Everyday Items wiki🚗
![b713629f-d94e-4563-b7dd-c992288c4fc5](https://github.com/user-attachments/assets/dc6ccdbf-eaec-425e-b036-76c4edc46ff3)

***
 ## Overview

RentItOut is a peer-to-peer rental platform designed to encourage a circular economy by allowing individuals to rent out items they own but use infrequently, such as tools, electronics, sports equipment, and more. By facilitating rentals instead of purchases, RentItOut reduces waste and offers users a sustainable, cost-effective alternative to ownership.

Through its intuitive interface, users can list items for rent, browse available items, and arrange secure transactions with flexible rental periods, transparent pricing, and optional insurance coverage. RentItOut prioritizes user safety and trust by implementing verification, user reviews, and secure payment methods, fostering a reliable community marketplace. The platform also integrates external APIs to enhance data accuracy and features extensive backend documentation to support developers.
***
## Core Features🎯

**1. Item Listings for Rent**: Users can list items they don’t frequently use, such as tools, sports equipment, electronics, and vehicles, across various categories like home improvement and transportation.

**2. Rental Management and Pricing**: The platform offers a flexible system for managing rental periods and pricing, allowing users to set custom rental durations and rates to suit their needs.

**3. Trust, Safety, and Verification**: To create a secure environment, RentItOut relies on user verification, reviews, and ratings to ensure reliability. It also offers options like security deposits and damage protection to ensure items are returned in good condition.

**4. Logistics, Delivery, and Pickup**: The platform includes options for delivery or in-person item pickups. A location-based system, such as maps, can help facilitate exchanges between users in nearby areas.

**5. Revenue Model and Insurance**: RentItOut generates income through rental fees and integrates insurance options to protect items from damage during the rental period.

**6. User Experience and Recommendations**: The platform aims to enhance user experience through an easy-to-navigate interface and personalized recommendations based on user preferences.
***
## Additional Features

**1. Easy Payment with Stripe📈💰📊**: RentItOut uses Stripe to securely handle payments, making it easy for renters and owners to transact safely.

**2. External APIs📍🗺️📩**:
* **QuickChart API**: This API is used to create and fetch chart images based on data, which are then included in the PDF reports generated for users.
* **Axios**: We use Axios to send HTTP requests to the QuickChart API to retrieve the chart images efficiently.
* **Geocoding API**: This API turns addresses into coordinates (latitude and longitude). It helps find where items are located so users can easily see where to pick them up.
* **Routing API**: This API provides directions between two locations. It helps optimize delivery routes, making it quicker and easier for items to be delivered.
* **Google Maps API**: This API provides mapping services. A link is created using delivery coordinates, allowing customers to view delivery locations on Google Maps for easy navigation.
* **SMTP Email Sending API**: This API is used to send emails from the platform. It enables communication with users, such as sending notifications, rental confirmations, and updates about their transactions.
* Since the Geocoding and Routing APIs are paid services, we simulated them using the Here platform, allowing us to test location and routing features without extra costs.
***

## Project Architecture
The RentItOut project follows a modular architecture, ensuring scalability and maintainability. The main components include:

* **Backend**: Developed using Node.js, the backend implements the MVC (Model-View-Controller) architecture to efficiently manage application data and business logic.

* **Database**: PostgreSQL serves as the database for storing application data, providing a reliable and scalable solution for managing user information, item listings, and transactions.

* **External APIs**: Integration with external APIs enhances functionality, including the Geocoding API for converting addresses into geographical coordinates, the Routing API for route optimization, and the SMTP Email Sending API for handling email communications.
***
## Why Nodejs🤷‍♀️?
Node.js was chosen as the backend technology for the RentItOut platform because it can handle multiple requests at the same time, ensuring that user interactions and data transactions are processed in real time. Built on the V8 JavaScript engine, Node.js turns JavaScript into fast-running machine code, which is important for keeping the user experience responsive, especially when listing items and managing rentals. Using JavaScript throughout the development process helps developers work together better and reuse code. Additionally, npm (Node Package Manager) offers a large selection of libraries and tools that make development quicker and easier. Node.js is also designed to be scalable, allowing the platform to grow with an increasing number of users and features while managing many connections at once. Finally, the active Node.js community provides plenty of resources, tutorials, and tools, which are essential for solving problems and sharing ideas, ultimately contributing to the success of the project.
***
## File Structure
![image](https://github.com/user-attachments/assets/d1185d4b-f020-41bd-a195-f281f64ba09e)

### Detailed Description of Key Files
* **.vscode/settings.json**: This file holds settings specific to the Visual Studio Code editor, allowing developers to configure the editor for optimal project work.

* **config/database.js**: Responsible for configuring the database connection, including settings like the database URL, credentials, and connection options.

* **controllers/**: Contains JavaScript files that act as intermediaries between the models and views, managing the flow of data in response to client requests.

* **models/**: Defines the structure of the data being managed in the application, including how to interact with the database for various entities.

* **public/driverLocation.html**: This HTML file provides a user interface for displaying the driver's current location, possibly using maps or real-time tracking.

* **routes/**: Each route file connects specific URL paths to their corresponding controller functions, defining how the application handles different API requests.

* **services/**: Contains logic that can be reused across multiple parts of the application. Services encapsulate the business rules and provide a way to abstract complex operations.

* **uploads/**: Directory for storing user-uploaded files. This could include images, documents, or other media types that users can submit through the application.

* **utils/**: Holds utility functions, middleware, and validators that help with tasks such as authentication, input validation, and email sending.

* **app.js**: The primary file where the server is configured and started, integrating middleware, routes, and database connections.

* **README.md**: Provides essential information about the project, including setup instructions, usage examples, and any relevant documentation for developers or users.

**This file structure is well-organized for a Node.js application using the MVC architecture, promoting separation of concerns and maintainability. Each folder and file plays a crucial role in the application's functionality, making it easier for developers to work collaboratively and efficiently.**

## API Documentation🚀🪐🌌⭐
The API is fully documented using Postman. You can access the API documentation by navigating to [API documentation](https://documenter.getpostmanom/view/36132853/2sA3XPC2vz?fbclid=IwZXh0bgNhZW0CMTAAAR0tcu44KIqRbp8HjjfAHRF1QnBkxzFu8aDxbYGTza4pRAlS5zytNN74sfM_aem_AWDZfjoZP2dm1OYWxrCSFApKQxj7LCv7K9Fj4wvIIK0pLRxTInh2JZzl8CrIi7Wgra5mWrNom5ehE6UdqLtPbkHe) once the backend is running. This documentation includes details about all available endpoints, request parameters, response formats, and example requests and responses.
***
## Demo
Click on the following link to watch the demo video [🎬 View Demo](https://drive.google.com/file/d/1TfRCEKPFoEgMPdN9-fLmP1jod6cpZ0Yb/view?usp=sharing) .
***

## UML Diagram
![dbfinl pgerd](https://github.com/user-attachments/assets/cc634068-2b17-4db5-a3bd-5082832bbb7a)
***

The RentItOut platform is designed to facilitate peer-to-peer rentals, focusing on items that users can list, rent, and manage. Each item includes essential details such as location, description, and availability status. Users can create profiles, list items for rent, and interact with each other by managing bookings and reviews. The system allows users to communicate and negotiate terms for their rentals through a secure messaging feature.

Additionally, the platform supports payment processing through Stripe, ensuring safe and reliable transactions. Users can also provide feedback and rate their experiences to help others make informed decisions. Various resources and guides are available to assist users in maximizing their rental experience and promoting a sense of community within the platform.

For more detailed information, please explore the other sections of our documentation. Thank you for being a part of RentItOut and helping us create a vibrant rental community!














