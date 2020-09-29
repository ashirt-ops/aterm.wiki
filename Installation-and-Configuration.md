## 1. Download and Installation

You can find official releases for MacOS and Linux available in the releases section of the repo [here](/theparanoids/aterm/releases). Download and unzip the release then place the the aterm executable somewhere in your operating system's path making sure that the application has the execute bit set. If you already have the ASHIRT client installed and configured you can skip step 2 and move onto step 3.

## 2. Generating Authentication Keys

Authentication to the ASHIRT server is managed via API keys that you can generate when logged into the web interface. Once you login use the dropdown menu in the top right to select `Account Settings` and navigate to the `API Keys` tab in the left rail.

![API Keys](../wiki/images/api-keys.png)

You'll see a `Create new API Key` button. Click this button to generate a new API key. A modal will pop up with your access key and secret key pair. Don't close this modal without saving the secret key somewhere because you won't be able to see it again.

![New API Key](../wiki/images/new-api-key.png)

## 3. Configuring aterm