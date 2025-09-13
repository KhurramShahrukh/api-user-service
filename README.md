# User Service - Microservice

A comprehensive user management microservice with full CRUD operations, search functionality, and robust error handling.

## 🚀 Quick Start

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Environment is already configured:**
   ```bash
   # .env file is already created with default values
   # Edit .env file if you need to change any configuration
   ```

3. **Start the service:**
   ```bash
   npm start
   ```

4. **For development with auto-reload:**
   ```bash
   npm run dev
   ```

## 📡 API Endpoints

### Health Check
- `GET /health` - Service health status and metrics

### User Management
- `GET /` - Get all users with pagination support
- `GET /:id` - Get user by ID
- `POST /` - Create new user
- `PUT /:id` - Update user (full update)
- `PATCH /:id` - Partial update user
- `DELETE /:id` - Delete user

### Search & Filtering
- `GET /search/:query` - Search users by name, email, or role
- `GET /?role=admin` - Filter users by role
- `GET /?email=example.com` - Filter users by email domain

## 🧪 Testing

The service will be available at `http://localhost:3001`

### Test Commands

```bash
# Health check
curl http://localhost:3001/health

# Get all users
curl http://localhost:3001/

# Get user by ID
curl http://localhost:3001/1

# Create new user
curl -X POST http://localhost:3001/ \
  -H "Content-Type: application/json" \
  -d '{"name":"John Doe","email":"john@example.com","role":"user"}'

# Update user
curl -X PUT http://localhost:3001/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"John Updated","email":"john.updated@example.com","role":"admin"}'

# Search users
curl http://localhost:3001/search/john

# Delete user
curl -X DELETE http://localhost:3001/1
```

## ⚙️ Configuration

Edit `.env` file to configure:

### Core Settings
- **PORT**: Server port (default: 3001)
- **NODE_ENV**: Environment (development/production)

### Security & CORS
- **CORS_ORIGIN**: CORS origin (default: *)
- **HELMET_ENABLED**: Enable security headers (default: true)

### Future Database Configuration
- **DB_HOST**: Database host
- **DB_PORT**: Database port
- **DB_NAME**: Database name
- **DB_USER**: Database username
- **DB_PASSWORD**: Database password

### Future Authentication
- **JWT_SECRET**: JWT secret key
- **JWT_EXPIRES_IN**: JWT expiration time

### Future Rate Limiting
- **RATE_LIMIT_WINDOW_MS**: Rate limit window
- **RATE_LIMIT_MAX_REQUESTS**: Max requests per window

## 🏗️ Architecture

### Data Model
```javascript
{
  id: number,
  name: string,
  email: string,
  role: 'user' | 'admin',
  createdAt: string,
  updatedAt: string
}
```

### Service Features
- **In-Memory Storage**: Currently uses in-memory storage for demo
- **Input Validation**: Comprehensive request validation
- **Error Handling**: Structured error responses
- **Search Functionality**: Full-text search across user fields
- **Health Monitoring**: Service health and metrics endpoint

## ✨ Features

### Core Functionality
- **CRUD Operations**: Complete user lifecycle management
- **Search & Filter**: Advanced user search capabilities
- **Input Validation**: Request data validation and sanitization
- **Error Handling**: Comprehensive error responses

### Security
- **CORS Support**: Configurable cross-origin requests
- **Helmet Integration**: Security headers
- **Input Sanitization**: XSS protection
- **Rate Limiting**: Ready for rate limiting implementation

### Monitoring
- **Health Checks**: Service availability monitoring
- **Request Logging**: HTTP request logging
- **Error Tracking**: Detailed error logging
- **Performance Metrics**: Response time tracking

### Data Management
- **Unique Constraints**: Email uniqueness validation
- **Data Validation**: Required field validation
- **Soft Updates**: Partial update support
- **Audit Trail**: Created/updated timestamps

## 🔧 Development

### Prerequisites
- Node.js 16+
- npm or yarn

### Scripts
- `npm start` - Start production server
- `npm run dev` - Start development server with auto-reload
- `npm test` - Run tests (to be implemented)

### Dependencies
- **express**: Web framework
- **cors**: Cross-origin resource sharing
- **helmet**: Security middleware
- **morgan**: HTTP request logger

### Project Structure
```
node-api-user-service/
├── app/
│   └── server.js          # Main server file
├── package.json           # Dependencies and scripts
├── env.example           # Environment variables template
├── .gitignore           # Git ignore rules
└── README.md            # This file
```

## 🚀 Production Deployment

### Environment Setup
1. Set `NODE_ENV=production`
2. Configure database connection (when implemented)
3. Set up authentication (when implemented)
4. Configure rate limiting (when implemented)

### Docker Support
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 3001
CMD ["npm", "start"]
```

### Database Integration (Future)
- PostgreSQL/MongoDB integration
- Connection pooling
- Migration support
- Backup strategies

## 📝 API Documentation

### Health Check Response
```json
{
  "status": "OK",
  "service": "User Service",
  "timestamp": "2024-01-01T00:00:00.000Z",
  "userCount": 3
}
```

### User Object
```json
{
  "id": 1,
  "name": "John Doe",
  "email": "john@example.com",
  "role": "user",
  "createdAt": "2024-01-01T00:00:00.000Z",
  "updatedAt": "2024-01-01T00:00:00.000Z"
}
```

### Error Response Format
```json
{
  "error": "Validation failed",
  "message": "Name and email are required"
}
```

### Success Response Format
```json
{
  "message": "User created successfully",
  "user": { /* user object */ }
}
```

## 🔄 API Gateway Integration

This service is designed to work with an API Gateway:

### Gateway Configuration
- **Service URL**: `http://localhost:3001` (local) or `http://user-service:3001` (Docker)
- **Health Endpoint**: `/health`
- **Route Prefix**: `/api/users`

### Request Flow
1. Client → API Gateway → User Service
2. User Service processes request
3. User Service → API Gateway → Client

## 🧪 Testing Strategy

### Unit Tests (Future)
- Service logic testing
- Validation testing
- Error handling testing

### Integration Tests (Future)
- API endpoint testing
- Database integration testing
- Gateway integration testing

### Load Testing (Future)
- Performance benchmarking
- Concurrent user testing
- Stress testing

## 🔮 Future Enhancements

### Planned Features
- **Database Integration**: PostgreSQL/MongoDB support
- **Authentication**: JWT-based authentication
- **Authorization**: Role-based access control
- **Rate Limiting**: Request rate limiting
- **Caching**: Redis-based caching
- **File Upload**: Profile picture upload
- **Email Verification**: User email verification
- **Password Management**: Secure password handling

### Scalability
- **Horizontal Scaling**: Multiple service instances
- **Load Balancing**: Service load distribution
- **Database Sharding**: Data partitioning
- **Caching Layer**: Distributed caching

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

MIT License - see LICENSE file for details
