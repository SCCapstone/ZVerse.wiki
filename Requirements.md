Detailed Design:
    
https://github.com/SCCapstone/ZVerse/wiki/Design

Requirements for a 3D brick model with real time edits:  

- Client Interactions
    - Receive brick model
    - Receive 3D character models' specifications
    - Receive CSS file from client
    - Request a copy of Index.html from client
    - Forward our design to ZVerse for confirmation (somethings need to be confirmed)
- Design webpage application/workflow
    - HTML
        - Header from Index.html
        - Form options
        - Window/Widget for WebGL 
    - CSS 
        - Implement the file from the client
        - Edit client's file on a needed basis (minimize changes)
    - JavaScript
        - Implement workflow
        - Synchronize text-boxes and WebGL window
    - WebGL
        - Implement viewing window for WebGL
        - Implement addition of character models
    - Blender
        - Create 3D character models
        - Dependent on font of choice of client
  