# Unable to load private key

<img width="1225" alt="Untitled" src="https://github.com/Garmin-Race-Walking-App-Developers/Garmin-Race-Walking-App/assets/94511816/84fab626-2334-458a-8a8f-99b8e3f42888">

*   **When**: Trying to run Garmin Simulator using VSCode > Run
*   **Why**: You do not have a developer key for the project or VSCode cannot locate existing developer key
*   **Solution**:
    
    *   If there is no file named **developer key** in the project file tree, you can generate one using the following steps:
        *   Summon the command palette with *Ctrl + Shift + P* (*Command + Shift + P* on Mac)
        *   Type “Generate a developer key” and select *Monkey C: Generate a Developer Key*
        *   Select the directory in which to save your developer key
        *   The generated developer key will look like this. This key only needs to be generated **once** for all project members. Other people just need to set the path to this file in their own VSCode.    
            <img width="258" alt="Untitled-1" src="https://github.com/Garmin-Race-Walking-App-Developers/Garmin-Race-Walking-App/assets/94511816/7259ded6-3cad-44ad-a593-8b67d6ac6ac8">
            
    *   If there is a file named developer key: You need to set the path to the file in your own VSCode using the following steps:
        *   Select *File > Preferences > Settings > Monkey C (Code > Preferences > Settings* on Mac)
        *   This will summon the settings windows. Type **Monkey C** into the search bar
            <img width="1225" alt="Untitled" src="https://github.com/Garmin-Race-Walking-App-Developers/Garmin-Race-Walking-App/assets/94511816/b92638fa-1bbf-402b-91eb-33b389e8f5ca">
        *   Scroll down to **Monkey C: Developer Key Path** and modify the path to the existing developer key file in your project. *Ctrl + S* to save, the app should now run as expected,