## Technology Stack:

To develop the shirtsmyway online ecommerce portal we are using the following technology stack

### CodeIgniter
### MySQL
### React JS

## How to set up Local environment for CodeIgniter

First you need to download the source code of CodeIgniter from [CodeIgniter](https://www.codeigniter.com/) and unzip the folder and place it in one of the local server installed in your machine (like XAMPP,WAMP,LAMP etc.). Then run your code from your local server, if every thing goes fine you can see the basic success page of CodeIgniter.

### How add the external files to the CodeIgniter

On the CodeIgniter folder you have three folders named application,system and user_guide. All the development work goes into application folder. To access the external js,css or image files you have to created the folder named **assets** and segregate folder structure inside of it. To access these files inside your php file you have mentioned the root starts with assets/js or assets/css etc followed by your resource name.

### How to get rid of index.php in the url while displaying the page

On the first note you have to create the .htaccess file outside of application folder and it should have the following content.

`RewriteEngine On`
`RewriteCond %{REQUEST_FILENAME} !-f`
`RewriteCond %{REQUEST_FILENAME} !-d`
`RewriteRule ^(.*)$ index.php/ [L]`

If you add the above piece of code to the .htaccess file then you no need to enter the index.php in your url and you can feel free to start the url with **domain-name/controllername/methodname** . 