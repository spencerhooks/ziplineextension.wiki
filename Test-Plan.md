The extension is working on Brave, Chrome, Edge, and Firefox (so far). This test plan should be carried out on each browser.

## Settings Page
1. Make sure that the server and token input fields display default values.
1. Check that the two info buttons work and display additional information to help the user when clicked
1. Check the URL validation on the server input field by inputting invalid URLs (when saving, an alert should inform you that the URL is invalid).
1. Check the token length validation by inputting something other than 43 characters (when saving, an alert should inform you that the length is wrong).
1. Now enter a valid server URL and token to save them and make sure that the green alert is shown before automatically moving back to the main page.

## Main Page
1. Check that the destination input field is filled in automatically from the active tab URL.
1. Check that the vanity input field has a default value that says "optional". 
1. Check that the saved server URL is showing where it says, "Your Server:".
1. Check that the info button works and displays a blue alert with more information about the vanity function for the user.
1. With a valid server and token saved in settings, try creating a link. Should show a green alert, close the window, and save the returned URL to the clipboard.
1. Try creating a link with an incorrect auth token and observe the red alert message.
1. Try creating a link with an incorrect server and observe the red alert message.
1. Try creating a link with a valid server both with/without the /api/shorten path to see if it works both ways (it should).
1. Try creating a link with the optional vanity included. Should result in green alert, closing window, and URL (with vanity) copied to clipboard.
1. Try creating a link with a vanity that was already used and observer the alert that informs the user that this vanity is already in use.
