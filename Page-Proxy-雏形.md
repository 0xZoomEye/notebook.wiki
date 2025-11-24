graph TD
    A[外部客户端] -->|POST /proxy| B(NestJS REST API)
    B -->|execute(cmd)| C[WebsocketGateway]
    C -->|emit('message')| D{WebSocket 长连接}
    D -->|content script| E[Chrome Extension]
    E -->|fetch()| F[目标网站]
    F -->|响应| E
    E -->|emit('message')| D
    D -->|resolve()| C
    C -->|HTTP 200| B
    B -->|真实响应| A

    style E fill:#f9f,stroke:#333,stroke-width:2px
    style F fill:#bbf,stroke:#333