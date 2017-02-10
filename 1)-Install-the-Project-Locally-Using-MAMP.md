## Get everything you need

* Visit the [MAMP website](https://www.mamp.info/en/mamp-pro/) and download MAMP. Follow the install instructions and start it up. 

* Clone the repo into whatever directory you like to work in on your personal machine. 

* In MAMP, click the gear icon labeled "Preferences" (http://imgur.com/a/VHo8I), then click on the Web Server tab. Beside the Document Root label, you'll see a folder with three dots on it; click that to set your document root and navigate to where you cloned the repo. Then click "OK". 

* Next in the MAMP "Preferences", click on the PHP tab. Select the Standard Version as 7.0.15. The click "OK".

* Start the server! 

* After the server is running, click on "Open Webstart Page". You'll be taken to a page in your browser that looks like this: http://imgur.com/a/auejX It'll have an address that starts with localhost:8000 or something like that.

## Set up the database

* In the Webstart page, click "Tools" and then select phpMyAdmin. You'll be taken to a screen that looks like this: http://imgur.com/a/b2OKy. 

* Click on the Users tab at the top. You'll need a user called root - you might see one already, but if you don't, go ahead and make one. You'll need the password to be root as well. [PRO TIP FOR ADVANCED USERS: If you want to run this as another database user, or if you want to use a different password for the root user, you'll need to edit the values in wp-config.php and then add it to your gitignore. Amanda Lee can show you how to do this.]

* Click on the Databases tab at the top. You'll need a database called rallyhq. [PRO TIP FOR ADVANCED USERS: If you want to name this database something else, you'll need to edit the values in wp-config.php and then add it to your gitignore. Amanda Lee can show you how to do this.]

## Complete the local install

* Go back to your webstart page, and then delete everything in the address bar after localhost:8000 [or whatever number it gives you there]. You should see a WordPress logo and a language selection. http://imgur.com/a/6h5uE Select the language. 

* Give your site a title [RallyHQ], pick a username and password, and enter your email address. Then click Install WordPress. After that, you'll be taken directly to the WP dashboard. 