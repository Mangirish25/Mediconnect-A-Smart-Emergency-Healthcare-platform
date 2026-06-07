# MediConnect

MediConnect is a full-stack medical emergency assistance platform designed to help people in Kolhapur, Maharashtra quickly find nearby hospitals, available doctors, blood bank information, and the right specialist during urgent healthcare situations.

The platform brings essential emergency-care discovery into one place: hospital search, doctor filtering, blood availability lookup, and symptom-based specialist guidance. It is built as a practical, production-oriented web application with a React frontend, Spring Boot backend, and MySQL database.

## Core Capabilities

- **Emergency Hospital Discovery**: Browse hospitals in Kolhapur with contact details and Google Maps access.
- **Doctor Directory**: Find doctors by hospital, specialization, and availability.
- **Blood Bank Availability**: Check blood group availability across registered hospitals.
- **AI-Assisted Specialist Finder**: Enter symptoms to receive guidance on the most relevant medical specialist.
- **Location-Focused Medical Data**: Seeded with Kolhapur-focused hospitals, doctors, specializations, and blood group records.
- **API-Driven Architecture**: REST APIs power the frontend and support future integrations with mobile apps, dashboards, or hospital systems.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | React + Vite |
| Backend | Java Spring Boot 3.2 |
| Database | MySQL 8 |
| Deployment | Vercel frontend + Render backend |

## Project Structure

```text
mediconnect/
+-- mediconnect-backend/
|   +-- src/main/java/com/mediconnect/
|   |   +-- controller/      REST API controllers
|   |   +-- service/         Business logic
|   |   +-- repository/      JPA repositories
|   |   +-- entity/          Database entities
|   |   +-- dto/             Request and response models
|   +-- src/main/resources/
|       +-- application.properties
|       +-- data.sql         Kolhapur medical seed data
+-- mediconnect-frontend/
    +-- src/
        +-- pages/           Home, Hospitals, Doctors, BloodBank, Recommend
        +-- components/      Navbar, Footer, LoadingSpinner, ErrorMessage
        +-- services/        Axios API client
        +-- config/          API URL configuration
```

## Local Development

### Prerequisites

- Java 17 or later
- Node.js 18 or later
- MySQL 8

### 1. Create the Database

Open MySQL and run:

```sql
CREATE DATABASE mediconnect;
USE mediconnect;
```

Then execute the seed script from:

```text
mediconnect-backend/src/main/resources/data.sql
```

### 2. Configure the Backend

Update `mediconnect-backend/src/main/resources/application.properties` with your local database credentials:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/mediconnect?useSSL=false&serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=YOUR_MYSQL_PASSWORD
```

Start the backend:

```bash
cd mediconnect-backend
mvnw.cmd spring-boot:run
```

Or, if Maven is installed globally:

```bash
mvn spring-boot:run
```

Backend URL:

```text
http://localhost:8080
```

### 3. Start the Frontend

```bash
cd mediconnect-frontend
npm install
npm run dev
```

Frontend URL:

```text
http://localhost:5173
```

## API Reference

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/api/test` | Health check |
| GET | `/api/hospitals` | List hospitals |
| GET | `/api/hospitals?search=aster` | Search hospitals |
| GET | `/api/hospitals/{id}` | Get hospital details |
| GET | `/api/doctors` | List doctors |
| GET | `/api/doctors?hospitalId=1` | Filter doctors by hospital |
| GET | `/api/doctors?specialization=Cardiologist` | Filter doctors by specialization |
| GET | `/api/blood` | List blood availability |
| GET | `/api/blood?group=O+` | Filter blood data by group |
| GET | `/api/blood?hospitalId=1` | Filter blood data by hospital |
| POST | `/api/recommend-specialist` | Recommend a specialist from symptoms |

Example specialist recommendation request:

```http
POST /api/recommend-specialist
Content-Type: application/json

{
  "symptom": "chest pain and shortness of breath"
}
```

## Medical Data Coverage

The project includes Kolhapur-focused seed data for:

- 15+ hospitals
- 20+ doctors
- 14 medical specializations
- 8 blood groups
- Hospital-linked blood bank records

Example hospitals include Aster Aadhar Hospital, CPR Hospital Kolhapur, D Y Patil Hospital Kolhapur, Shri Chhatrapati Shivaji Maharaj General Hospital, Sahyadri Hospital Kolhapur, and Wanless Hospital Miraj.

## Deployment

### Backend on Render

1. Push the repository to GitHub.
2. Create a new Web Service on Render.
3. Use the backend directory as the service root.
4. Configure:

```text
Build Command: ./mvnw clean install -DskipTests
Start Command: java -jar target/app.jar
```

5. Add database environment variables:

```text
SPRING_DATASOURCE_URL=jdbc:mysql://your-cloud-db:3306/mediconnect
SPRING_DATASOURCE_USERNAME=root
SPRING_DATASOURCE_PASSWORD=your_password
```

### Frontend on Vercel

1. Import the GitHub repository into Vercel.
2. Set the root directory to `mediconnect-frontend`.
3. Add the backend API URL:

```text
VITE_API_URL=https://your-render-backend.onrender.com/api
```

## Emergency Notice

MediConnect is intended to support faster access to healthcare information. It is not a substitute for professional medical advice, diagnosis, treatment, or official emergency services.

For medical emergencies in India, call **108** immediately.
