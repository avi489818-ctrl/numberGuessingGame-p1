# Java Number Guessing Game

**Internship project:** DecodeLabs Java Programming - Project 1  
**File:** `NumberGame.java`

## About
The program chooses a random number from 1 to 100. The player keeps guessing until the correct number is entered. The program gives a hint when the guess is too low or too high and counts the attempts.

## Requirements
- Java JDK 21 (already suitable for this project)
- VS Code (optional; you can also use a terminal)

## Run in VS Code
1. Extract this ZIP file.
2. Open the extracted `JavaInternship_NumberGuessingGame` folder in VS Code.
3. Open **Terminal → New Terminal**.
4. Confirm the terminal is in the folder containing `NumberGame.java`.
5. Compile:
   ```powershell
   javac NumberGame.java
   ```
6. Run:
   ```powershell
   java NumberGame
   ```

If `java NumberGame` says it cannot find the main class, run `dir` and confirm that `NumberGame.java` is in the current folder. Then run `javac NumberGame.java` again and check that `NumberGame.class` is created.

## Concepts used
- `Random` to generate a number
- `Scanner` to read keyboard input
- `while` loop to repeat guesses
- `if / else if / else` to compare the guess
- A counter to track attempts
