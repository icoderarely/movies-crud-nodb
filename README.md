# Movies CRUD API

A simple REST API for managing movies built with Go and Gorilla Mux. This project demonstrates basic CRUD (Create, Read, Update, Delete) operations without a database, storing data in memory.

## Features

- **GET** `/movies` - Retrieve all movies
- **GET** `/movies/{id}` - Retrieve a specific movie by ID
- **POST** `/movies` - Create a new movie
- **PUT** `/movies/{id}` - Update an existing movie
- **DELETE** `/movies/{id}` - Delete a movie by ID

## Project Structure

```
2-movies-crud/
├── main.go      # Main application file with API handlers
├── go.mod       # Go module dependencies
├── go.sum       # Dependency checksums
├── .gitignore   # Git ignore rules
└── README.md    # Project documentation
```

## Prerequisites

- Go 1.25.5 or higher
- Git (optional, for version control)

## Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd 2-movies-crud
   ```

2. Install dependencies:
   ```bash
   go mod tidy
   ```

3. Run the application:
   ```bash
   go run main.go
   ```

The server will start on `http://localhost:8000`

## API Endpoints

### Get All Movies
```http
GET /movies
```

### Get Movie by ID
```http
GET /movies/{id}
```

### Create New Movie
```http
POST /movies
Content-Type: application/json

{
  "isbn": "123456",
  "title": "Movie Title",
  "director": {
    "firstname": "John",
    "lastname": "Doe"
  }
}
```

### Update Movie
```http
PUT /movies/{id}
Content-Type: application/json

{
  "isbn": "123456",
  "title": "Updated Movie Title",
  "director": {
    "firstname": "Jane",
    "lastname": "Smith"
  }
}
```

### Delete Movie
```http
DELETE /movies/{id}
```

## Sample Data

The application starts with two sample movies:

1. **Movie One**
   - ID: 1
   - ISBN: 438227
   - Director: John Doe

2. **Movies Two**
   - ID: 2
   - ISBN: 45455
   - Director: Steve Smith

## Data Models

### Movie
```go
type Movie struct {
    ID       string    `json:"id"`
    Isbn     string    `json:"isbn"`
    Title    string    `json:"title"`
    Director *Director `json:"director"`
}
```

### Director
```go
type Director struct {
    FirstName string `json:"firstname"`
    LastName  string `json:"lastname"`
}
```

## Testing with Postman

1. Import the API endpoints into Postman
2. Set the base URL to `http://localhost:8000`
3. Test each endpoint with the appropriate HTTP methods and JSON payloads

## Dependencies

- [Gorilla Mux](https://github.com/gorilla/mux) - HTTP router and URL matcher

## Build and Run

### Development
```bash
go run main.go
```

### Build Binary
```bash
go build -o movies-crud main.go
./movies-crud
```

## Notes

- This is an in-memory implementation - data is not persisted between restarts
- Movie IDs are auto-generated random numbers for new movies
- The API returns JSON responses for all endpoints

## Future Improvements

- Add database persistence (PostgreSQL, MongoDB, etc.)
- Implement proper error handling and status codes
- Add input validation
- Add authentication and authorization
- Add logging middleware
- Add unit tests
- Add Docker support