# Real Trust - Real Estate Management System

A full-stack Content Management System (CMS) designed for a real estate consultation firm. This application features a dynamic public landing page and a secure admin panel for managing projects, clients, and leads.

## 🚀 Features

### Public Landing Page
* **Dynamic Content:** "Our Projects" and "Happy Clients" sections are fetched directly from the backend database.
* **Lead Generation:** Integrated "Contact Us" form that captures user inquiries.
* **Newsletter:** Subscription system with duplicate email detection.
* **Responsive Design:** Fully responsive UI matching specific design requirements.

### Admin Panel
* **Dashboard:** Real-time statistics for Projects, Clients, Messages, and Subscribers.
* **Project Management:** Add, Update, and Delete projects.
* **Client Management:** Manage client testimonials and details.
* **Lead Management:** View and delete contact form submissions.

## 🛠️ Tech Stack

* **Backend:** Java Spring Boot (Maven)
* **Database:** MySQL (Hibernate/JPA for ORM)
* **Frontend:** HTML5, CSS3, JavaScript (Vanilla)
* **Image Processing:** Cropper.js (Frontend)
* **API:** RESTful Architecture

## ⚙️ Setup & Installation

### Prerequisites
* Java Development Kit (JDK) 17 or higher
* Maven
* MySQL Server

### Database Configuration
1.  Create a MySQL database named `assignment_db`.
2.  Open `src/main/resources/application.properties`.
3.  Update the username and password to match your local MySQL credentials:
    ```properties
    spring.datasource.username=YOUR_USERNAME
    spring.datasource.password=YOUR_PASSWORD
    ```

### Running the Application
1.  Clone the repository.
2.  Navigate to the project root directory.
3.  Run the application using Maven:
    ```bash
    mvn spring-boot:run
    ```
4.  The server will start on port `8081`.

## 🖥️ Usage

* **Public Site:** Open your browser and navigate to `http://localhost:8081`
* **Admin Panel:** Navigate to `http://localhost:8081/admin.html` (or use the link in the site footer).

## 📂 Project Structure

* `src/main/java`: Contains all Spring Boot Controllers, Services, Repositories, and Entities.
* `src/main/resources/static`: Contains all Frontend assets (HTML, CSS, JS, Uploads).
* `uploads`: Stores images uploaded via the Admin Panel.
