# OverTheWire : Natas 2
### Goal
Find the password for Natas3.

### What I Observed 
The webpage appeared to contain no useful information. After inspecting the page source, I noticed an image reference pointing to a directory names /files/.

### What I Did 
I investigated the image source and manually navigated to the /files/ directory. The directory listing was accessible and revealed additional files. I then examined the available files for sensitive information.

### What I Found 
A publicly accessible file exposed credentials for the next level.

### What I Learned
- Always inspect the page source during web enumeration.
- Referenced resources may reveal hidden directories.
- Misconfigured directory listings can expose sensitive files.
- Publicly accessible files should never contain secrets or credentials.
