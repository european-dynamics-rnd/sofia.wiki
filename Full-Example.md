# SOFIA CMS

SOFIA is a sophisticated platform designed to revolutionize the way you create applications. It enables rapid development of highly customized applications tailored to your business needs, offering dynamic customization options for every aspect of your application.

## Features

- **Dynamic Customization**: Easily tweak database schemas, users, menus, forms, lists, access controls, reports, charts, and dashboards.
- **Access Control**: Configure resource access per user role to ensure data security and appropriate visibility.
- **Responsive UI**: Enjoy a rich user interface optimized for mobile devices, providing a seamless experience with minimal training.

## Architecture

SOFIA comprises two main applications:

1. **Author Application**: Used to dynamically configure the presentation of data, menus, graphs, and user access. It logically separates configuration functionalities into five layers:
   - **Table Designer**: Create and manage database tables.
   - **Component Designer**: Link tables and views to represent business logic components.
   - **Form Designer**: Design forms for data entry and define data presentation, including user rights.
   - **List Designer**: Create lists for data searching and editing, with dynamic filters and custom scripts.
   - **Menu Designer**: Define sidebar and header menus for navigation, supporting multilingual options and access polymorphism.
2. **Web Application**: Visualizes data in various configurations and graphics, providing end-users with interactive dashboards and reports.

## Technologies Used

- **Backend**: Java Spring Boot
- **Frontend**: Angular
- **Database**: MySQL
- **Caching**: Redis
- **Containerization**: Docker

## Installation Guide

To set up SOFIA locally, follow these steps:

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/european-dynamics-rnd/sofia.git
   cd sofia
   ```

2. **Install Docker**:
   - If you haven't already, install Docker from [Docker's official website](https://www.docker.com/get-started).

3. **Start the Application**:
   - Use Docker Compose to build and run the containers:
     ```bash
     docker-compose up --build -d
     ```

4. **Access the Applications**:
   - **Author Application**: Navigate to `http://localhost:5001` in your browser.
   - **Web Application**: Navigate to `http://localhost:5000` in your browser.

For a visual walkthrough of the installation process, refer to the following tutorial video:

[Mastering CMS Installation: A Step-by-Step Guide](https://www.youtube.com/watch?v=ciVRFlHjS5s)