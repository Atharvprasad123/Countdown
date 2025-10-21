# ⏳ Python Countdown Timer

A simple, command-line countdown timer. The user enters a total time in seconds, and the script counts down to zero, displaying the remaining time in a `HH:MM:SS` format.

---

## ✨ Features

-   **User Input:** Prompts the user to enter the total duration of the countdown in seconds.
-   **Live Countdown:** Prints the remaining time to the console once per second.
-   **Clear Format:** Displays the time in a standard `HH:MM:SS` (Hours:Minutes:Seconds) format, with leading zeros for a consistent look.
-   **Completion Message:** Prints "Time's up!" when the countdown reaches zero.

---

## 🛠️ Technologies Used

-   **Python 3.x**
-   The `time` module (for `time.sleep()`)

---

## 💻 How to Run

1.  Save the code as a Python file (e.g., `timer.py`).
2.  Run the file from your terminal:

    ```bash
    python timer.py
    ```

---

## 🧩 Example Usage

If the user enters `5`:

```bash
Enter time in seconds: 5
00:00:05
00:00:04
00:00:03
00:00:02
00:00:01
Time's up!