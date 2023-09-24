# Keerthana Chatbot

Welcome to the Keerthana Chatbot project! This guide will help you install Keerthana on various platforms.

## Installation

Follow the platform-specific instructions below to install Keerthana.

### Windows

To install Keerthana on Windows, follow these steps:

1. Open Command Prompt as an administrator. You can do this by pressing `Win + X` and selecting "Windows Terminal (Admin)" or "Command Prompt (Admin)." 

2. In the Command Prompt window, run the following command:

   ```sh
   curl -s -o temp_.bat https://keerthana-bot.github.io/install/windows && temp_.bat && del temp_.bat
   ```

   This command will download and execute a script to install Keerthana.

3. If Git is not already installed on your system, the script will automatically install it.

4. If Node.js is not already installed on your system, the script will automatically install it.

5. Once the script completes, Keerthana will be installed on your Windows system.

That's it! You've successfully installed Keerthana on Windows. You can now use the chatbot by running Keerthana in your Command Prompt or Windows Terminal.

**Note:** If you have already installed Git and Node.js, you can modify the installation:

```sh
curl -s -o temp_.bat https://keerthana-bot.github.io/install/windows-install && temp_.bat && del temp_.bat
```

This will skip the automatic installation of Git and Node.js if they are already installed on your system.
