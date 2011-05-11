There has been a lot of cases lately when people copy and paste .htaccess to their existing development environment and gets redirect errors and 404 errors.

Here is a short instruction to show you how to integrate the rewrite rules in H5BP with different CMS tools. There are three areas you need to look out for:

### 1. keep a backup
If you use H5BP htaccess on an existing site, always keep a backup of your htaccess and test thoroughly on your staging server before using it on a production server.

### 2. merge not replace your existing rules
for example, if you use CodeIgnighter, you may have existing URL rewrite rules like: 
```
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^(.*)$ index.php/$1
```

merge the above with H5BP rules below:
```
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_URI} !(\.[a-zA-Z0-9]{1,5}|/|#(.*))$
RewriteRule ^(.*)$ $1/ [R=301,L]
```

### 3. be careful of the order, makes sure you test thoroughly in your staging environment, for the above example, the order is add trailing slash first, and add your existing rule after:

```
# this adds trailing slash
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_URI} !(\.[a-zA-Z0-9]{1,5}|/|#(.*))$
RewriteRule ^(.*)$ $1/ [R=301,L]

# this gets rid of index.php
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^(.*)$ index.php/$1
```

### 4. make sure your RewriteBase is correct and above the top of any rewrite rules
This usually happens to those have WordPress and did auto install. For instance, if you have a site at example.com/blog, your RewriteBase may look like:

```
RewriteBase /blog/
```

If you already have a RewriteBase and all along it has been working, keep that RewriteBase and don't remove it. 