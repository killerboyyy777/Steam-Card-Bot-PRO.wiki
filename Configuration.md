## ⚙️ Installing Modules and Configuration

Now that you have the bot files and the prerequisites, let's get the bot ready to run by installing the dependencies and configuring your account.

### 1\. Installing Required Modules

The bot uses several external libraries (modules) that need to be downloaded.

1.  **Extract the ZIP** file you downloaded from GitHub.
2.  **Open the master folder** (e.g., `Steam-Card-Bot-PRO-main`).
3.  **Run `Install.bat`** (or open your terminal in the folder and type `npm install` for Mac/Linux).
4.  Wait for the installation process to complete. You should see a message indicating the packages were added.

### 2\. Configuring the Project

The core settings for your bot are located in one file.

1.  **Open `app/settings/config.js`** using your text editor (Sublime Text, VS Code, etc.).
2.  Fill in your account details in the following section:

<!-- end list -->

```javascript
module.exports = {
  // Steam Account Credentials
  USERNAME: 'YOUR_BOT_USERNAME',
  PASSWORD: 'YOUR_BOT_PASSWORD',
  IDENTITYSECRET: '', // We will get this later
  SHAREDSECRET: '', // We will get this later

  // ... (Other settings below)

  STEAMAPIKEY: 'YOUR_STEAM_API_KEY_HERE', // From steamcommunity.com/dev/apikey
  // ...
};
```

**Make sure to configure the following:**

  * `USERNAME`: Your bot's Steam login name.
  * `PASSWORD`: Your bot's Steam password.
  * `STEAMAPIKEY`: The API key you retrieved from the Steam developer site.

### 3\. Shared Secret and Identity Secret: Guide

Your bot needs the **Shared Secret** and **Identity Secret** codes to successfully generate Steam Guard codes and automatically confirm trade offers. This prevents your trades from being held for 15 days.

These codes are generated when you set up the Steam Mobile Authenticator on your phone. Since you can't see them directly, you need a tool to extract them from your mobile device's files.

👉 **[Click here for the guide on retrieving your Shared Secret and Identity Secret.](https://www.google.com/search?q=Shared-Secret-Guide)**

-----

## ▶️ Next Step: Finishing Configuration

Once you have your Shared Secret and Identity Secret, you can proceed to finalize the rest of the rates and settings in the `config.js` file.
