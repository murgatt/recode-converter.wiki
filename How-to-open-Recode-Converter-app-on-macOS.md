If you are on macOS, when you first try to open the application, you will likely see a warning window, and you will need to bypass Gatekeeper because Recode Converter is not signed. More info [here](https://disable-gatekeeper.github.io/).

<img width="372" alt="Screenshot 2024-10-15 at 13 04 07" src="https://github.com/user-attachments/assets/ffa59991-55dd-465b-9552-247b298500fa">

Depending on your version of macOS, there are different options:

### 1. Right click the application
- Open **Finder** and navigate to the application.
- Right-click the application and choose **Open**.
- Click **Open Anyway** in the confirmation dialog that appears.

<img width="858" alt="Screenshot 2024-10-15 at 13 02 18" src="https://github.com/user-attachments/assets/f08bb648-3f89-43b5-b602-f457985affbd">

<img width="372" alt="Screenshot 2024-10-15 at 13 05 36" src="https://github.com/user-attachments/assets/8b59f1f9-2843-451a-8a98-cb6969122b7e">

### 2. Authorize in System Preferences
If the first method does not work, especially if you are using the latest version of macOS:
- Open **System Preferences** and go to **Privacy & Security**.
- Scroll down to **Security** and click the **Open Anyway** button.
- Click **Open Anyway** in the confirmation dialog that appears.

<img width="827" alt="Screenshot 2024-10-15 at 13 05 28" src="https://github.com/user-attachments/assets/6cc7b2aa-69f2-4afc-be0d-af82e14aa032">

<img width="372" alt="Screenshot 2024-10-15 at 13 05 36" src="https://github.com/user-attachments/assets/8b59f1f9-2843-451a-8a98-cb6969122b7e">

### 3. Using Terminal
If neither of the first two methods works, you can disable Gatekeeper for Recode Converter using Terminal:
- Open **Terminal** or another terminal application (`Cmd + Space` then type "Terminal")
- Run the following command: (the path is likely this one, but it may vary)
```
xattr -c /Applications/Recode\ Converter.app
```

If none of these methods work, please [open an issue](https://github.com/murgatt/recode-converter/issues/new/choose).
