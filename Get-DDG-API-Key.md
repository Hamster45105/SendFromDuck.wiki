You have multiple options to get your API key.

**Tip!** Consider saving your API key somewhere safe/easily accessible (eg. password manager) so that you can always find it easily when you need it.

You can also use a [special login url](https://github.com/Hamster45105/SendFromDuck/wiki/Functions#special-login-url) to make it easier to generate addresses.

If someone got access to your API key, they would only be able to generate new private duck addresses, not see any of your personal information.

# First Option (Recommended)
Use my service provided [here](https://ddgemail-token.vercel.app/?callback=https%3A%2F%2Fhamster45105.github.io%2FSendFromDuck%2Fauth%3Fkey%3D__API_KEY__&app_name=Send%20From%20Duck)

When you have gotten to the page with the API key, you can click the "Send to *Send From Duck*" button which will automatically import it to the generator. If it was a success, you will see a toast appear on the screen. It will automatically go away after 10 seconds.

This source code for this is available at: [https://github.com/Hamster45105/ddgemail-token](https://github.com/Hamster45105/ddgemail-token)

# Second Option
**NOTE:** This requires using developer tools in your browser!

1. Head to the [DuckDuckGo email dashboard](https://duckduckgo.com/email) and sign in.
2. Make sure you are on the **Autofill** tab.
3. Open your browsers web developer tools (usually by pressing F12).
4. Click the **Generate Private Duck Address** button and view the **Network** tab on your developer tools window. Select the "Addresses" call for the API POST request, and locate the API authorization item. The item will look like this: `authorization: Bearer <API token value> `
5. Copy the API authorization token value. That is your API key!

# Third Option
**NOTE:** This option requires using code from [this repo](https://codeberg.org/timedin/duckemail-token). It may break at any time. You have different options so read below carefully.

## Use the online hosted version
Visit [this website](https://www.timedin.net/tools/ddg-api-token/) and follow the instructions.

## Running code yourself 
If the online version doesn't work or you don’t want to use it, you can run the code yourself. After you run the code, just follow the simple instructions.

### Easy One-Step

`curl -sSL https://codeberg.org/timedin/duckemail-token/raw/branch/main/src/shell/create_token.sh | bash`

### Alternatives

#### Clone the repo and run the bash file

`git clone https://codeberg.org/timedin/duckemail-token.git`

`cd duckemail-token/src/shell`

`bash create_token.sh`

#### Manually download and run

`wget https://codeberg.org/timedin/duckemail-token/raw/branch/main/src/shell/create_token.sh`

`bash create_token.sh`