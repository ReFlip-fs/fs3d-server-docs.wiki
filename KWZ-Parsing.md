If you seen the KWZ format page on the Flipnote Studio 3D documentation (available [here](https://github.com/Flipnote-Collective/flipnote-studio-3d-docs/wiki/kwz-format)) you know that this is the proprietary format for Flipnotes on Flipnote Studio 3D.

You may think parsing these files doesn't really help to do anything, but it's extremly useful, as it can: extract Flipnote thumbnails as JPEG image data, get the current_filename attribute to store KWZ files more easily...

# Current libraries for parsing KWZ files
## PHP
For PHP, there is the excellent [KwzParser.php library](https://gist.github.com/jaames/69af90df7a51b56ba04826bd7660420d) which can extract Flipnote thumbnails, get the current_filename attribute...
### Start using KwzParser.php
To do anything with the library, you need to import the KWZ file first into a KwzParser instance, like this:
```php
// import the KwzParser library
require_once("/path/to/KwzParser.php");
// start an instance of it with the path of the kwz file as argument
$kwz = new KwzParser("/path/to/kwz/file");
```
### Extract Thumbnails using KwzParser.php
To extract a Flipnote Thumbnail using KwzParser.php, you need to use the special function getSectionData(), and like the names says, you can get all the data from a section in the KWZ file.

The thumbnail (as JPEG image data) of the Flipnote is located on the KTN section of the KWZ file, and so you need to extract that section _only._

This can be done using this:
```php
// get KTN section data which contains thumbnail data
$thumbnail = $kwz->getSectionData("KTN");
```
There it is, an JPEG image as an variable. You can (and should) put the image inside a .jpg file.
### Get metadata using KwzParser.php
To get all of the metadata of the KWZ file, you need to execute the function getMeta(), which contains all the metadata inside a little nicely made array.

You can use this to get the metadata:
```php
$metadata = $kwz->getMeta();
```
You can now get the current_filename attribute, see who created this flipnote, and more.
## Javascript
You can use [flipnote.js](https://flipnote.js.org/) to parse KWZ files. As I don't use it, you can follow the docs on their official website.
## Python
You can use the [KwzParser repo](https://github.com/Flipnote-Collective/kwz-parser) to parse KWZ file. As I don't use it, good luck on using it. :^)