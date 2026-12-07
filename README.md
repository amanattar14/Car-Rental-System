🚗 Velora – Car Rental Management System

A full-stack Car Rental Management Web Application built using React.js, Java 21, Spring Boot, Spring Security, JWT Authentication, and MySQL.

Velora provides a convenient platform for customers to explore available cars, view vehicle details, book rental cars, manage bookings, and download booking receipts. Administrators can manage vehicles, monitor bookings, view reports, and manage the car rental operations through an admin dashboard.

---

🚀 Project Overview

Velora is designed to simplify the car rental process by providing separate functionalities for customers and administrators.

Main Components

- Frontend: React.js
- Backend: Java 21 and Spring Boot
- Database: MySQL
- Authentication: Spring Security and JWT
- API Communication: REST APIs using Axios
- Image Storage: Local File Storage
- PDF Generation: PDFBox
- Version Control: Git and GitHub

The application provides a responsive user interface and a secure backend for managing car rental operations.

---

✨ Key Features

🔐 Authentication and Security

- User Registration and Login
- JWT-Based Authentication
- Spring Security Integration
- Role-Based Access Control
- Protected Routes
- Secure Password Hashing
- Authenticated API Requests
- Forgot Password Functionality

🚘 Customer Module

Customers can:

- Access the Home Page
- Register and Log In
- Browse Available Rental Cars
- View Car Details
- Check Car Information and Rental Prices
- Book Rental Cars
- View Booking Information
- Track Booking Status
- View My Bookings
- View Booking Receipts
- Download PDF Booking Receipts
- Manage Their Profile
- Access Customer Dashboard

👨‍💼 Admin Module

Administrators can:

- Access the Admin Dashboard
- View Dashboard Statistics
- Add New Cars
- Update Car Information
- Upload and Manage Car Images
- View Available Cars
- Manage Car Availability
- View Customer Bookings
- Manage Booking Status
- View Rental Reports
- Generate and Download PDF Reports

📅 Booking Management

- Car Booking Management
- Booking Status Tracking
- Customer Booking History
- Booking Details
- Rental Price Information
- Booking Receipt Generation
- PDF Booking Receipt Download

💳 Payment Options

- Online Payment Method
- Cash Payment Method
- Payment Method Selection During Booking
- Payment Information Management

«Note: Payment options and payment verification are different. Actual online payment confirmation requires integration with a trusted payment gateway or a verified payment-processing system.»

🖼️ Car Image Management

- Upload Car Images
- Store Images Locally on the Backend
- Display Uploaded Car Images
- Manage Car Images Through Admin Operations

🎨 User Interface

- Velora Branding
- Modern Car Rental Interface
- Responsive React.js Design
- Dedicated Admin and Customer Dashboards
- Car Listing and Details Pages
- Booking Management Pages
- User Profile Management
- User-Friendly Navigation

---

🛠️ Technology Stack

Frontend

- React.js
- JavaScript
- HTML5
- CSS3
- Axios
- React Router

Backend

- Java 21
- Spring Boot 3.5.7
- Spring Web
- Spring Data JPA
- Spring Security
- JWT Authentication
- Maven
- REST APIs
- Apache PDFBox

Database

- MySQL 8

Development Tools

- Visual Studio Code
- Eclipse IDE
- MySQL Workbench
- Postman
- Git
- GitHub
- Node.js and npm

---

🔄 Application Flow

Customer Flow

       Guest Home Page
              |
              v
       Login / Register
              |
              v
      Customer Dashboard
              |
              v
       Browse Available Cars
              |
              v
         View Car Details
              |
              v
          Book a Car
              |
              v
       Select Payment Method
              |
              v
       Booking Confirmation
              |
              v
          My Bookings
              |
              v
        Booking Details
              |
              v
       Download PDF Receipt

Admin Flow

          Admin Login
               |
               v
        Admin Dashboard
               |
       +-------+--------+
       |       |        |
       v       v        v
   Manage    Manage   View Reports
     Cars   Bookings      |
       |       |          v
       |       |      Generate PDF
       |       |
       +-------+
           |
           v
     Manage Operations

---

👥 User Roles

ADMIN

