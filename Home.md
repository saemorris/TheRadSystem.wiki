Welcome to the TheRadSystem wiki!

### Testing from home
The PHP server is hidden behind the university's proxy. You can use OpenSSH/SOCKS as an HTTP proxy for testing.
* SSH into the university server using `ssh -D 12345 csid@server`
  * *You can set '12345' to any valid port number*
* On your local machine, open your web browser and change your proxy settings to Manual
* Set the SOCKS Host to "localhost" and port to 12345

