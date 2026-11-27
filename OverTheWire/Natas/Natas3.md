# OverTheWire: Natas 3
### Goal
Find the password for Natas4.

### What I Observed
The page itself did not reveal any useful information, and inspecting the source code did not expose the password.

### What I Did
Since hidden resources are sometimes referenced outside of the visible page, I checked the `robots.txt` file. The file revealed a disallowed directory named `/s3cr3t/`.

I manually navigated to the directory and found that directory listing was enabled. Among the exposed files was `users.txt`, which contained credentials for the next level.

### What I Found
A sensitive file was publicly accessible inside a directory referenced by `robots.txt`.

### What I Learned
- `robots.txt` can reveal interesting directories during web enumeration.
- Resources hidden from search engines are not necessarily protected from users.
- Directory listing can expose sensitive files and information.
- Enumeration often involves exploring files and directories beyond the main page.
