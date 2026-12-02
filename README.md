# Calculator

Calculator's a small instrument that has made basic calculations and even complex ones a bit easier on the mind.

## Project Objective
This project serves to display a simple program using python as the main language, to display Graphic User Interface(GUI) programming abilities - focusing on Python Tkinter as the interfac, and then backend functions such as calculations, to be done in python, encoporating basic list, strings and basic functionality in python.

## Code Stack
Python
  - Tkinter
  - Basic Python Operators

## Project Description
This applictaion has two parts the User Interface and the functionality.
  - User Interface: This will be the part the user will interact with and press buttons to use and engage with the associated fucntions to do the calculations and the processes asscociated with the calculator
  - Functionality: This is the functions and processes python runs to execute the request for calculations the user will be doing. This will inlcude error handling and processing the information.

## System Design
This application uses the command design to execute its calculation. This application has 3 layers.
  - User interface, where the user interacts with the application and adds their inputs. This houses the buttons, and the displays
  the equation and the resultant
  - Command interface, this houeses the command to execute and return the resultant from the backend after all calculations
  - Backend interface, where the calculations are done using the equation passed through the command centre and returns the answer.

This project has to environment, dev(development) and production, dev serves a means for development & testing grounds, and production serves an environment to hold running & executable code that has the fully functioning app.
