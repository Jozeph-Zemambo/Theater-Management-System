# AcmeBuddy

Welcome to **AcmeBuddy**, a full-stack web application for booking movie tickets. This project pairs a Spring Boot backend (Java 17) and MySQL database with a React (TypeScript) frontend to demonstrate clean architecture and a polished user experience.



## Screenshots

Here's a visual tour of the app's core pages:

### Landing Page
![Landing Page](./screenshots/landing-page.png)
> A cinematic welcome screen that invites users to browse movies.

### Theatre Selection
![Select a Theatre](./screenshots/theatre-selection.png)
> Choose from a variety of theatres to explore showtimes.

### Browse Movies
![Browse Movies](./screenshots/browse-movies.png)
> A catalog of movies, including Early Access titles highlighted for registered users.

### Seat Selection
![Fight Club Seat Selection](./screenshots/seat-selection.png)
> Review runtime details, inspect the seat layout, and reserve seats by type.

### Order Confirmation
![Order Confirmation](./screenshots/order-confirmation.png)
> A clear summary of the ticket purchase with seat and pricing details.

---

## How to Run

To run this project, ensure you have Java 17, Maven, Node.js with NPM, and MySQL installed.

1. **Initialize the Database**  
   - Download the `acmebuddy_initialization.sql` file.  
   - Execute it in MySQL to initialize the database schema and data:
     ```sql
     source acmebuddy_initialization.sql;
     ```
   - Ensure the database server is running and accessible.

2. **Build and Run the Backend**  
   - Navigate to the `backend` folder:
     ```bash
     cd backend
     ```
   - Build the project using Maven:
     ```bash
     mvn clean install
     ```
   - Run the generated JAR file:
     ```bash
     java -jar target/backend-0.0.1-SNAPSHOT.jar
     ```
   - The backend runs at `http://localhost:8080`.

3. **Install Frontend Dependencies**  
   - Navigate to the `frontend` folder:
     ```bash
     cd ../frontend
     ```
   - Install the required dependencies using NPM:
     ```bash
     npm install
     ```

4. **Run the Frontend Application**  
   - Start the React frontend:
     ```bash
     npm start
     ```
   - The frontend is available at `http://localhost:3000`.
