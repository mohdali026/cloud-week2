# The path of a web request

```mermaid
sequenceDiagram
    participant B as My browser
    participant D as DNS server
    participant S as Web server
    B->>D: 1. What is the IP address of example.com? (UDP 53)
    D-->>B: 2. Here is the IP address
    B->>S: 3. SYN (TCP 443)
    S-->>B: 4. SYN-ACK
    B->>S: 5. ACK, connected
    B<<->>S: 6. Certificate and key (TLS)
    B->>S: 7. GET / (HTTP, encrypted)
    S-->>B: 8. 200 OK and the page
```