- Access the Admin Dashboard
- View Dashboard Statistics
- Add and Update Cars
- Manage Car Images
- Manage Car Availability
- View Customer Bookings
- Update Booking Status
- View Reports
- Generate PDF Reports

CUSTOMER

- Register and Log In
- Browse Available Cars
- View Car Details
- Book Rental Cars
- Select Payment Methods
- View Booking History
- Track Booking Status
- Download Booking Receipts
- Manage Profile Information

---

🏗️ Project Architecture

Velora follows a full-stack architecture in which the React frontend communicates with the Spring Boot backend through REST APIs.

             VELORA CAR RENTAL SYSTEM
                        |
                        v
                React.js Frontend
                        |
                   Axios / HTTP
                        |
                        v
              Spring Boot REST APIs
                        |
                        v
              Spring Security + JWT
                        |
                        v
                 Service Layer
                        |
                        v
               Spring Data JPA
                        |
                        v
                  MySQL Database

          Backend File Storage
                        |
                        v
                 Car Images

The React frontend handles the user interface and API communication. The Spring Boot backend manages authentication, business logic, booking operations, car management, and report generation. MySQL stores application data, while uploaded car images are stored locally on the backend.

---

📂 Project Structure

Velora/
│
├── backend/
│   ├── pom.xml
│   └── src/
│       └── main/
│           ├── java/
│           │   └── com/
│           │       └── carrental/
│           │           ├── config/
│           │           ├── controller/
│           │           ├── dto/
│           │           ├── model/
│           │           ├── repository/
│           │           ├── security/
│           │           └── service/
│           │
│           └── resources/
│               └── application.properties
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── styles/
│   │   ├── App.js
│   │   └── index.js
│   │
│   └── package.json
│
├── screenshot/
│   ├── 01.Home_Page.jpeg
│   ├── 02.Register_Page.jpeg
│   ├── 03.Login_Page.jpeg
│   ├── 04.Forgot_Password.jpeg
│   ├── 05.Admin_Dashboard.jpeg
│   ├── 06.Admin_Cars.jpeg
│   ├── 07.Admin_Bookings.jpeg
│   ├── 08.Admin_Reports.jpeg
│   ├── 09.Report_Pdf.jpeg
│   ├── 10.Customer_Dashboard.jpeg
│   ├── 11.Customer_Cars.jpeg
│   ├── 12.View_Details.jpeg
│   ├── 13.Book_Car.jpeg
│   ├── 14.My_Bookings.jpeg
│   ├── 15.Booking_Receipt.png
│   └── 16.My_Profile.jpeg
│
├── .gitignore
└── README.md

«Note: The folder structure above is representative. Your actual package names and subfolders may differ. Update the structure if necessary to match your source code.»

---

🗄️ Database Overview

Velora uses MySQL to store and manage application information.

Depending on the implemented backend entities, the database may contain tables for:

- Users
- Cars
- Bookings
- Payments
- Customer Profiles

The actual database schema, table names, and relationships are defined by the backend entity classes and database configuration.

---

🔌 Backend API

Base URL

http://localhost:8080/api

API Modules

Module| Operations
Authentication| Registration, login, and password recovery
Cars| Browse and view car details
Admin Cars| Add, update, and manage cars
Bookings| Create and manage bookings
Customer Bookings| View booking history and details
Availability| Manage car availability
Reports| View and generate reports
PDF| Generate booking receipts and reports
Profile| Manage customer profile

The exact API endpoints depend on the controllers implemented in the backend.

---

🔐 JWT Authentication Flow

     User Enters Login Credentials
                  |
                  v
       Frontend Sends Login Request
                  |
                  v
       Backend Validates Credentials
                  |
                  v
          Backend Generates JWT
                  |
                  v
       Frontend Receives JWT Token
                  |
                  v
       Token Added to API Requests
                  |
                  v
       Backend Validates JWT Token
                  |
                  v
         Checks User Authorization
                  |
                  v
        Access Protected Resources

Passwords should be stored as secure hashes. Protected backend endpoints should enforce authentication and the appropriate user roles.

---

⚙️ Prerequisites

Install the following software before running the application:

- Java Development Kit (JDK) 21
- Node.js and npm
- MySQL Server
- Git
- Visual Studio Code or Eclipse IDE

Verify Installations

Run these commands in your terminal:

