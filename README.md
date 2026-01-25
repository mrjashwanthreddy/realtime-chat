# Real-time Chat Application

![Java](https://img.shields.io/badge/Java-21-orange?style=flat-square&logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.10-green?style=flat-square&logo=spring)
![WebSocket](https://img.shields.io/badge/WebSocket-STOMP-blue?style=flat-square&logo=socket.io)
![Thymeleaf](https://img.shields.io/badge/Thymeleaf-3.1-green?style=flat-square&logo=thymeleaf)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3.8-purple?style=flat-square&logo=bootstrap)

A real-time chat application built with **Spring Boot** and **WebSocket** technology using the **STOMP** protocol over **SockJS**. This application enables instant messaging between multiple users with a clean, responsive web interface powered by **Thymeleaf** and **Bootstrap**.

## 👤 Author

**Jashwanth Reddy**

- **GitHub**: [@mrjashwanthreddy](https://github.com/mrjashwanthreddy)
- **LinkedIn**: [@jashwanth-java-developer](https://www.linkedin.com/in/jashwanth-java-developer/)
- **Instagram**: [@mrjashwanthreddy](https://www.instagram.com/mr.jashwanthreddy/)

## 🚀 Features

- **Real-time Messaging**: Instant message delivery using WebSocket technology
- **STOMP Protocol**: Reliable message-oriented middleware over WebSocket
- **SockJS Fallback**: Automatic fallback to HTTP streaming/polling when WebSocket is unavailable
- **Multi-User Support**: Multiple users can chat simultaneously in a shared chat room
- **Responsive UI**: Bootstrap-based interface that works on desktop and mobile devices
- **Auto-scroll**: Chat window automatically scrolls to show the latest messages
- **Simple Setup**: No database required - pure in-memory messaging
- **Cross-Origin Support**: CORS-enabled for flexible deployment options

## 📁 Project Structure

```
realtime-chat/
├── src/
│   ├── main/
│   │   ├── java/com/realtime/chat/
│   │   │   ├── RealtimeChatApplication.java      # Main Spring Boot application
│   │   │   ├── config/
│   │   │   │   └── WebSocketConfig.java          # WebSocket configuration
│   │   │   ├── controller/
│   │   │   │   └── ChatController.java           # Message handling controller
│   │   │   └── model/
│   │   │       └── ChatMessage.java              # Chat message data model
│   │   └── resources/
│   │       ├── application.properties            # Application configuration
│   │       └── templates/
│   │           └── chat.html                     # Chat UI (Thymeleaf template)
│   └── test/
│       └── java/com/realtime/chat/
│           └── RealtimeChatApplicationTests.java
├── Real-time-chat-HLD.png                        # High-level design diagram
├── pom.xml                                        # Maven dependencies
└── README.md
```

## 🛠️ Prerequisites

- **Java 21** or higher
- **Maven 3.6+**
- **Modern Web Browser** (Chrome, Firefox, Safari, Edge)

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/mrjashwanthreddy/realtime-chat.git
cd realtime-chat
```

### 2. Build the Application

Using Maven Wrapper (recommended):

```bash
# Windows
mvnw.cmd clean install

# Linux/Mac
./mvnw clean install
```

Or using Maven:

```bash
mvn clean install
```

### 3. Run the Application

Using Maven Wrapper:

```bash
# Windows
mvnw.cmd spring-boot:run

# Linux/Mac
./mvnw spring-boot:run
```

Or using Maven:

```bash
mvn spring-boot:run
```

The application will start on `http://localhost:8080`

### 4. Access the Chat Application

Open your web browser and navigate to:

```
http://localhost:8080/chat
```

## 🎯 Usage

### Starting a Chat Session

1. Open the application at `http://localhost:8080/chat`
2. Enter your name in the **"Your name"** field
3. Type your message in the **"Type your message here..."** field
4. Click the **Send** button or press Enter to send your message
5. Your message will appear in the chat window for all connected users

### Multi-User Chat

1. Open the application in multiple browser tabs or different browsers
2. Enter different names in each session
3. Send messages from any session
4. All messages will be broadcast to all connected users in real-time

### Features in Action

- **Real-time Updates**: Messages appear instantly across all connected clients
- **Auto-scroll**: Chat window automatically scrolls to show new messages
- **Connection Status**: Send button is disabled until WebSocket connection is established
- **Message Format**: Messages display as "Sender Name: Message Content"

## 🏗️ Architecture

### High-Level Design

![Real-time Chat HLD](Real-time-chat-HLD.png)

### Backend (Spring Boot + WebSocket)

**Key Components:**

1. **WebSocketConfig**: Configures WebSocket endpoints and message broker
   - Registers `/chat` endpoint with SockJS support
   - Enables simple in-memory message broker for `/topic` destinations
   - Sets application destination prefix to `/app`
   - Allows connections from `http://localhost:5173` (CORS)

2. **ChatController**: Handles incoming messages and broadcasts to subscribers
   - `@MessageMapping("/sendMessage")`: Receives messages from clients
   - `@SendTo("/topic/messages")`: Broadcasts messages to all subscribers
   - `@GetMapping("/chat")`: Serves the chat UI page

3. **ChatMessage**: Data model for chat messages
   - `id`: Message identifier
   - `sender`: Name of the message sender
   - `content`: Message text content

**WebSocket Flow:**

```
Client → /app/sendMessage → ChatController → /topic/messages → All Subscribers
```

### Frontend (Thymeleaf + Bootstrap + SockJS + STOMP)

**Tech Stack:**

- **Thymeleaf**: Server-side template engine
- **Bootstrap 5.3.8**: Responsive UI framework
- **SockJS 1.x**: WebSocket emulation library
- **STOMP.js 2.3.1**: STOMP protocol client

**Key Features:**

- **Connection Management**: Automatic WebSocket connection on page load
- **Message Subscription**: Subscribes to `/topic/messages` for receiving broadcasts
- **Message Publishing**: Sends messages to `/app/sendMessage` endpoint
- **Dynamic UI Updates**: Real-time message rendering in chat window
- **Responsive Design**: Mobile-friendly interface with Bootstrap

**JavaScript Functions:**

- `connect()`: Establishes WebSocket connection using SockJS and STOMP
- `sendMessage()`: Sends chat messages to the server
- `showMessage()`: Displays received messages in the chat window
- `setConnected()`: Enables/disables send button based on connection status

## 🔧 Configuration

### Application Properties

Edit `src/main/resources/application.properties`:

```properties
# Application Name
spring.application.name=realtime-chat

# Server Configuration (optional)
# server.port=8080
```

### WebSocket Configuration

Edit `src/main/java/com/realtime/chat/config/WebSocketConfig.java`:

**Change CORS Allowed Origins:**

```java
registry.addEndpoint("/chat")
        .setAllowedOrigins("http://localhost:5173", "http://yourdomain.com")
        .withSockJS();
```

**Modify Message Broker Prefixes:**

```java
// Message broker destination prefix
registry.enableSimpleBroker("/topic", "/queue");

// Application destination prefix
registry.setApplicationDestinationPrefixes("/app");
```

### Frontend Configuration

Edit `src/main/resources/templates/chat.html`:

**Change WebSocket Endpoint:**

```javascript
var socket = new SockJS("/chat"); // Change endpoint if needed
```

**Modify Subscription Topic:**

```javascript
stompClient.subscribe("/topic/messages", function (message) {
  showMessage(JSON.parse(message.body));
});
```

## 📝 API Documentation

### WebSocket Endpoints

#### 1. SockJS Connection Endpoint

**Endpoint:** `/chat`

**Protocol:** SockJS over WebSocket

**Description:** Main WebSocket connection endpoint with SockJS fallback support

**Connection Example (JavaScript):**

```javascript
var socket = new SockJS("http://localhost:8080/chat");
var stompClient = Stomp.over(socket);
stompClient.connect({}, function (frame) {
  console.log("Connected: " + frame);
});
```

#### 2. Send Message Destination

**Destination:** `/app/sendMessage`

**Protocol:** STOMP

**Message Format:**

```json
{
  "id": null,
  "sender": "John Doe",
  "content": "Hello, everyone!"
}
```

**Example (JavaScript):**

```javascript
var chatMessage = {
  sender: "John Doe",
  content: "Hello, everyone!",
};
stompClient.send("/app/sendMessage", {}, JSON.stringify(chatMessage));
```

#### 3. Subscribe to Messages

**Topic:** `/topic/messages`

**Protocol:** STOMP

**Description:** Subscribe to receive all broadcast messages

**Example (JavaScript):**

```javascript
stompClient.subscribe("/topic/messages", function (message) {
  var chatMessage = JSON.parse(message.body);
  console.log(chatMessage.sender + ": " + chatMessage.content);
});
```

### HTTP Endpoints

#### Get Chat Page

**Endpoint:** `GET /chat`

**Description:** Serves the chat application UI

**Response:** HTML page (Thymeleaf template)

**Example:**

```bash
curl http://localhost:8080/chat
```

## 🧪 Testing

### Backend Testing

Run unit tests:

```bash
./mvnw test
```

### Manual Testing

**Single User Test:**

1. Open `http://localhost:8080/chat`
2. Enter your name
3. Send a message
4. Verify message appears in chat window

**Multi-User Test:**

1. Open the application in two different browser tabs
2. Enter different names in each tab (e.g., "Alice" and "Bob")
3. Send a message from the first tab
4. Verify the message appears in both tabs
5. Send a message from the second tab
6. Verify the message appears in both tabs

**Connection Test:**

1. Open browser developer console (F12)
2. Navigate to `http://localhost:8080/chat`
3. Check console for "Connected: " message
4. Verify send button is enabled after connection

**SockJS Fallback Test:**

1. Disable WebSocket in browser (using browser extensions or developer tools)
2. Reload the application
3. Verify chat still works using HTTP streaming/polling

## 🚀 Deployment

### Build JAR

```bash
./mvnw clean package
```

The JAR file will be created in `target/realtime-chat-0.0.1-SNAPSHOT.jar`

### Run JAR

```bash
java -jar target/realtime-chat-0.0.1-SNAPSHOT.jar
```

### Environment Variables

```bash
# Change server port
export SERVER_PORT=9090
java -jar target/realtime-chat-0.0.1-SNAPSHOT.jar --server.port=${SERVER_PORT}
```

### Docker Deployment (Optional)

Create a `Dockerfile`:

```dockerfile
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY target/realtime-chat-0.0.1-SNAPSHOT.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

Build and run:

```bash
docker build -t realtime-chat .
docker run -p 8080:8080 realtime-chat
```

### Production Deployment Considerations

1. **CORS Configuration**: Update allowed origins in `WebSocketConfig.java`
2. **Message Broker**: Consider using external message broker (RabbitMQ, ActiveMQ) for scalability
3. **Load Balancing**: Configure sticky sessions for WebSocket connections
4. **SSL/TLS**: Enable HTTPS for secure WebSocket connections (WSS)
5. **Monitoring**: Add logging and monitoring for WebSocket connections

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 🐛 Troubleshooting

### Common Issues

**Problem:** Port 8080 already in use

```
Solution: Change port in application.properties or stop the conflicting service
server.port=9090
```

**Problem:** WebSocket connection fails

```
Solution:
1. Check if application is running on http://localhost:8080
2. Verify firewall settings allow WebSocket connections
3. Check browser console for error messages
4. Ensure CORS settings in WebSocketConfig allow your origin
```

**Problem:** Messages not appearing in chat

```
Solution:
1. Open browser developer console and check for errors
2. Verify WebSocket connection is established (look for "Connected: " message)
3. Check that send button is enabled
4. Ensure sender name is filled in
```

**Problem:** SockJS fails to connect

```
Solution:
1. Verify the endpoint path is correct (/chat)
2. Check server logs for connection errors
3. Ensure SockJS and STOMP.js libraries are loaded correctly
4. Try clearing browser cache and reloading
```

**Problem:** Build fails with compilation errors

```
Solution:
1. Ensure Java 21 is installed: java -version
2. Clean and rebuild: ./mvnw clean install
3. Check Maven version: mvn -version (should be 3.6+)
```

## 🔮 Future Enhancements

- [ ] **User Authentication**: Add login/registration system
- [ ] **Private Messaging**: One-to-one chat functionality
- [ ] **Chat Rooms**: Multiple chat rooms with different topics
- [ ] **Message Persistence**: Store chat history in database (MongoDB, PostgreSQL)
- [ ] **File Sharing**: Upload and share images/files in chat
- [ ] **Typing Indicators**: Show when users are typing
- [ ] **Online Users List**: Display list of currently connected users
- [ ] **Message Timestamps**: Show when each message was sent
- [ ] **Emoji Support**: Rich text and emoji picker
- [ ] **Message Editing/Deletion**: Edit or delete sent messages
- [ ] **User Profiles**: Avatar and profile customization
- [ ] **Push Notifications**: Desktop/mobile notifications for new messages
- [ ] **Message Search**: Search through chat history
- [ ] **Dark Mode**: Theme customization
- [ ] **Scalability**: Redis-backed message broker for horizontal scaling

## 📚 Technologies Used

### Backend

- **Spring Boot 3.5.10**: Application framework
- **Spring WebSocket**: WebSocket support
- **Spring Messaging**: STOMP messaging protocol
- **Lombok**: Reduce boilerplate code
- **Maven**: Dependency management and build tool

### Frontend

- **Thymeleaf**: Server-side template engine
- **Bootstrap 5.3.8**: CSS framework
- **SockJS 1.x**: WebSocket emulation
- **STOMP.js 2.3.1**: STOMP protocol client
- **Vanilla JavaScript**: Client-side logic

## 📖 Learning Resources

- [Spring WebSocket Documentation](https://docs.spring.io/spring-framework/reference/web/websocket.html)
- [STOMP Protocol Specification](https://stomp.github.io/)
- [SockJS Documentation](https://github.com/sockjs/sockjs-client)
- [WebSocket API (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket)

## 📞 Support

For issues, questions, or suggestions:

- Open an issue on GitHub
- Contact: [@mrjashwanthreddy](https://github.com/mrjashwanthreddy)

**Made with ❤️ by Jashwanth Reddy**
