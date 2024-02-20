# Unable to load private key

![Screen Shot 2024-01-22 at 4.08.03 PM.png](./attachments/Screen%20Shot%202024-01-22%20at%204.08.03%20PM.png)

*   **When**: Trying to run Garmin Simulator using VSCode > Run
    
*   **Why**: You do not have a developer key for the project or VSCode cannot locate existing developer key
    
*   **Solution**:
    
    *   If there is no file named **developer key** in the project file tree, you can generate one using the following steps:
        
        *   Summon the command palette with *Ctrl + Shift + P* (*Command + Shift + P* on Mac)
            
        *   Type “Generate a developer key” and select *Monkey C: Generate a Developer Key*
            
        *   Select the directory in which to save your developer key
            
        *   The generated developer key will look like this. This key only needs to be generated **once** for all project members. Other people just need to set the path to this file in their own VSCode.
            
            ![Screen Shot 2024-01-22 at 4.15.39 PM.png](./attachments/Screen%20Shot%202024-01-22%20at%204.15.39%20PM.png)
            
    *   If there is a file named developer key: You need to set the path to the file in your own VSCode using the following steps:
        
        *   Select *File > Preferences > Settings > Monkey C (Code > Preferences > Settings* on Mac)
            
        *   This will summon the settings windows. Type **Monkey C** into the search bar
            
            ![Screen Shot 2024-01-22 at 4.24.09 PM.png](./attachments/Screen%20Shot%202024-01-22%20at%204.24.09%20PM.png)
            
        *   Scroll down to **Monkey C: Developer Key Path** and modify the path to the existing developer key file in your project. *Ctrl + S* to save, the app should now run as expected,