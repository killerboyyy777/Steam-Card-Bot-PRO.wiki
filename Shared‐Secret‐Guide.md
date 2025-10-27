## 🔑 Retrieving Shared Secret and Identity Secret

These two unique codes are **critical** for running your automated trading bot, as they allow the script to handle Steam Guard and trade confirmations automatically, bypassing the 15-day trade hold penalty.

### What are the Codes?

| Code | Purpose for the Bot |
| :--- | :--- |
| **Shared Secret** | Used by the script to generate **one-time login codes** (2FA). This is required for the bot to successfully log in to your Steam account. |
| **Identity Secret** | Used by the script to automatically **accept and manage trade offers** and market confirmations. This is necessary for the account to send and finalize trades without manual confirmation. |

### How to Get the Codes

It's not as simple as it seems: we do not need the *codes generated* by the authenticator; we need the **unique, underlying secret codes** that the authenticator uses to generate them.

The most reliable way to extract these codes is by using a third-party application called **Steam Desktop Authenticator (SDA)**.

#### **Using Steam Desktop Authenticator (SDA)**

SDA is a custom application that allows you to manage your Steam Guard Mobile Authenticator on your desktop and access the necessary configuration files.

1.  **Download SDA:** (https://github.com/Jessecar96/SteamDesktopAuthenticator)
2.  **Configure your account** in SDA.
3.  **Remove Encryption:** Go into the SDA settings and disable the encryption feature temporarily.
4.  **Locate `maFiles`:** Navigate to the `maFiles` folder within the SDA directory.
5.  **Find the Account File:** Inside `maFiles`, locate the account file corresponding to the Steam64 ID of your bot account.
6.  **Extract the Secrets:** Open the file. Inside this JSON file, you will find the codes labeled:
      * `shared_secret`
      * `identity_secret`

> ⚠️ **Security Recommendation:**
> Once you have successfully extracted and saved these two codes, we highly recommend re-enabling encryption on SDA. **Write down your encryption key physically** in a secure place. If you lose the encryption key, you would need to reset your authenticator, which triggers a **15-day trade ban penalty** on the account.

> **NEVER share these codes with anyone.**

### 📽️ Useful Tutorials

Here are some resources that explain the process in detail:

  * **Steam Desktop Authenticator Download:** (https://github.com/Jessecar96/SteamDesktopAuthenticator)
  * **About the Steam Desktop Authenticator:** (https://www.youtube.com/watch?v=_CIgpku9Yow&ab_channel=TroubleChute)
  * **How to get (Extract) Shared Secret and Identity Secret:** [Video - Windows](https://www.youtube.com/watch?v=JjdOJVSZ9Mo&ab_channel=GT2KING)
  * **How to get (Extract) Shared Secret and Identity Secret:** [Video - iOS](https://www.youtube.com/watch?v=23MTKlSPi7Y&ab_channel=GT2KING)

-----

## ▶️ Next Step: Customization

Once you have entered the `IDENTITYSECRET` and `SHAREDSECRET` into your configuration file, you can customize the rest of the bot's settings.

Down below are displayed parameters that you should follow while editing the config manually.

### Customization

Enable or disable features by setting `TRUE` or `FALSE` in `config.js`:

| Value | Meaning |
| :--- | :--- |
| `TRUE` | Enabled |
| `FALSE` | Disabled |

