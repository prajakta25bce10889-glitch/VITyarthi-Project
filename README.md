# Project Overview-
This project is a command-line interface (CLI) implementation of the classic two-player game, Rock, Paper, Scissors. Developed in Python, the application serves as a foundational example for demonstrating essential programming principles, including conditional logic, user input handling, and external library integration for randomization.

# Objective-
The objective is to provide a clean, functional demonstration of fundamental Python programming structures suitable for educational purposes and portfolio showcasing.

# Features and Functionality-
The application incorporates the following technical features:

# 1.Algorithmic Decision Making- 
The computer opponent's move is generated using the random module to ensure statistical impartiality.

# 2.Input Validation- 
Implements a control loop to reject user input outside the required numerical range (1, 2, or 3), ensuring application stability.

# 3.Game State Processing- 
Determines the round outcome (Player Win, Computer Win, or Draw) through a structured set of conditional statements.

# 4.Standard I/O- 
Provides clear, sequential output detailing the rules, current selections, and the result of the round.

# 5.Replay Mechanism- 
Utilizes a persistent while loop to allow for continuous gameplay until the user explicitly initiates termination.

# Execution and Deployment-
# Prerequisites-
The application requires Python 3.x to be installed on the host system. No external non-standard libraries are required.

# Steps to Install & Run the Project-
# File Naming- 
Save the source code (provided in rps_game.py) as rps_game.py.

# Environment Setup-
Open a terminal or command prompt and navigate to the directory where you saved the file.

# Command Execution-
Initiate the script using the following command:
# python rps_game.py


# Instructions for Testing-

The application can be tested by executing the following steps and verifying the expected behavior-

Test Case 1 (Valid Input)- Enter '1', '2', or '3' when prompted. Verify that the computer makes a choice and the correct winner is determined based on the rules.

Test Case 2 (Input Validation - Alpha)- Enter a non-numeric character (e.g., 'a' or 'Rock'). Verify that the program prompts for valid input (using a standard Python ValueError or equivalent internal check).

Test Case 3 (Input Validation - Out of Range)- Enter a number outside the valid range (e.g., '0' or '4'). Verify that the program rejects the input and asks for a valid choice.

Test Case 4 (Replay)- After a round, enter 'Y' or 'y'. Verify that a new game round starts.

Test Case 5 (Termination)- After a round, enter 'N' or 'n'. Verify that the game prints the exit message and terminates the program.

# Screenshots
<img width="903" height="506" alt="image" src="https://github.com/user-attachments/assets/ab823dfd-15ef-4968-9ac0-bf1c22798c42" />
<img width="903" height="508" alt="image" src="https://github.com/user-attachments/assets/948ac6ec-3c25-4ddc-9368-71fba34c1377" />
<img width="899" height="504" alt="image" src="https://github.com/user-attachments/assets/8e6c07f1-b955-4aff-bc34-6a01257b9755" />
<img width="897" height="505" alt="image" src="https://github.com/user-attachments/assets/e91f94b4-d10d-44c9-bdc3-61033eaec4b2" />






