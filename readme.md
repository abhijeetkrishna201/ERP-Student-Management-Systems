
# 🎓 ERP Student Management System

A robust, desktop-based Student Management System built to streamline the administration of student records. This application provides a user-friendly graphical interface to perform complete CRUD (Create, Read, Update, Delete) operations on student data, secured behind an admin login system.

## ✨ Features

* **Role-Based Access:** * **Admin Mode:** Secured via login credentials to perform sensitive operations (Add, Update, Delete).
* **Public Mode:** Allows quick searching and viewing of the student directory without requiring login.


* **Student Data Management (CRUD):**
* **Add:** Register new students with their Name, Mobile Number, and Branch.
* **Search:** Look up specific students by name or load the entire student database into a readable table view.
* **Update:** Modify existing student records and update their contact or academic details.
* **Delete:** Remove student records safely from the database.


* **Intuitive UI:** Clean and responsive desktop interface built using Java Swing components (`JFrame`, `JTable`, `JOptionPane`).
* **Database Integration:** Seamless, real-time data persistence using MySQL and JDBC.

## 💻 Tech Stack

* **Language:** Java (JDK)
* **Frontend/GUI:** Java Swing & AWT
* **Database:** MySQL
* **API/Connectivity:** Java Database Connectivity (JDBC)
* **IDE Recommended:** NetBeans / IntelliJ IDEA / Eclipse

## 🛠️ Prerequisites

Before you run the project, ensure you have the following installed:

1. **Java Development Kit (JDK):** Version 8 or higher.
2. **MySQL Server:** Running locally on port `3306`.
3. **MySQL JDBC Driver:** `mysql-connector-java.jar` added to your project's build path/libraries.

## 🚀 Setup & Installation

**1. Clone the Repository**

```bash
git clone https://github.com/yourusername/ERP-Student-Management-System.git
cd ERP-Student-Management-System

```

**2. Database Setup**
Open your MySQL command line or a GUI tool like MySQL Workbench and execute the following queries to set up the database:

```sql
CREATE DATABASE clg;
USE clg;

CREATE TABLE student (
    name VARCHAR(100),
    phone_no VARCHAR(15),
    branch VARCHAR(50)
);

```

**3. Configure Database Credentials**
In the source code (specifically in `Add.java`, `Dellete.java`, `Search.java`, `Search1.java`, and `Update.java`), ensure the database connection strings match your local MySQL configuration.

```java
String url="jdbc:mysql://localhost:3306/clg";
String username="root";
String pass="your_mysql_password"

```

**4. Run the Application**
Compile and run the project. The entry point of the application is the `Welcome_Page.java` file.

## 🔐 Default Admin Credentials

To access the Admin Dashboard, use the following default credentials (configured in `Login.java`):

* **Username:** `abhijeetkrishna201`
* **Password:** `123`

*(Note: It is highly recommended to update these credentials or move them to a secure database table for production use.)*

## 📂 Project Structure

* `Welcome_Page.java`: Main entry point and role selection.
* `Login.java`: Authentication page for administrators.
* `Admin.java`: Central dashboard for admin operations.
* `Add.java`: GUI for inserting new records.
* `Search.java` & `Search1.java`: GUI for querying and displaying records in a `JTable`.
* `Update.java`: GUI for editing existing records.
* `Dellete.java`: GUI for removing records.

## 👨‍💻 Author

**Abhijeet Krishna Budhak**
B.Tech Computer Science and Engineering


*If you find this project helpful, consider giving it a ⭐ on GitHub!*#
