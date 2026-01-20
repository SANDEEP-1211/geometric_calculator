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



## Build, Setup, and Run Instructions

### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)

### Setup
Install Flask using pip:
```bash
pip install flask
python app.py
```

http://127.0.0.1:5000

## REPL Command Examples 

- Creating Objects:
  - A = Point(1,2)
  - B = Point(5,4)
  - L = Line(A,B)
  - C = Circle(A,3)
  - R = Rectangle(A,B)

## Performing Operations

- A.distance(B)
- L.length()
- C.area()
- C.circumference()
- R.area()
- R.perimeter()

## Screenshots

<img width="699" height="542" alt="Circle" src="https://github.com/user-attachments/assets/40e9915a-673a-4695-a21d-f417d34c69d4" />

<img width="697" height="548" alt="circumference" src="https://github.com/user-attachments/assets/0df6f3b3-e2a7-4e28-971c-d9ec0e941984" />

<img width="699" height="536" alt="home page" src="https://github.com/user-attachments/assets/c40afa02-baf7-4d10-b5dd-cbf6dd293ede" />

<img width="696" height="557" alt="Line" src="https://github.com/user-attachments/assets/0c78c5fe-8e9c-4500-ac59-b0fe6bc8f4a2" />

<img width="698" height="564" alt="Point" src="https://github.com/user-attachments/assets/9891bb9f-b488-4273-9408-6c7124d75fb4" />

<img width="697" height="546" alt="Rectangle area" src="https://github.com/user-attachments/assets/c1522518-be74-4571-925a-03ae6ce95e2b" />

<img width="703" height="546" alt="Rectangle perimeter" src="https://github.com/user-attachments/assets/7ab678ed-8a51-4086-9f7c-32bfb5846222" />


### High-Level Design

The application follows a layered architecture:

## 1. Geometry Layer

Implements geometry classes: Point, Line, Circle, Rectangle

Contains logic for distance, area, and perimeter calculations

Avoids using built-in math libraries

## 2. REPL Engine

Reads user commands as strings

Parses commands using string-based pattern matching

Executes only predefined geometry operations

Stores objects in a shared dictionary

Does not use eval for safety

## 3. Web Layer

Flask handles HTTP requests

Frontend sends one command at a time to the backend

Backend executes the command and returns the result

Output is displayed in a terminal-like UI

### Assumptions and Known Issues

## Assumptions

Commands follow a fixed grammar

Variable names are case-sensitive

Objects must be created before being used

One command is executed at a time

This is not a full Python interpreter

### Known Issues

No support for arbitrary Python syntax

No auto-completion or syntax highlighting

No graphical visualization of shapes

Data is stored in memory and resets on restart

### Challenges Faced

Designing a safe REPL without using eval

Parsing commands accurately using string operations

Maintaining state across multiple web requests

Converting a terminal-based REPL into a web-based application

Aligning and centering the UI using CSS

### Additional Notes

The REPL-based design mimics real programming tools

The web interface improves usability while keeping logic unchanged

The project can be extended with:

Shape visualization

Command auto-completion

Persistent storage

Online deployment













