After you've installed a new WordPress site, you'll want to look into securing your new site. In this guide, we'd like to guide you through the necessary steps of securing this site.

## Things to do in WordPress


## Tweaking your security via .htaccess files


## Tweaking your server configuration


## Security risks in a default installation (and how to tackle them)

**Author Pages**   

By default, author pages are enabled in WordPress. Sadly though, this functionality can be abused to do user enumeration. This results in anyone with malicious intent to acquire the usernames.

How this works: 
If you add "?author=1" after your domain in the address bar, this will result in a redirect that return an address like "domain/author/username".

How to block this: 
We can prevent this by stopping user enumeration. You can accomplish this by adding following rewrite rule to your .htaccess file

`#Stop username enumeration RewriteCond %{REQUEST_URI} !^/wp-admin [NC]  
RewriteCond %{QUERY_STRING} author=\d  
RewriteRule ^ /? [L,R=301]`