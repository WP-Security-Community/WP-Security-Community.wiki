After you've installed a new WordPress site, you'll want to look into securing your new site. In this guide, we'd like to guide you through the necessary steps of securing this site.

First and foremost, you should implement every single measure listed in the official information at [http://codex.wordpress.org/Hardening_WordPress](http://codex.wordpress.org/Hardening_WordPress). The information listed below will extend these measures to make sure your WordPress site is secured even more.

## Things to do in WordPress


## Tweaking your security via .htaccess files

**Hiding the .htaccess file**
Add the following snippet to your .htaccess to ensure your .htaccess can't be accessed by anyone but the server itself.

`<Files .htaccess>`  
`order allow,deny`  
`deny from all`  
`</Files>`


## Tweaking your server configuration


## Security risks in a default installation (and how to tackle them)

**Author Pages**   

By default, author pages are enabled in WordPress. Sadly though, this functionality can be abused to do user enumeration. This results in anyone with malicious intent to acquire the usernames.

How this works:  
If you add "?author=1" after your domain in the address bar, this will result in a redirect that return an address like "domain/author/username".

How to block this: 
We can prevent this by stopping user enumeration. You can accomplish this by adding following rewrite rule to your .htaccess file:

`RewriteCond %{REQUEST_URI} !^/wp-admin [NC]`  
`RewriteCond %{QUERY_STRING} author=\d`  
`RewriteRule ^ /? [L,R=301]`