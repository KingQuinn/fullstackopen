```mermaid

sequenceDiagram
    participant browser
    participant server

    browser->>server : Get https://studies.cs.helsinki.fi/exampleapp/notes
    activate server
    server-->>browser : HTML Document
    deactivate server

    browser->>server : Get https://studies.cs.helsinki.fi/exampleapp/main.css
    activate server
    server-->>browser : The CSS File
    deactivate server

    browser->>server : Get https://studies.cs.helsinki.fi/exampleapp/main.js
    activate server
    server-->>browser : The JavaScript File
    deactivate server

    Note right of browser: The browser starts executing the JavaScript code that fetches the JSON from the server

    browser->>server : Get https://studies.cs.helsinki.fi/exampleapp/data.json
    activate server
    server-->>browser : [{ "content": "Kdj", "date": "2025-09-16" }, ... ]
    deactivate server 

    Note right of browser: The browser executes the callback function that renders the notes

```