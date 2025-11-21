The HEATMAP Launcher file `run.py` is the intended execution entry point of the program. It contains the following sections:

1. **Open in Dedicated Terminal**  
   This option runs the program in a new terminal window. If an active instance is detected, the launcher will display a secondary menu asking how to handle the conflict, since only one instance should run at a time.  
   During development, especially when deploying via VS Code’s built-in terminal, this option is useful for escaping the constraints of the integrated terminal.

2. **Run in Current Terminal**  
   Similar to *Open in Dedicated Terminal*, this option also runs the program and will trigger a conflict-handling menu if another instance is detected.  
   The key difference is that execution remains within the current terminal window.

3. **Status**  
   Checks whether an instance of the program is currently running. Selecting this option and confirming with *OK* leads to a secondary verification menu.

4. **Force Kill Existing Instance**  
   A simple “kill switch” used when an instance fails to terminate normally.

5. **Quit**  
   Closes the launcher window.

These options are shown in the associated image. The launcher itself is visually distinguished from the rest of the program by its unique green background.

<img width="839" height="500" alt="image" src="https://github.com/user-attachments/assets/fe5cecaa-6783-436a-8c76-0f9f9bb78e66" />
