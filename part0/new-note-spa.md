```mermaid
sequenceDiagram
    participant browser
    participant server

    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa
    activate server
    server-->>browser: 201 Created
    deactivate server

    Note right of browser: The browser renders the new node immediately. This is only a temporary, local change 
    Note right of browser:=> need to send to server to store permanently and sync with other users
```