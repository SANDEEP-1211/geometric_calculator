# geometric_calculator
<img width="1184" height="800" alt="image" src="https://github.com/user-attachments/assets/9a2a8159-7b7d-408e-9ece-a3f15cb9cecd" />


## Overview
This project implements a **2D Geometry Calculator** using a custom
**REPL (Read–Evaluate–Print Loop)**. Users can interactively create
geometric objects and perform geometric computations using
text-based commands.

The application is designed as a **controlled REPL**, meaning only
predefined geometry commands are supported. This ensures safety,
clarity, and predictable behavior.

The project is implemented as a **web application using Flask**
with a terminal-like user interface.



## Features
- Create geometric objects:
  - Point
  - Line
  - Circle
  - Rectangle
- Perform geometric operations:
  - Distance between points
  - Length of a line
  - Area and circumference of a circle
  - Area and perimeter of a rectangle
- Interactive REPL-style command execution
- Web-based UI that mimics a terminal
- Command history and error handling
- Clean and centered user interface

## Project Structure

geometric_calculator/
│
├── app.py # Flask web server
├── geometry.py # Geometry logic + REPL engine
├── README.md
│
├── templates/
│ └── index.html # Web REPL UI
│
└── static/
└── style.css # UI styling

## Build, Setup, and Run Instructions

### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)

### Setup
Install Flask using pip:
```bash
pip install flask

### To RUN application:
python app.py

http://127.0.0.1:5000

## REPL Command Examples
Creating Objects
A = Point(1,2)
B = Point(5,4)
L = Line(A,B)
C = Circle(A,3)
R = Rectangle(A,B)

##Performing Operations
A.distance(B)
L.length()
C.area()
C.circumference()
R.area()
R.perimeter()

##Screenshots
<img width="726" height="564" alt="image" src="https://github.com/user-attachments/assets/1a72ed60-4a35-46f0-8bcc-87a24d520551" />
<img width="747" height="561" alt="image" src="https://github.com/user-attachments/assets/783d5e03-85fe-434f-8b05-bbdeb24021f4" />
<img width="717" height="571" alt="image" src="https://github.com/user-attachments/assets/f31db16f-5013-4a3b-bbd5-b133eb969fc0" />
<img width="728" height="557" alt="image" src="https://github.com/user-attachments/assets/62150e13-38a9-4f2d-8ca2-8cb37ed0dcbf" />
<img width="774" height="581" alt="image" src="https://github.com/user-attachments/assets/ed89fc39-d7a4-4e95-9b76-7e9d7a7d2b70" />
<img width="765" height="593" alt="image" src="https://github.com/user-attachments/assets/32d26393-eab6-4824-ba3c-afae4b0f3f21" />



##High-Level Design

The application follows a layered architecture:

1. Geometry Layer

Implements geometry classes: Point, Line, Circle, Rectangle

Contains logic for distance, area, and perimeter calculations

Avoids using built-in math libraries

##2. REPL Engine

Reads user commands as strings

Parses commands using string-based pattern matching

Executes only predefined geometry operations

Stores objects in a shared dictionary

Does not use eval for safety

##3. Web Layer

Flask handles HTTP requests

Frontend sends one command at a time to the backend

Backend executes the command and returns the result

Output is displayed in a terminal-like UI

###Assumptions and Known Issues
##Assumptions

Commands follow a fixed grammar

Variable names are case-sensitive

Objects must be created before being used

One command is executed at a time

This is not a full Python interpreter

##Known Issues

No support for arbitrary Python syntax

No auto-completion or syntax highlighting

No graphical visualization of shapes

Data is stored in memory and resets on restart

##Challenges Faced

Designing a safe REPL without using eval

Parsing commands accurately using string operations

Maintaining state across multiple web requests

Converting a terminal-based REPL into a web-based application

Aligning and centering the UI using CSS

##Additional Notes

The REPL-based design mimics real programming tools

The web interface improves usability while keeping logic unchanged

The project can be extended with:

Shape visualization

Command auto-completion

Persistent storage

Online deployment













