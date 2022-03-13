One of the biggest issue I met with was getting the Nintendo 3DS console to connect to the custom server.

Here's a few tips so that you wouldn't take 5 hours until you finally know why it doesn't work.

# The base
To get your 3DS to connect to your custom server, you need to (obviously) patch the Flipnote Studio 3D application to connect to it.

The only tool I found was [fs3d-patch-tool](https://github.com/KaeruTeam/fs3d-patch-tool) which can make the application connect to a custom server easily, and as bonus modify internal localization strings (as .json files).
## Here's the problem
Flipnote Studio 3D's SSL implementation (https:// implementation) only works with certificates that are < 900 bytes. 

Or, nowadays it's extremly rare to find one that is < 900 bytes unless you create a self-signed certificate/use the expired DST Root CA X3 certificate from Let's Encrypt.
### Or, just use HTTP and not HTTPS
Surprisingly, Flipnote Studio 3D accept **both** http:// and https:// URLs. 
This is not common for 3DS applications, even more for applications created by Nintendo.

There is disadvantages from using this, as:
- No Ugm-SessionID support (can be fixed by using a session id in the GET parameters of the URL)
- More unsecure (as it is not using https)
### Get a Content-Length header or nothing
Surprisingly too, Flipnote Studio 3D doesn't have a proper HTTP 1.1 implementation. Why?

Because it needs a accurate Content-Length header for it to connect. If it doesn't find one, it fails to connect.

So, to make it simple, if your server doesn't send a accurate Content-Length header (like nginx, for example), you need to make one manually.

An easy workaround for this in PHP can be like this:
```php
// start recording the length of the page
ob_start();
// at the end of the PHP script
// create an Content-Length header with value the current length of the page recorded using ob_start(); and stop recording the length.
header('Content-Length: '.ob_get_length());
ob_end_flush();
```
# Finally, it works
If you did everything correctly and Flipnote Studio 3D isn't rebel with you, you should be able to connect to the custom server using this button (change between versions):
- Ugomemo Gallery World/インターネットコミュニティ button
- Nintendo DSi Gallery button

And boom! There it is, your Flipnote Studio 3D patch works as expected.