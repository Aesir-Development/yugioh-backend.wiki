# Yu-Gi-Oh Card API Wiki

Welcome to the Yu-Gi-Oh Card API wiki! This API is built with Go and the Gin framework, and it connects to a MySQL database to fetch information about Yu-Gi-Oh cards.

## Table of Contents

- [Getting Started](#getting-started)
- [Endpoints](#endpoints)

## Getting Started

To get a copy of the project up and running on your local machine for development and testing purposes, you'll need to have Go (version 1.16 or later is recommended), the Gin framework, and a MySQL database installed.

### Installation

1. Clone the repository to your local machine.
2. Navigate to the project directory.
3. Run `go get` to download the necessary Go packages.
4. Update the `dbConnection` package with your database connection details.

### Running the Application

To start the server, navigate to the project directory and run:

```bash
go run main.go
```
The server will start on port 8080.

## Endpoints
GET /cards: Fetches a list of all cards.

GET /test: A test endpoint that fetches all table names from the database. This is a temporary endpoint for testing purposes and will be removed in the future.