# OverTheWire: Natas 4

### Goal
Find the password for Natas5.

### What I Observed
The page checked where the request was coming from and denied access. It stated that only visitors coming from the Natas5 page were allowed.

### What I Did
I manually examined the HTTP request and noticed a field called `Referer`, which indicates the page from which the request originated. I modified this value to see whether the server would trust the new source.

### What I Found
The `Referer` header contains the URL of the page that initiated the request. By changing this header to the expected value, I was able to bypass the check and receive a successful response containing the credentials for the next level.

### What I Learned
- HTTP headers can sometimes be trusted incorrectly by web applications.
- The `Referer` header can be modified by a client and should not be relied on for access control.
- Misconfigured authorization checks may allow access to protected information.
