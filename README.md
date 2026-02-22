# Assignment 1: Student details with Gin API

## How to Run
1. Open terminal and move into the `go-api-gin` directory.
2. Execute `go mod tidy`.
3. Start the server with `go run main.go`.

## API Endpoints
- **GET** `/students` : List all students
- **POST** `/students` : Create new student (Required: id, name, major, gpa)
- **PUT** `/students/:id` : Update student details by ID
- **DELETE** `/students/:id` : Delete student by ID

## Features
- Layered Architecture (Models, Handlers)
- Input Validation (GPA must be 0.00 - 4.00)
- SQLite Database integration
