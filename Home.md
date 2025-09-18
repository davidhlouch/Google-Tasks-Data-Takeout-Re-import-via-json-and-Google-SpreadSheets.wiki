### Step-by-Step Manual

This guide will walk you through setting up and running the Google Sheets to Google Tasks utility.

#### Step 1: Create a Google Apps Script Project

- Open the Google Sheet where you want to use the script.
    
- In the top menu, click on **Extensions > Apps Script**.
    
- A new tab will open with the Apps Script editor. You will see an empty file named `Code.gs`.
    

#### Step 2: Paste the Code

- Delete the default code inside the `Code.gs` file.
    
- Copy and paste the entire code from the `sheet-to-tasks-exporter.js` file into the editor.
    
- Click the **Save project** icon in the toolbar. You can give your project a name like "Tasks Utility".
    

#### Step 3: Enable the Google Tasks API

The script needs permission to communicate with your Google Tasks account. You must enable the "Tasks API" service for the project.

- In the Apps Script editor, click on **Services** in the left-hand menu.
    
- Scroll down the list of services until you find "Tasks API".
    
- Click on "Tasks API" and then click the **Add** button.
    

#### Step 4: Authorize the Script

The first time you run the script, you'll need to grant it permissions to access your Google Sheet and Google Tasks.

- In the Apps Script editor, select the `createTasksFromSheet` function from the dropdown menu in the top toolbar.
    
- Click the **Run** button.
    
- A pop-up will appear asking for authorization. Click **Review permissions**.
    
- Select your Google account and click **Allow** to grant the necessary permissions.
    

#### Step 5: Use the Script

After authorization is complete, a new custom menu will appear in your Google Sheet.

- Go back to your Google Sheet and refresh the page.
    
- A new menu item named **Data Utilities** will appear in the top menu.
    
- You can now use the following two options from the menu:
    
    - **Import JSON (from Prompt):** A pop-up will appear where you can paste a JSON array of tasks.
        
    - **Create Tasks from Sheet:** The script will automatically read the tasks from your active sheet and create them in your Google Tasks.