# Copy to Clipboard
This copies the created address/es to your clipboard. The button will change colour and say "Copied!" if successful. If you put multiple addresses it will copy all  of them separated by a comma.

# Open in Mail
Open the compose sheet in your default email application with the special address already filled in.

# Generate Private Duck Address ("Plus" Button)

This feature will generate a new unique private duck address. When clicked a popup box will appear. In the textbox enter your DuckDuckGo API key and click "OK". The generated address will be automatically filled in. Your API key is saved locally in your browser for next time you use the website.

Requests are proxied through `https://corsproxy.io` to get around CORS errors.

## Special Login URL
If you clear your cookies or site data often, getting your API key every time can be annoying. So to help, you can get a URL that when clicked on will automatically put your API key back in the textbox. To do this:

1. Generate an address with your API key and textbox saying "Special Login URL" will appear. 
2. Click the copy button to copy the URL to your clipboard. 

Whenever you go to that page it will set your API key automatically. It would be a good idea to save this URL as a bookmark for easy access!

Note that if that API key differs to what is saved in the browser it will confirm with you before overwriting it. If it is different or there is no API key stored in the browser, a validation to check if the API key is valid will occur, just wait patiently.

# Send to Multiple Addresses
To send to multiple email addresses, you simply need to create one special address for each of the email addresses you would like to send to and put them all in the compose sheet together. The webpage helps you do just that, simply put one email address that you want to send to per line. Note that if you put more than one, they will not be displayed. In this case, when you copy to the clipboard they will be separated by commas.

The textbox will automatically enlarge or shrink depending on how many lines you have.

If automatic resizing isn't working, it's probably something to do with your browser. Please open a bug report under issues.

In the meantime visiting [https://Hamster45105.github.io/SendFromDuck/index.html?resize=true](https://Hamster45105.github.io/SendFromDuck/index.html?resize=true) will enable manual resizing for you. Note that this may break some of the automatic resizing features so don't use  if you don't need to.