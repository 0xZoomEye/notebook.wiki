```
graph TD
    A[外部客户端] -->|POST /proxy| B(NestJS REST API)
    B -->|execute| C[WebsocketGateway]
    C -->|emit| D{WebSocket 长连接}
    D -->|content script| E[Chrome Extension]
    E -->|fetch| F[目标网站]
    F -->|响应| E
    E -->|emit| D
    D -->|resolve| C
    C -->|HTTP 200| B
    B -->|真实响应| A

```
<img width="467" height="1152" alt="截屏2025-11-24 19 11 54" src="https://github.com/user-attachments/assets/b9383a23-39b3-4f37-88ae-3861ddba43c0" />
