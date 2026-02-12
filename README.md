# Real-Time Chat Application

A modern, real-time chat application built with Spring Boot and WebSocket technology.

## Features

- ✅ Real-time messaging using WebSocket/STOMP protocol
- ✅ User join/leave notifications
- ✅ Beautiful, responsive UI with gradient design
- ✅ Message timestamps
- ✅ Username-based color coding
- ✅ Auto-scroll to latest messages
- ✅ Clean and modern interface

## Technology Stack

### Backend
- **Spring Boot 3.2.0** - Application framework
- **Spring WebSocket** - Real-time communication
- **STOMP** - Simple Text Oriented Messaging Protocol
- **SockJS** - WebSocket fallback support
- **Lombok** - Reduce boilerplate code
- **Maven** - Build tool

### Frontend
- **HTML5/CSS3** - Modern web standards
- **JavaScript (ES6+)** - Client-side logic
- **SockJS Client** - WebSocket client library
- **STOMP.js** - STOMP protocol client

## Prerequisites

- Java 17 or higher
- Maven 3.6 or higher

## Project Structure

```
chat-application/
├── src/
│   ├── main/
│   │   ├── java/com/example/chat/
│   │   │   ├── ChatApplication.java          # Main application
│   │   │   ├── config/
│   │   │   │   └── WebSocketConfig.java      # WebSocket configuration
│   │   │   ├── controller/
│   │   │   │   ├── ChatController.java       # Message handling
│   │   │   │   └── WebSocketEventListener.java # Connection events
│   │   │   └── model/
│   │   │       └── ChatMessage.java          # Message model
│   │   └── resources/
│   │       ├── application.properties         # App configuration
│   │       └── static/
│   │           ├── index.html                # Main HTML page
│   │           ├── css/
│   │           │   └── style.css             # Styles
│   │           └── js/
│   │               └── main.js               # WebSocket client
└── pom.xml                                   # Maven dependencies
```

## How to Run

### Option 1: Using Maven

1. Navigate to project directory:
   ```bash
   cd chat-app
   ```

2. Run the application:
   ```bash
   mvn spring-boot:run
   ```

### Option 2: Using JAR

1. Build the project:
   ```bash
   mvn clean package
   ```

2. Run the JAR:
   ```bash
   java -jar target/chat-application-1.0.0.jar
   ```

### Option 3: Using IDE

1. Import the project as a Maven project
2. Run `ChatApplication.java` as a Java application

## Access the Application

Once the application is running:

1. Open your browser
2. Navigate to: `http://localhost:8080`
3. Enter your username
4. Start chatting!

**Tip:** Open multiple browser tabs/windows to test the real-time chat functionality.

## How It Works

### WebSocket Connection Flow

1. **User Joins:**
   - Client connects to `/ws` endpoint
   - Subscribes to `/topic/public` for broadcasts
   - Sends JOIN message to `/app/chat.addUser`

2. **Sending Messages:**
   - User types message and clicks send
   - Client sends to `/app/chat.sendMessage`
   - Server broadcasts to all subscribers at `/topic/public`

3. **User Leaves:**
   - WebSocket disconnect event triggered
   - Server sends LEAVE message to all active users

### Key Components

- **WebSocketConfig:** Configures STOMP endpoints and message broker
- **ChatController:** Handles incoming messages and broadcasts
- **WebSocketEventListener:** Manages connection lifecycle events
- **ChatMessage:** Data model with type (CHAT/JOIN/LEAVE), sender, content, timestamp

## Configuration

Edit `application.properties` to customize:

```properties
server.port=8080                    # Change port
spring.application.name=chat-app    # Application name
logging.level.com.example.chat=INFO # Logging level
```

## API Endpoints

### WebSocket Endpoints

- **Connection:** `ws://localhost:8080/ws`
- **Subscribe:** `/topic/public` (receive messages)
- **Send Message:** `/app/chat.sendMessage`
- **Add User:** `/app/chat.addUser`

## Troubleshooting

### Port Already in Use
```bash
# Change port in application.properties
server.port=8081
```

### WebSocket Connection Failed
- Check firewall settings
- Ensure no proxy blocking WebSocket
- Verify application is running

### Messages Not Appearing
- Check browser console for errors
- Verify WebSocket connection established
- Ensure username was entered correctly

## Future Enhancements

- [ ] Private messaging between users
- [ ] Message persistence (database integration)
- [ ] User authentication and authorization
- [ ] File/image sharing
- [ ] Typing indicators
- [ ] Message reactions
- [ ] Chat rooms/channels
- [ ] User online/offline status
- [ ] Message search functionality
- [ ] Dark mode

## License

This project is open source and available for educational purposes.

## Support

For issues or questions, please check the logs and browser console for error messages.
