# 🎉 Go REST API Events Management System

A powerful and scalable REST API built with Go for managing events and user registrations. This application provides a complete backend solution for event management with user authentication, event CRUD operations, and registration management.

![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![Gin](https://img.shields.io/badge/Gin-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)

![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)

## ✨ Features

- 🔐 **User Authentication** - Secure JWT-based authentication system
- 📅 **Event Management** - Create, read, update, and delete events
- 👥 **User Registration** - User registration and management for events
- 🛡️ **Middleware Protection** - Protected routes with authentication middleware
- 🗃️ **SQLite Database** - Lightweight and efficient data storage
- 🔒 **Password Hashing** - Secure password storage with bcrypt
- 📊 **RESTful API** - Clean and intuitive API endpoints
- 🧪 **API Testing** - Ready-to-use HTTP test files

## 🚀 Quick Start

### Prerequisites

- Go 1.21 or higher
- Git

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Go-rest-api-events
   ```

2. **Install dependencies**
   ```bash
   go mod download
   ```

3. **Run the application**
   ```bash
   go run main.go
   ```

The server will start on `http://localhost:8080`

### 📦 Dependencies

This project uses the following Go packages:

- **[Gin Web Framework](https://github.com/gin-gonic/gin)** - HTTP web framework
- **[SQLite3 Driver](https://github.com/mattn/go-sqlite3)** - SQLite database driver
- **[Bcrypt](https://golang.org/x/crypto)** - Password hashing
- **[JWT-Go](https://github.com/golang-jwt/jwt)** - JSON Web Token implementation

## 🏗️ Project Structure

```
├── main.go              # Application entry point
├── api.db              # SQLite database file
├── db/
│   └── db.go           # Database connection and initialization
├── models/
│   ├── event.go        # Event model and database operations
│   └── user.go         # User model and database operations
├── routes/
│   ├── routes.go       # Route registration
│   ├── events.go       # Event-related endpoints
│   ├── users.go        # User-related endpoints
│   └── register.go     # Registration endpoints
├── middleware/
│   └── authenticate.go # JWT authentication middleware
├── utils/
│   ├── hash.go         # Password hashing utilities
│   └── jwt.go          # JWT token utilities
└── api-test/           # HTTP test files for API endpoints
    ├── create-user.http
    ├── login.http
    ├── create-event.http
    ├── get-events.http
    └── ...
```

## 🔗 API Endpoints

### Authentication
- `POST /signup` - Create a new user account
- `POST /login` - User login (returns JWT token)

### Events
- `GET /events` - Get all events
- `GET /events/:id` - Get a specific event
- `POST /events` - Create a new event (requires authentication)
- `PUT /events/:id` - Update an event (requires authentication)
- `DELETE /events/:id` - Delete an event (requires authentication)

### Event Registration
- `POST /events/:id/register` - Register for an event (requires authentication)
- `DELETE /events/:id/register` - Cancel event registration (requires authentication)
- `GET /events/:id/registrations` - Get event registrations (requires authentication)

### Users
- `GET /users` - Get all users

## 🧪 Testing the API

The project includes pre-configured HTTP test files in the `api-test/` directory. You can use these with VS Code REST Client extension or any HTTP client.

### Example Usage:

1. **Create a user:**
   ```http
   POST http://localhost:8080/signup
   Content-Type: application/json

   {
       "email": "user@example.com",
       "password": "password123"
   }
   ```

2. **Login:**
   ```http
   POST http://localhost:8080/login
   Content-Type: application/json

   {
       "email": "user@example.com",
       "password": "password123"
   }
   ```

3. **Create an event (with JWT token):**
   ```http
   POST http://localhost:8080/events
   Content-Type: application/json
   Authorization: Bearer <your-jwt-token>

   {
       "name": "Tech Conference 2024",
       "description": "Annual technology conference",
       "location": "San Francisco, CA",
       "dateTime": "2024-10-10T10:00:00Z"
   }
   ```

## 🔧 Configuration

### Environment Variables

You can configure the following environment variables:

- `PORT` - Server port (default: 8080)
- `JWT_SECRET` - JWT signing secret (ensure this is secure in production)

### Database

The application uses SQLite by default. The database file (`api.db`) will be created automatically when you first run the application.

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🙋‍♂️ Support

If you have any questions or need help, please open an issue on GitHub.

---

**Built with ❤️ using Go and Gin Framework**