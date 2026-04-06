
This is a simple **Number Guessing Game** built using Python.
The program randomly selects a number between **1 and 100**, and the user has to guess it. After each guess, the program provides hints to guide the user.

---
🚀 Features

* Generates a random number every time you run the program
* Provides hints like:

  * "Higher number please!"
  * "Lower number please!"
* Counts the number of attempts taken to guess correctly
* Handles invalid input (if improved version is used)

---

🛠️ Technologies Used

* Python
* `random` module

---

📂 How It Works

1. The program generates a random number between 1 and 100
2. The user enters a guess
3. The program compares the guess with the actual number:

   * If the guess is too high → shows "Lower number please!"
   * If the guess is too low → shows "Higher number please!"
4. The loop continues until the correct number is guessed
5. Finally, it displays the number of attempts taken

---

▶️ How to Run

1. Make sure Python is installed on your system
2. Copy the code into a `.py` file (e.g., `guess_game.py`)
3. Open terminal or command prompt
4. Run the file using:

   ```
   python guess_game.py
   ```

---

💡 Example Output

```
Guess a number: 50
Higher number please!
Guess a number: 75
Lower number please!
Guess a number: 63
You have guessed the number correctly in 3 attempts.
---


