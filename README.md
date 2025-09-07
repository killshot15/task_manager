# TaskFlow - Task Management Website

A comprehensive task management web application built with Spring Boot 3.x, Thymeleaf, and SQLite. Features user authentication, task CRUD operations, and a beautiful responsive UI with theme switching capabilities.

## 🚀 Features

- **User Authentication**: Secure sign-up and sign-in with BCrypt password encryption
- **Task Management**: Full CRUD operations for tasks (Create, Read, Update, Delete)
- **Responsive Design**: Beautiful UI with Bootstrap 5 and custom styling
- **Theme Support**: Light, dark, and night mode themes
- **Real-time Clock**: Analog and digital time display
- **RESTful API**: JSON API endpoints for task operations
- **Security**: Spring Security integration with form-based authentication
- **Database**: SQLite database with JPA/Hibernate

## 🛠 Tech Stack

- **Backend**: Java 17, Spring Boot 3.2.0
- **Frontend**: Thymeleaf, Bootstrap 5, Tailwind CSS (for auth pages)
- **Database**: SQLite with Spring Data JPA
- **Security**: Spring Security with BCrypt
- **Build Tool**: Maven
- **Architecture**: Layered architecture (Data, Service, Controller, Presentation)

## 📁 Project Structure

```
task-management-website/
├── src/
│   ├── main/
│   │   ├── java/com/taskwebsite/
│   │   │   ├── model/                 # Data Layer - JPA Entities
│   │   │   │   ├── Task.java
│   │   │   │   └── User.java
│   │   │   ├── repository/            # Data Access Layer - Spring Data JPA
│   │   │   │   ├── TaskRepository.java
│   │   │   │   └── UserRepository.java
│   │   │   ├── service/               # Business Logic Layer
│   │   │   │   ├── TaskService.java
│   │   │   │   └── UserService.java
│   │   │   ├── controller/            # API & Presentation Layer
│   │   │   │   ├── AuthController.java
│   │   │   │   └── TaskController.java
│   │   │   ├── config/                # Configuration
│   │   │   │   ├── SecurityConfig.java
│   │   │   │   └── DatabaseInitializer.java
│   │   │   └── TaskWebsiteApplication.java
│   │   ├── resources/
│   │   │   ├── templates/             # Thymeleaf Templates
│   │   │   │   ├── sign-in.html
│   │   │   │   ├── sign-up.html
│   │   │   │   └── tasks.html
│   │   │   ├── sql/
│   │   │   │   └── init.sql
│   │   │   └── application.properties
├── task_app.db                       # SQLite Database (auto-created)
├── .gitignore
├── pom.xml
└── README.md
```

## 🗄 Database Schema

### Users Table
```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username TEXT UNIQUE NOT NULL,
    password TEXT NOT NULL,
    full_name TEXT NOT NULL,
    email TEXT UNIQUE NOT NULL
);
```

### Tasks Table
```sql
CREATE TABLE tasks (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    user_id INTEGER NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

## 🔐 Test User

A test user is automatically created on application startup:

- **Email/Username**: `test@example.com`
- **Password**: `Test1234`
- **Full Name**: `Test User`

## 🚦 Getting Started

### Prerequisites

- Java 17 or higher
- Maven 3.6 or higher
- Git (optional)

### Installation & Running

1. **Clone or download the project**
   ```bash
   git clone <repository-url>
   cd task-management-website
   ```

2. **Build the project**
   ```bash
   mvn clean compile
   ```

3. **Run the application**
   ```bash
   mvn spring-boot:run
   ```

4. **Access the application**
   - Open your browser and navigate to: `http://localhost:8080`
   - You'll be redirected to the sign-in page
   - Use the test credentials or create a new account

## 🌐 User Flow

### Authentication Flow

1. **Start**: Navigate to `http://localhost:8080` → redirects to `/sign-in`
2. **Sign In**: 
   - Enter email and password
   - If valid → redirect to `/tasks`
   - If invalid → redirect to `/sign-up` with error message
3. **Sign Up**:
   - Fill registration form (name, email, password, confirm password, terms)
   - Validation: passwords match, email format, unique email, terms accepted
   - If valid → redirect to `/sign-in` with success message
   - If invalid → show errors on `/sign-up`

