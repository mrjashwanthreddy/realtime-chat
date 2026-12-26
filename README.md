![Real-time Chat — Java 21   /   STOMP   /   SockJS](docs/banner.svg)

<p align="center">
  <a href="#how-it-works">How it works</a> &nbsp; · &nbsp; <a href="#run-locally"><strong>Run locally</strong></a> &nbsp; · &nbsp; <a href="#try-it">Try it</a> &nbsp; · &nbsp; <a href="https://github.com/mrjashwanthreddy">Developer profile ↗</a>
</p>

Open two browser tabs, send a message in one and watch it appear in both. This small Spring Boot application shows exactly how **one STOMP message reaches multiple subscribers**.

## How it works

```mermaid
sequenceDiagram
  participant A as Tab A
  participant S as Spring broker
  participant C as Chat controller
  participant B as Tab B
  A->>S: Subscribe /topic/messages
  B->>S: Subscribe /topic/messages
  A->>S: Send /app/sendMessage
  S->>C: Dispatch /sendMessage
  C-->>S: Return message
  S-->>A: Broadcast
  S-->>B: Broadcast
```

| Route | Responsibility |
| --- | --- |
| `GET /chat` | Render the [Thymeleaf page](src/main/resources/templates/chat.html) |
| `/chat` | Establish the SockJS connection from that page |
| `/app/sendMessage` | Dispatch the payload to [ChatController](src/main/java/com/realtime/chat/controller/ChatController.java) |
| `/topic/messages` | Broadcast to connected subscribers through the [simple broker](src/main/java/com/realtime/chat/config/WebSocketConfig.java) |

## Run locally

Use **JDK 21** and Maven. From the repository root, run the wrapper in PowerShell or use `sh mvnw spring-boot:run` on macOS or Linux.

```powershell
.\mvnw.cmd spring-boot:run
```

Open [localhost:8080/chat](http://localhost:8080/chat). The browser loads SockJS and STOMP from public CDNs. The application uses local file-backed H2, so run it from a writable directory.

## Try it

1. Open the page in two tabs. Wait until the Send button is enabled in both.
2. Enter a sender and message in the first tab. The [message object](src/main/java/com/realtime/chat/model/ChatMessage.java) has two fields.

```json
{"sender":"Asha","content":"Can you see this in the other tab?"}
```

3. Reply from the second tab. Both tabs should display both messages. Refresh one tab to see the boundary between live delivery and history.

**Why does the history disappear?** The handler returns the received object directly. It does not save or replay messages. The sender is supplied by the client, so treat this as a local demo with a shared room.

<details>
<summary>Connection troubleshooting and architecture drawing</summary>

If Send stays disabled, check the browser console for blocked CDN scripts and inspect the SockJS handshake under `/chat/info`. Use the bundled page first. The broker configuration also lists `http://localhost:5173` for a separate development client.

[Open the original architecture diagram](Real-time-chat-HLD.png)

</details>

---

**[Jashwanth Reddy Karumudi](https://github.com/mrjashwanthreddy)** &nbsp; · &nbsp; [LinkedIn](https://www.linkedin.com/in/jashwanth-java-developer/) &nbsp; · &nbsp; Next project → [MCP Help Desk](https://github.com/mrjashwanthreddy/mcpserverremote)
