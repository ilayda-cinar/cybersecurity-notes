# OverTheWire : Natas 1
### Goal
Find the password for Natas2.

### What I Observed 
The webpage disabled the right-click menu, making it impossible to access the page source through the usual browser option.

### What I Did 
Since right-click restrictions are applied on the client side, I looked for another way to inspect the source code. I opened the browser developer tools using F12 and navigated to the page source.

### What I Found 
The password for the next level was exposed in the HTML source code.

### What I Learned
- Disabling right-click is not a security measure.
- Developer tools provide multiple ways to inspect a webpage.
- Information hidden from the user interface may still be accessible through the source code.
