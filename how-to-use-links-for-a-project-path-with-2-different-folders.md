If we are in a chroot set to something like **/web_development_folder**
and the server is set to use **/var/www/** as main folder for web server.

We can link the folders using this cmd

```bash
ln -s /var/www/ /web_development_folder
```