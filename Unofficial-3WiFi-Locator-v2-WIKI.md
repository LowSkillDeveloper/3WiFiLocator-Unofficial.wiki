# Server List

### Q: What is the Server List feature?
**A:** The Server List feature provides a selection of servers on the app's main page, including the main server and a backup proxy server. This ensures reliable connectivity, especially when direct access to the main server is problematic.

### Q: Where does the app get its list of servers?
**A:** The list is fetched from a `servers.json` file within our GitHub repository. You can view it [here](https://github.com/LowSkillDeveloper/3WiFiLocator-Unofficial/blob/master-v2/servers.json).

### Q: Can I see which server is currently selected?
**A:** Yes. The current server is shown on the start page above the dropdown menu.

### Q: Can I add my own server to the list?
**A:** Absolutely! You can add your preferred server by choosing “Enter your server” in the app's menu.
However, this only adds the server to your application. You cannot add your server to the list that is loaded from our repository.

### Q: Will the server that I enter in the server field in the application settings appear in this list?
**A:** No, they won't. The servers added in the app settings are separate and do not automatically sync with the server list on the main page.

### Q: How do I manage the server list?
**A:** You can manage the server list using a button at the bottom of the start page, allowing you to clear or refresh the list as needed.

### Q: What happens to the server list when I'm offline?
**A:** In offline mode, the app will only display the main **hardcoded** server in the list.

# Dark Theme Mode

### Q: What is the Dark Theme mode?
**A:** The Dark Theme mode is a visual option that changes the app's interface to a darker color palette.

### Q: How do I enable the Dark Theme mode?
**A:** To enable the Dark Theme, go to the app settings. Here's the path: `Settings -> Locator Settings`. In this section, you'll find the option to switch to the Dark Theme.

### Q: Is the Dark Theme mode enabled by default?
**A:** No, the Dark Theme mode is not enabled by default.

# 3WiFi API Keys Display

### Q: Why was the API key display feature added?
**A:** Due to recent access issues with the 3WiFi site and problems logging into user accounts, some users faced challenges in retrieving their API keys. To tackle this, I've integrated a feature in the app that displays the received keys from the 3WiFi server and includes a handy copy button for ease of use.

### Q: Where can I find my 3WiFi API keys in the app?
**A:** Your API keys are conveniently located on the "User info" page. Additionally, you can also find them in the app's settings under the "Other Settings" section.

### Q: How can I copy my API keys?
**A:** Next to your displayed API keys, there's a "Copy" button. Simply click on this button to copy the keys to your clipboard, making it easy to use them wherever needed.