java -version
node -v
npm -v
git --version

---

▶️ How to Run the Project

1. Clone the Repository

git clone https://github.com/amanattar14/Car-Rental-System.git

Open the project folder:

cd Car-Rental-System

2. Configure MySQL

Start your MySQL server and create the database matching the name configured in your backend.

For example:

CREATE DATABASE car_rental_db;

Use the exact database name specified in:

backend/src/main/resources/application.properties

3. Configure the Backend

Open:

backend/src/main/resources/application.properties

Configure the following settings according to your local environment:

- MySQL database URL
- MySQL username
- MySQL password
- JWT secret
- Frontend allowed origin
- File upload directory

Important: Never upload actual database passwords, private environment variables, or production JWT secrets to GitHub.

4. Start the Spring Boot Backend

Open a terminal in the project root:

cd backend

If Maven Wrapper is available:

mvnw.cmd spring-boot:run

If Maven is installed separately:

mvn spring-boot:run

Alternatively, open the backend project in Eclipse and run the Spring Boot application.

The backend commonly runs at:

"http://localhost:8080" (http://localhost:8080)

Check the startup logs to confirm that the application and MySQL connection started successfully.

5. Start the React Frontend

Open a second terminal in the project root:

cd frontend
npm install
npm start

The React frontend commonly runs at:

"http://localhost:3000" (http://localhost:3000)

Check the frontend API configuration to ensure it points to the correct backend URL.

Keep both terminals running while using the application.

---

📸 Application Screenshots

The following screenshots demonstrate the main features and pages of the Velora Car Rental Management System.

1. Home Page

"Velora Home Page" (./screenshot/01.Home_Page.jpeg)

2. Registration Page

"Velora Registration Page" (./screenshot/02.Register_Page.jpeg)

3. Login Page

"Velora Login Page" (./screenshot/03.Login_Page.jpeg)

4. Forgot Password

"Velora Forgot Password" (./screenshot/04.Forgot_Password.jpeg)

5. Admin Dashboard

"Velora Admin Dashboard" (./screenshot/05.Admin_Dashboard.jpeg)

6. Admin Car Management

"Velora Admin Cars" (./screenshot/06.Admin_Cars.jpeg)

7. Admin Bookings

"Velora Admin Bookings" (./screenshot/07.Admin_Bookings.jpeg)

8. Admin Reports

"Velora Admin Reports" (./screenshot/08.Admin_Reports.jpeg)

9. PDF Report

"Velora PDF Report" (./screenshot/09.Report_Pdf.jpeg)

10. Customer Dashboard

"Velora Customer Dashboard" (./screenshot/10.Customer_Dashboard.jpeg)

11. Customer Cars

"Velora Customer Cars" (./screenshot/11.Customer_Cars.jpeg)

12. Car Details

"Velora Car Details" (./screenshot/12.View_Details.jpeg)

13. Book a Car

"Velora Book a Car" (./screenshot/13.Book_Car.jpeg)

14. My Bookings

"Velora My Bookings" (./screenshot/14.My_Bookings.jpeg)

15. Booking Receipt

"Velora Booking Receipt" (./screenshot/15.Booking_Receipt.png)

16. My Profile

"Velora My Profile" (./screenshot/16.My_Profile.jpeg)

---

🔒 Security Notes

- Do not commit database passwords or JWT secrets.
- Keep private environment files out of GitHub.
- Validate incoming requests on the backend.
- Restrict administrator operations to authorized users.
- Use secure password hashing.
- Validate uploaded image files.
- Configure HTTPS and production security settings before deployment.

---

🚀 Future Enhancements

- Integration with a Trusted Online Payment Gateway
- Automatic Online Payment Verification
- Email and SMS Booking Notifications
- Advanced Car Search and Filtering
- Car Ratings and Reviews
- Customer Booking Cancellation
- Real-Time Booking Notifications
- Improved Admin Analytics
- Cloud Deployment
- Automated Testing
- Enhanced Mobile Responsiveness

---

👨‍💻 Author

Java Full Stack Developer

Technologies: React.js | Java 21 | Spring Boot | Spring Security | JWT | MySQL

---

⭐ Support

If you find Velora interesting, consider starring the repository on GitHub.

Thank you for checking out Velora – Car Rental Management System!