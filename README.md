
# Student Directory API

## Project Overview
A simple ASP.NET Core Web API application to manage student details.

## Technologies Used
- C#
- ASP.NET Core Web API
- .NET 10
- Visual Studio 2022

## Student Model
- Id
- Name
- Department

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/students | Get all students |
| GET | /api/students/{id} | Get student by ID |
| POST | /api/students | Add a new student |
| DELETE | /api/students/{id} | Delete a student |

## Sample Student Data
- Arun – EEE
- Priya – CSE
- Kumar – ECE

## Features
- Retrieve all students
- Retrieve a student by ID
- Add a new student
- Delete a student
- Handles 404 Not Found responses

## Data Storage
Student records are stored in a static in-memory list.

## Developed Using
ASP.NET Core Web API – .NET 10
