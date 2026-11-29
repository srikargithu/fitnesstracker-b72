# Fitness Workout Tracker REST API

## Project Overview

The **Fitness Workout Tracker REST API** is a Spring Boot application designed to manage and track users' daily workout activities.

This application allows users to store workout details such as workout type, exercise name, duration, calories burned, workout date, intensity, trainer name, and workout status.

The project follows REST API architecture and performs CRUD (Create, Read, Update, Delete) operations using Spring Boot and MySQL.

## Technologies Used

- Java
- Spring Boot
- Spring Data JPA
- Hibernate
- MySQL
- REST API
- Maven
- Postman
- Eclipse IDE

## Database Details

**Database Name:** fitness_tracker

**Table Name:** workouts

| Column | Data Type |
|---|---|
| id | Integer (Primary Key) |
| userName | String |
| workoutType | String |
| exerciseName | String |
| duration | Integer |
| caloriesBurned | Double |
| workoutDate | LocalDate |
| intensity | String |
| trainerName | String |
| status | String |

## Sample JSON Data

### Workout 1

```json
{
  "userName": "Rahul",
  "workoutType": "Gym",
  "exerciseName": "Bench Press",
  "duration": 45,
  "caloriesBurned": 320.5,
  "workoutDate": "2026-10-07",
  "intensity": "High",
  "trainerName": "Suresh",
  "status": "Completed"
}
```

### Workout 2

```json
{
  "userName": "Kiran",
  "workoutType": "Running",
  "exerciseName": "Treadmill Sprint",
  "duration": 30,
  "caloriesBurned": 250.0,
  "workoutDate": "2026-10-08",
  "intensity": "Medium",
  "trainerName": "Ravi",
  "status": "Completed"
}
```

## REST API Operations

| HTTP Method | Operation | Description |
|---|---|---|
| POST | Create Workout | Add a new workout |
| GET | Get All Workouts | Retrieve all workouts |
| GET | Get Workout By ID | Retrieve a workout using ID |
| PUT | Update Workout | Update existing workout |
| DELETE | Delete Workout | Delete a workout using ID |

## Project Features

- Add new workout records.
- Retrieve all workout details.
- Retrieve individual workout details by ID.
- Update existing workout information.
- Delete workout records.
- Store workout information in MySQL.
- Exchange data using JSON format.

## Sample API Endpoints

Assuming the base URL is `/workouts`:

| Method | Endpoint |
|---|---|
| POST | `/workouts/add` |
| GET | `/workouts/getAll` |
| GET | `/workouts/getById/{id}` |
| PUT | `/workouts/update/{id}` |
| DELETE | `/workouts/delete/{id}` |

## How to Run the Project

1. Clone or download the project.
2. Import the project into Eclipse or Spring Tool Suite.
3. Configure MySQL database credentials in `application.properties`.
4. Create the `fitness_tracker` database.
5. Run the Spring Boot application.
6. Open Postman.
7. Test the REST API endpoints.

## Expected Outcome

The application successfully manages fitness workout records through REST API endpoints and stores the information in a MySQL database.

## Author

Java | Spring Boot | REST API | MySQL Developer
