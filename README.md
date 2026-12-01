
# EX-1 Developing a Simple Webserver

Date:1/12/2026

### AIM:

To develop a simple webserver to serve html pages and display the Windows Specifications of your Laptop.

### DESIGN STEPS:

Step 1:
HTML content creation.

Step 2:
Design of webserver workflow.

Step 3:
Implementation using Python code.

Step 4:
Import the necessary modules.

Step 5:
Define a custom request handler.

Step 6:
Start an HTTP server on a specific port.

Step 7:
Run the Python script to serve web pages.

Step 8:
Serve the HTML pages.

Step 9:
Start the server script and check for errors.

Step 10:
Open a browser and navigate to http://127.0.0.1:8000 (or the assigned port).

### PROGRAM:
```html
<!--index.html-->

<!DOCTYPE html>
<html>
<head>
    <title>Windows Specifications</title>
</head>
<body>
    <h1>My Laptop Specifications</h1>

    <h2>Windows Information</h2>
    <p id="specs">Windows specifications will be displayed here.</p>

</body>
</html>
```

```python
#server.py

import http.server
import socketserver
import platform

PORT = 8000

class MyHandler(http.server.SimpleHTTPRequestHandler):

    def do_GET(self):
        if self.path == '/':
            self.send_response(200)
            self.send_header('Content-type', 'text/html')
            self.end_headers()

            specs = f"""
            <html>
            <head>
                <title>Windows Specifications</title>
            </head>
            <body>
                <h1>My Laptop Specifications</h1>
                <h2>System Information</h2>

                <p>Operating System: {platform.system()}</p>
                <p>Windows Version: {platform.version()}</p>
                <p>Machine: {platform.machine()}</p>
                <p>Processor: {platform.processor()}</p>
                
            </body>
            </html>
            """

            self.wfile.write(specs.encode())

        else:
            self.send_error(404, "Page Not Found")

with socketserver.TCPServer(("", PORT), MyHandler) as server:
    print("Server started at http://127.0.0.1:8000")
    server.serve_forever()
```
### OUTPUT:
<img width="1920" height="1080" alt="Screenshot (36)" src="https://github.com/user-attachments/assets/2fef9ff3-4629-458c-991f-75cf83640a46" />

### RESULT:

The program for implementing simple webserver is executed successfully.
