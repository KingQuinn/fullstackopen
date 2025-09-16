```mermaid

    sequenceDiagram
    participant browser
    participant server

    browser->>server : Get https://studies.cs.helsinki.fi/exampleapp/spa
    activate server
    server-->>browser : HTML Document (spa)
    deactivate server

    browser->>server : Get https://studies.cs.helsinki.fi/exampleapp/main.css
    activate server
    server-->>browser : The CSS File
    deactivate server

    browser->>server : Get https://studies.cs.helsinki.fi/exampleapp/spa.js
    activate server
    server-->>browser : The JavaScript File (spa)
    deactivate server

    Note right of browser: The browser starts executing the JavaScript code that fetches the JSON of the spa document

    browser->>server : Get https://studies.cs.helsinki.fi/exampleapp/data.json
    activate server
    server-->>browser : [{ "content": "Kdj", "date": "2025-09-16" }, ... ]
    deactivate server 

    Note right of browser: The browser executes the callback function that renders the notes of the spa


```