### Task Management Flow

1. **Tasks Page**: Accessible only after authentication
2. **View Tasks**: Table showing ID, Title, and Actions (Edit/Delete)
3. **Add Task**: Form to create new tasks (title only)
4. **Edit Task**: Modal popup to modify task title
5. **Delete Task**: Confirmation dialog before deletion

## 🔌 API Endpoints

### Authentication Endpoints
- `GET /sign-in` - Display login page
- `POST /login` - Process login (Spring Security)
- `GET /sign-up` - Display registration page
- `POST /sign-up` - Process registration
- `POST /logout` - Logout user

### Task Management Endpoints
- `GET /tasks` - Display tasks page
- `POST /tasks` - Create task via form

### REST API Endpoints (JSON)
- `GET /api/tasks` - List user's tasks
- `POST /api/tasks` - Create new task
- `PUT /api/tasks/{id}` - Update task
- `DELETE /api/tasks/{id}` - Delete task

## 🎨 UI Features

### Theme Support
- **Light Mode**: Default bright theme
- **Dark Mode**: Dark background with gold accents
- **Night Mode**: Black background with purple accents
- Theme preference saved in localStorage

### Responsive Design
- Mobile-first approach
- Bootstrap 5 grid system
- Adaptive layouts for different screen sizes

### Interactive Elements
- Animated floating shapes background
- Smooth transitions and hover effects
- Real-time analog and digital clocks
- Form validation with visual feedback
- Modal dialogs for task editing

## 🔒 Security Features

- **Password Encryption**: BCrypt with strength 10
- **CSRF Protection**: Enabled for forms, disabled for API endpoints
- **Session Management**: Secure session handling
- **Remember Me**: Optional persistent login (24 hours)
- **Route Protection**: Authentication required for `/tasks` and `/api/tasks/*`
- **User Isolation**: Users can only access their own tasks

## 🧪 Testing

### Manual Testing Steps

1. **Authentication Testing**:
   - Test sign-up with various inputs (valid/invalid email, password mismatch, etc.)
   - Test sign-in with correct and incorrect credentials
   - Test logout functionality

2. **Task Management Testing**:
   - Create tasks with different titles
   - Edit existing tasks
   - Delete tasks with confirmation
   - Test API endpoints with tools like Postman

3. **Security Testing**:
   - Try accessing `/tasks` without authentication
   - Test with different user accounts
   - Verify users can't access other users' tasks

### API Testing Examples

```bash
# Get tasks (requires authentication)
curl -X GET http://localhost:8080/api/tasks \
  -H "Cookie: JSESSIONID=your-session-id"

# Create task
curl -X POST http://localhost:8080/api/tasks \
  -H "Content-Type: application/json" \
  -H "Cookie: JSESSIONID=your-session-id" \
  -d '{"title": "New Task"}'

# Update task
curl -X PUT http://localhost:8080/api/tasks/1 \
  -H "Content-Type: application/json" \
  -H "Cookie: JSESSIONID=your-session-id" \
  -d '{"title": "Updated Task"}'

# Delete task
curl -X DELETE http://localhost:8080/api/tasks/1 \
  -H "Cookie: JSESSIONID=your-session-id"
```

## 🐛 Troubleshooting

### Common Issues

1. **Port 8080 already in use**:
   - Change port in `application.properties`: `server.port=8081`

2. **Database connection issues**:
   - Ensure SQLite JDBC driver is in classpath
   - Check file permissions for `task_app.db`

3. **Authentication not working**:
   - Clear browser cookies and session storage
   - Check if test user was created in database

4. **Styling issues**:
   - Ensure CDN links are accessible
   - Check browser console for CSS/JS errors

### Development Tips

- **Database Reset**: Delete `task_app.db` file to reset database
- **Debug Mode**: Set `logging.level.com.taskwebsite=DEBUG` in properties
- **Hot Reload**: Use `spring.thymeleaf.cache=false` for template changes

## 📝 License

This project is created for educational purposes. Feel free to use and modify as needed.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📞 Support

For issues or questions:
1. Check the troubleshooting section
2. Review the code comments for implementation details
3. Test with the provided test user credentials

---

**Happy Task Managing! 🎯**