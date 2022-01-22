# Replit Quickstart

Replit is a platform that allows you to code online with no local infrastructure, eg. on a Chromebook.

To use pHLang on replit, just fork the [starter project](https://replit.com/@N3rdL0rd/pHLang-on-Replit?v=1) and write your own code in the `main.ph` file following the Hello World tutorial. When you click the run button, you'll be prompted on what you want to do. If your program depends on a package, you can install it with the "Install Package" option, or just run your `main.ph` file. If you want a portable version that can be downloaded and transferred without having a huge amount of packages dragged along with it, look no longer!

# Using `phconfig.json`

The pHLang config file contains some simple configurations for your environment, such as packages and the main file. It's pretty self-explanatory. A sample `phconfig.json` file would look like this:
```json
{
  "comment": "This is my program!",
  "name": "Hello, world!",
  "description": "Prints some text to the console!",
  "dependencies": [],
  "entry": "main.ph"
}
```