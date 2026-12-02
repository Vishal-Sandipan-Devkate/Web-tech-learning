# Install WordPress on Ubuntu 24.04.1 Using the LAMP Stack

A practical, step-by-step guide to installing WordPress locally on
Ubuntu 24.04.1 LTS using Apache, MariaDB, and PHP.

> **Installation type:** Local practice environment\
> **Access URL:** `http://localhost`\
> **Operating system:** Ubuntu 24.04.1 LTS\
> **Web server:** Apache2\
> **Database server:** MariaDB\
> **PHP:** PHP 8.3\
> **CMS:** WordPress

------------------------------------------------------------------------

## 1. Project Overview

### 1.1 What are we building?

We are setting up a local WordPress website on an Ubuntu machine.
WordPress is a content management system (CMS) that allows us to create
and manage websites without writing every page from scratch.

The installation uses the **LAMP stack**.

  -----------------------------------------------------------------------
  Letter                  Component               Purpose
  ----------------------- ----------------------- -----------------------
  L                       Linux                   Operating system that
                                                  runs the server
                                                  software

  A                       Apache                  Web server that
                                                  receives browser
                                                  requests and serves
                                                  website content

  M                       MariaDB                 Relational database
                                                  that stores WordPress
                                                  content and settings

  P                       PHP                     Server-side programming
                                                  language used by
                                                  WordPress
  -----------------------------------------------------------------------

WordPress is the application installed on top of this stack.

### 1.2 How the components work together

When a visitor opens a WordPress page, the request is handled by Apache.
Apache passes the PHP request to PHP, WordPress runs its application
logic, and WordPress queries MariaDB when it needs stored content or
settings. The generated page is then returned to the browser.

``` text
+----------------------+
|     Web Browser      |
|   http://localhost   |
+----------+-----------+
           |
           | HTTP request
           v
+----------------------+
|       Apache2        |
|      Web Server      |
+----------+-----------+
           |
           | Executes PHP
           v
+----------------------+
|      PHP 8.3         |
|   WordPress Runtime  |
+----------+-----------+
           |
           | SQL queries
           v
+----------------------+
|       MariaDB        |
|  wordpress database |
+----------------------+
```

**Important:** Apache, PHP, and MariaDB have different responsibilities.
Apache handles HTTP requests, PHP executes WordPress code, and MariaDB
stores the site's data.

------------------------------------------------------------------------

## 2. Prerequisites

Before starting, make sure you have:

-   Ubuntu 24.04.1 LTS installed.
-   A user account with `sudo` privileges.
-   An active internet connection to download packages and WordPress.
-   Access to a terminal.
-   A modern web browser.

Because this is a **local practice installation**, you do not need:

-   A purchased domain name.
-   A public IP address.
-   A cloud server.
-   A Let's Encrypt certificate.
-   An externally accessible DNS record.

We will access the website through `http://localhost`.

------------------------------------------------------------------------

## 3. Step 1 --- Update Ubuntu

It is good practice to refresh the package index and install available
package updates before installing server software.

``` bash
sudo apt update
sudo apt upgrade -y
sudo apt autoremove -y
```

### Explanation

-   `sudo` runs a command with administrative privileges.
-   `apt update` refreshes the local package index.
-   `apt upgrade -y` installs available upgrades. The `-y` option
    automatically confirms prompts.
-   `apt autoremove -y` removes packages that were installed as
    dependencies but are no longer required.

Check the Ubuntu release:

``` bash
lsb_release -a
```

This confirms which Ubuntu release is running.

------------------------------------------------------------------------

## 4. Step 2 --- Install the LAMP Stack

Install Apache, MariaDB, PHP, and the PHP extensions commonly required
by WordPress.

``` bash
sudo apt install apache2 mariadb-server \
php libapache2-mod-php \
php-mysql php-curl php-gd \
php-mbstring php-xml php-soap \
php-intl php-zip php-bcmath \
unzip wget curl -y
```

### Explanation of the packages

  -----------------------------------------------------------------------
  Package                             Purpose
  ----------------------------------- -----------------------------------
  `apache2`                           Installs the Apache HTTP web server

  `mariadb-server`                    Installs the MariaDB database
                                      server

  `php`                               Installs PHP

  `libapache2-mod-php`                Allows Apache to process PHP files
                                      using the PHP module

  `php-mysql`                         Allows PHP applications to
                                      communicate with MySQL-compatible
                                      databases such as MariaDB

  `php-curl`                          Provides HTTP request functionality
                                      to PHP

  `php-gd`                            Provides image-processing
                                      functionality

  `php-mbstring`                      Supports multibyte string
                                      operations

  `php-xml`                           Provides XML-related functionality

  `php-soap`                          Provides SOAP web-service support

  `php-intl`                          Provides internationalization
                                      functionality

  `php-zip`                           Provides ZIP archive support

  `php-bcmath`                        Provides arbitrary-precision
                                      mathematics

  `unzip`                             Extracts ZIP archives

  `wget`                              Downloads files from the command
                                      line

  `curl`                              Transfers data to or from URLs
  -----------------------------------------------------------------------

The old Ubuntu 22.04 tutorial included `php-xmlrpc`. That package is not
included in this installation command because it is not needed for a
basic current WordPress setup.

### 4.1 Start and enable Apache

``` bash
sudo systemctl start apache2
sudo systemctl enable apache2
```

-   `start` starts Apache immediately.
-   `enable` configures Apache to start automatically when the machine
    boots.

### 4.2 Start and enable MariaDB

``` bash
sudo systemctl start mariadb
sudo systemctl enable mariadb
```

### 4.3 Verify installed versions

``` bash
apache2 -v
php -v
mariadb --version
```

The versions observed during this installation were:

  Component   Version observed
  ----------- ------------------
  Apache      2.4.58
  PHP CLI     8.3.6
  MariaDB     10.11.14

Versions can differ depending on when packages are installed and which
repositories are configured.

### 4.4 Verify service status

``` bash
sudo systemctl status apache2
sudo systemctl status mariadb
```

Look for:

``` text
Active: active (running)
```

This indicates that the service is currently running.

Press `q` to leave the status screen.

### 4.5 Test Apache in the browser

Open:

``` text
http://localhost
```

If Apache is working and its default site is enabled, you should see the
**Apache2 Ubuntu Default Page**.

This verifies that the local web server is responding to HTTP requests.

------------------------------------------------------------------------

## 5. Step 3 --- Secure MariaDB

MariaDB is the database server used to store WordPress information.
Before creating the WordPress database, run the security configuration
utility.

``` bash
sudo mariadb-secure-installation
```

The questions can vary depending on the MariaDB version and
authentication configuration.

Typical recommendations for a local practice setup are:

  -----------------------------------------------------------------------
  Prompt                  Typical response        Reason
  ----------------------- ----------------------- -----------------------
  Enter current root      Press Enter if no       Uses the current root
  password                password is set         authentication setup

  Switch to Unix socket   Keep or enable it if    Allows local
  authentication          appropriate             administrative access
                                                  through the operating
                                                  system account

  Change root password    Usually keep socket     Ubuntu/MariaDB commonly
                          authentication; do not  supports administrative
                          set one just because an socket authentication
                          old tutorial says so    

  Remove anonymous users  Yes                     Removes accounts
                                                  without a username

  Disallow remote root    Yes                     Prevents remote
  login                                           administrative root
                                                  login

  Remove test database    Yes                     Removes an unnecessary
                                                  test database

  Reload privilege tables Yes                     Applies privilege
                                                  changes
  -----------------------------------------------------------------------

**Note:** Read each prompt before answering. The exact sequence is not
identical on every MariaDB installation. Do not assume that every prompt
will appear.

### 5.1 Open the MariaDB shell

On a typical Ubuntu installation using Unix socket authentication:

``` bash
sudo mariadb
```

You should see a MariaDB prompt similar to:

``` text
MariaDB [(none)]>
```

This means you are now interacting with the database server.

------------------------------------------------------------------------

## 6. Step 4 --- Create the WordPress Database and User

WordPress needs a database to store posts, pages, comments, users, and
configuration data.

We will create:

-   Database name: `wordpress`
-   Database user: `wordpress`
-   Database host: `localhost`

### 6.1 Create the database

Run this SQL statement inside the MariaDB shell:

``` sql
CREATE DATABASE wordpress
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;
```

**Explanation:**

-   `CREATE DATABASE wordpress` creates a database named `wordpress`.
-   `utf8mb4` supports a wide range of Unicode characters, including
    many symbols and emoji.
-   The collation determines how text comparisons and sorting work.

### 6.2 Create a dedicated database user

``` sql
CREATE USER 'wordpress'@'localhost'
IDENTIFIED BY 'YOUR_STRONG_PASSWORD';
```

Replace `YOUR_STRONG_PASSWORD` with a strong, unique password.

For example, do not copy the placeholder literally. Choose your own
password and keep it private.

**Why create a separate user?**

WordPress should not connect to MariaDB as the database administrator. A
dedicated account limits the application to the permissions it needs for
its own database.

### 6.3 Grant database permissions

``` sql
GRANT ALL PRIVILEGES ON wordpress.*
TO 'wordpress'@'localhost';
```

This grants the `wordpress` user privileges on objects in the
`wordpress` database.

The `*` means all database objects within that database.

### 6.4 Apply privilege changes

``` sql
FLUSH PRIVILEGES;
```

This reloads the privilege information. It is commonly included after
permission changes in instructional examples.

### 6.5 Exit MariaDB

``` sql
EXIT;
```

### 6.6 Verify database creation

Open MariaDB again:

``` bash
sudo mariadb
```

List databases:

``` sql
SHOW DATABASES;
```

The output should include:

``` text
wordpress
```

Check the database user:

``` sql
SELECT User, Host
FROM mysql.user
WHERE User = 'wordpress';
```

Expected account:

``` text
wordpress | localhost
```

Exit:

``` sql
EXIT;
```

**Installation result:** The WordPress database and its dedicated
database account have been created.

------------------------------------------------------------------------

## 7. Step 5 --- Download WordPress

Apache's default document directory on Ubuntu is:

``` text
/var/www/html
```

We will place the WordPress files inside this directory.

### 7.1 Move to the web directory

``` bash
cd /var/www/html
```

### 7.2 Download WordPress

``` bash
sudo wget https://wordpress.org/latest.tar.gz
```

This downloads the WordPress archive from the official WordPress
website.

### 7.3 Extract the archive

``` bash
sudo tar -xzf latest.tar.gz
```

This extracts the archive and creates a directory named:

``` text
/var/www/html/wordpress
```

### 7.4 Remove the downloaded archive

``` bash
sudo rm latest.tar.gz
```

The archive is no longer required after extraction.

### 7.5 Inspect the WordPress directory

``` bash
ls -la /var/www/html/wordpress
```

You should see files and directories such as:

``` text
index.php
wp-admin/
wp-content/
wp-includes/
wp-config-sample.php
```

### What are the important WordPress directories?

  File or directory        Purpose
  ------------------------ ---------------------------------------------
  `wp-admin/`              Contains WordPress administration files
  `wp-content/`            Stores themes, plugins, and uploaded media
  `wp-includes/`           Contains core WordPress files and libraries
  `index.php`              Main entry point used to load WordPress
  `wp-config-sample.php`   Sample configuration file

------------------------------------------------------------------------

## 8. Step 6 --- Configure WordPress Database Connection

WordPress needs database connection details so it can communicate with
MariaDB.

### 8.1 Enter the WordPress directory

``` bash
cd /var/www/html/wordpress
```

### 8.2 Create the configuration file

``` bash
sudo cp wp-config-sample.php wp-config.php
```

This copies the sample configuration into the actual configuration file
used by WordPress.

### 8.3 Edit the configuration file

``` bash
sudo nano wp-config.php
```

Find the database settings and update them:

``` php
define( 'DB_NAME', 'wordpress' );

define( 'DB_USER', 'wordpress' );

define( 'DB_PASSWORD', 'YOUR_STRONG_PASSWORD' );

define( 'DB_HOST', 'localhost' );
```

Use the same password that you assigned to the MariaDB `wordpress` user.

### Explanation of the settings

  -----------------------------------------------------------------------
  Constant                            Meaning
  ----------------------------------- -----------------------------------
  `DB_NAME`                           Name of the WordPress database

  `DB_USER`                           MariaDB username used by WordPress

  `DB_PASSWORD`                       Password for that database user

  `DB_HOST`                           Database server hostname;
                                      `localhost` means the local machine
  -----------------------------------------------------------------------

Save the file in Nano:

1.  Press `Ctrl + O`.
2.  Press `Enter`.
3.  Press `Ctrl + X`.

**Security note:** `wp-config.php` contains database credentials. Do not
publish it, commit it to a public Git repository, or share its contents
with other people.

### 8.4 Configure WordPress file ownership

Apache commonly runs under the `www-data` user and group on Ubuntu.

Set ownership:

``` bash
sudo chown -R www-data:www-data /var/www/html/wordpress
```

This makes the Apache service account the owner of the WordPress files.

Set directory permissions:

``` bash
sudo find /var/www/html/wordpress -type d -exec chmod 755 {} \;
```

Set file permissions:

``` bash
sudo find /var/www/html/wordpress -type f -exec chmod 644 {} \;
```

**Explanation:**

-   `755` on directories allows the owner to read, write, and enter
    them, while other users can read and enter them.
-   `644` on files allows the owner to read and write, while other users
    can read them.

These are reasonable starting permissions for a local practice setup. A
production server may need a more restrictive and carefully designed
permissions policy.

### 8.5 Verify PHP extensions

``` bash
php -m | grep -E 'mysqli|curl|gd|mbstring|xml|zip'
```

This checks whether commonly needed PHP modules are loaded.

You should see module names such as `mysqli`, `curl`, `gd`, `mbstring`,
and `xml`. The exact output can vary.

------------------------------------------------------------------------

## 9. Step 7 --- Configure Apache Virtual Host for Local WordPress

An Apache Virtual Host allows Apache to serve a particular website using
a selected configuration.

For this local setup, we will use:

``` text
http://localhost
```

We do not need to purchase or configure a public domain.

### 9.1 Enable Apache rewrite module

``` bash
sudo a2enmod rewrite
```

The rewrite module supports URL rewriting. WordPress uses rewrite rules
for friendly permalink URLs.

### 9.2 Create a Virtual Host configuration

``` bash
sudo nano /etc/apache2/sites-available/wordpress.conf
```

Add the following configuration:

``` apache
<VirtualHost *:80>

    ServerName localhost

    DocumentRoot /var/www/html/wordpress

    <Directory /var/www/html/wordpress>
        Options FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/wordpress_error.log
    CustomLog ${APACHE_LOG_DIR}/wordpress_access.log combined

</VirtualHost>
```

### Explanation of the configuration

  -----------------------------------------------------------------------
  Directive                           Purpose
  ----------------------------------- -----------------------------------
  `<VirtualHost *:80>`                Defines a website configuration
                                      listening on HTTP port 80

  `ServerName localhost`              Identifies this local website by
                                      the hostname `localhost`

  `DocumentRoot`                      Sets the directory containing the
                                      website files

  `<Directory ...>`                   Applies settings to the WordPress
                                      directory

  `Options FollowSymLinks`            Allows Apache to follow symbolic
                                      links

  `AllowOverride All`                 Allows `.htaccess` files to
                                      override permitted Apache settings

  `Require all granted`               Allows requests to access this
                                      directory

  `ErrorLog`                          Defines where Apache writes errors
                                      for this site

  `CustomLog`                         Defines where Apache writes access
                                      records
  -----------------------------------------------------------------------

Save and exit Nano.

### 9.3 Enable the WordPress site

``` bash
sudo a2ensite wordpress.conf
```

### 9.4 Disable the default Apache site

``` bash
sudo a2dissite 000-default.conf
```

This avoids having the default site configuration take precedence over
the WordPress site in this simple local setup.

### 9.5 Test Apache configuration

``` bash
sudo apache2ctl configtest
```

Expected output:

``` text
Syntax OK
```

If Apache reports an error, review the configuration file before
restarting the service.

### 9.6 Restart Apache

``` bash
sudo systemctl restart apache2
```

Check the service:

``` bash
sudo systemctl status apache2
```

Look for:

``` text
Active: active (running)
```

------------------------------------------------------------------------

## 10. Step 8 --- Complete the WordPress Web Installation

Now that Apache, PHP, MariaDB, and the WordPress files are configured,
complete the installation through your browser.

Open:

``` text
http://localhost
```

The WordPress setup wizard should appear.

### 10.1 Select a language

Choose your preferred language and continue.

### 10.2 Enter website details

WordPress asks for information such as:

-   **Site Title:** The name of your website.
-   **Username:** The administrator username.
-   **Password:** A strong password for the WordPress administrator
    account.
-   **Email:** An email address for administration and notifications.
-   **Search engine visibility:** Whether search engines should be
    encouraged to index the site.

For a local practice site, it is fine to discourage search engines from
indexing it.

### 10.3 Install WordPress

Click **Install WordPress**.

WordPress will complete the setup and create the required database
tables.

### 10.4 Log in to the dashboard

Open:

``` text
http://localhost/wp-admin
```

Enter the administrator username and password created during setup.

You should now see the WordPress Dashboard.

**Installation result:** WordPress is installed and running locally.

------------------------------------------------------------------------

## 11. Step 9 --- Configure Basic WordPress Settings

After installation, configure the basic website settings.

### 11.1 General settings

Navigate to:

**Dashboard → Settings → General**

Review the following:

  Setting             Suggested local practice value
  ------------------- ----------------------------------------------
  Site Title          A name for your practice website
  Tagline             A short description of the website
  WordPress Address   `http://localhost`
  Site Address        `http://localhost`
  Site Language       Your preferred language
  Timezone            Choose a city in the `Asia/Kolkata` timezone
  Date Format         Your preferred date format
  Time Format         Your preferred time format

Click **Save Changes**.

**Important:** Do not change the WordPress Address or Site Address
casually. Incorrect values can make the dashboard or website
inaccessible.

### 11.2 Configure permalinks

Navigate to:

**Dashboard → Settings → Permalinks**

Select:

**Post name**

A post URL can then look like:

``` text
http://localhost/sample-post/
```

Instead of a query-based URL such as:

``` text
http://localhost/?p=123
```

WordPress uses Apache rewrite support and its `.htaccess` rules for this
type of permalink configuration.

### 11.3 Search engine visibility

Navigate to:

**Dashboard → Settings → Reading**

You can keep the option that discourages search engines from indexing
the site enabled while it is only a local practice website.

This is appropriate because the website is not intended for public
visitors.

------------------------------------------------------------------------

## 12. Step 10 --- Understand the WordPress Dashboard

The WordPress Dashboard is the administration area used to manage the
website.

  Dashboard menu   Purpose
  ---------------- ------------------------------------------------
  Dashboard        Displays an overview of the website
  Posts            Creates and manages blog posts
  Media            Manages uploaded images, videos, and documents
  Pages            Creates static pages such as About and Contact
  Comments         Reviews and moderates comments
  Appearance       Manages themes and site appearance
  Plugins          Adds or manages website functionality
  Users            Creates and manages user accounts and roles
  Tools            Provides utilities such as import and export
  Settings         Controls general website configuration

### 12.1 Posts

Posts are generally used for regularly updated content, such as news
articles, tutorials, and blog entries.

Example:

-   Introduction to Linux
-   Getting Started with WordPress
-   Understanding the LAMP Stack

### 12.2 Pages

Pages are generally used for relatively permanent website content.

Examples:

-   Home
-   About Us
-   Contact
-   Privacy Policy

### 12.3 Media

The Media Library stores files uploaded to WordPress, such as:

-   Images
-   PDFs
-   Audio files
-   Videos

### 12.4 Appearance

Appearance settings control how the website looks.

You can install and customize themes, manage menus where supported, and
use the site editor with compatible block themes.

### 12.5 Plugins

Plugins extend WordPress functionality.

Examples include:

-   Contact forms
-   Backup tools
-   Security tools
-   SEO tools
-   E-commerce functionality

Install plugins only from sources you trust and keep them updated.

### 12.6 Users

WordPress supports different user roles. Common roles include:

-   Administrator
-   Editor
-   Author
-   Contributor
-   Subscriber

Each role has different permissions.

### 12.7 Settings

The Settings area contains options for general configuration, writing,
reading, discussion, media, permalinks, and privacy.

------------------------------------------------------------------------

## 13. Step 11 --- Verify the Complete Installation

Use the following commands to check the main components.

### Check Ubuntu version

``` bash
lsb_release -a
```

### Check Apache version

``` bash
apache2 -v
```

### Check PHP version

``` bash
php -v
```

### Check MariaDB version

``` bash
mariadb --version
```

### Check Apache service

``` bash
sudo systemctl status apache2
```

### Check MariaDB service

``` bash
sudo systemctl status mariadb
```

### Check Apache configuration

``` bash
sudo apache2ctl configtest
```

### Check the WordPress configuration file

``` bash
ls -l /var/www/html/wordpress/wp-config.php
```

### Check the WordPress directory

``` bash
ls -la /var/www/html/wordpress
```

### Final verification checklist

-   [ ] Ubuntu is updated.
-   [ ] Apache is installed and running.
-   [ ] MariaDB is installed and running.
-   [ ] PHP is installed.
-   [ ] Required PHP extensions are available.
-   [ ] MariaDB has a `wordpress` database.
-   [ ] A dedicated `wordpress` database user exists.
-   [ ] WordPress files are present in `/var/www/html/wordpress`.
-   [ ] `wp-config.php` contains the correct database details.
-   [ ] WordPress file ownership and permissions are configured.
-   [ ] Apache rewrite module is enabled.
-   [ ] WordPress Virtual Host is enabled.
-   [ ] Apache configuration test returns `Syntax OK`.
-   [ ] WordPress opens at `http://localhost`.
-   [ ] WordPress dashboard opens at `http://localhost/wp-admin`.

------------------------------------------------------------------------

## 14. Why We Did Not Install Let's Encrypt SSL

The original Ubuntu 22.04 tutorial includes Let's Encrypt SSL. That step
is intended for a website with a publicly reachable domain name.

This installation is local and uses:

``` text
http://localhost
```

Let's Encrypt normally validates control of a public domain. A local
hostname such as `localhost` is not a public domain that can receive a
normal publicly trusted Let's Encrypt certificate.

Therefore, for this practice installation:

-   We use HTTP on localhost.
-   We do not install Certbot.
-   We do not create an SSL Virtual Host.
-   We do not need a domain name or public DNS configuration.

For a future public deployment, configure a real domain, DNS records,
firewall access, and HTTPS. Do not expose this practice installation to
the internet without appropriate security hardening.

------------------------------------------------------------------------

## 15. Troubleshooting Common Problems

### Problem 1 --- Apache does not start

Check its status:

``` bash
sudo systemctl status apache2
```

Check configuration syntax:

``` bash
sudo apache2ctl configtest
```

View recent Apache logs:

``` bash
sudo journalctl -u apache2 -n 50 --no-pager
```

The logs can help identify configuration errors or port conflicts.

### Problem 2 --- MariaDB does not start

``` bash
sudo systemctl status mariadb
sudo journalctl -u mariadb -n 50 --no-pager
```

Review the reported error before changing database configuration.

### Problem 3 --- WordPress shows a database connection error

Check these values in `wp-config.php`:

``` php
define( 'DB_NAME', 'wordpress' );
define( 'DB_USER', 'wordpress' );
define( 'DB_PASSWORD', 'YOUR_STRONG_PASSWORD' );
define( 'DB_HOST', 'localhost' );
```

Make sure the database exists and the user has permissions.

You can test the database account from the terminal:

``` bash
mariadb -u wordpress -p -h localhost wordpress
```

Enter the database user's password when prompted.

If the connection succeeds, exit the MariaDB shell:

``` sql
EXIT;
```

### Problem 4 --- Apache displays its default page instead of WordPress

Check enabled sites:

``` bash
ls -l /etc/apache2/sites-enabled/
```

Check whether the WordPress site is enabled:

``` bash
sudo a2ensite wordpress.conf
```

Check whether the default site is still enabled:

``` bash
sudo a2dissite 000-default.conf
```

Test and restart Apache:

``` bash
sudo apache2ctl configtest
sudo systemctl reload apache2
```

### Problem 5 --- WordPress displays a PHP-related error

Check PHP:

``` bash
php -v
```

Check loaded modules:

``` bash
php -m
```

Check Apache logs:

``` bash
sudo tail -n 50 /var/log/apache2/wordpress_error.log
```

The PHP CLI and Apache PHP configuration can differ, so an extension
appearing in `php -m` does not always prove that the Apache PHP
environment has loaded it. Review Apache's logs and module configuration
if necessary.

------------------------------------------------------------------------

## 16. Useful Commands for Daily Administration

  -----------------------------------------------------------------------------------------
  Task                                Command
  ----------------------------------- -----------------------------------------------------
  Start Apache                        `sudo systemctl start apache2`

  Stop Apache                         `sudo systemctl stop apache2`

  Restart Apache                      `sudo systemctl restart apache2`

  Reload Apache                       `sudo systemctl reload apache2`

  Check Apache                        `sudo systemctl status apache2`

  Start MariaDB                       `sudo systemctl start mariadb`

  Stop MariaDB                        `sudo systemctl stop mariadb`

  Restart MariaDB                     `sudo systemctl restart mariadb`

  Check MariaDB                       `sudo systemctl status mariadb`

  Open MariaDB shell as admin         `sudo mariadb`

  Test Apache configuration           `sudo apache2ctl configtest`

  View Apache error log               `sudo tail -f /var/log/apache2/error.log`

  View WordPress site error log       `sudo tail -f /var/log/apache2/wordpress_error.log`
  -----------------------------------------------------------------------------------------

------------------------------------------------------------------------

## 17. What We Learned

By completing this exercise, we practised several Linux server
administration concepts:

1.  **Package management:** Updating Ubuntu and installing software with
    APT.
2.  **Service management:** Starting, stopping, enabling, and checking
    services with `systemctl`.
3.  **Web server configuration:** Installing Apache and configuring a
    Virtual Host.
4.  **Database administration:** Securing MariaDB, creating a database,
    creating a database user, and granting privileges.
5.  **PHP environment:** Installing PHP and the extensions required by
    WordPress.
6.  **File system administration:** Working with `/var/www/html`,
    ownership, and permissions.
7.  **Application configuration:** Connecting WordPress to MariaDB
    through `wp-config.php`.
8.  **Web application management:** Completing the WordPress setup and
    using its administration dashboard.

### Final architecture

``` text
                  LOCAL UBUNTU MACHINE
                Ubuntu 24.04.1 LTS
                         |
              +----------+----------+
              |                     |
              v                     v
          Web Browser          Linux Services
         localhost:80                |
                                     |
                                  Apache2
                                     |
                                     v
                               WordPress Files
                             /var/www/html/
                                wordpress
                                     |
                                     v
                                  PHP 8.3
                                     |
                                     v
                                  MariaDB
                                     |
                                     v
                              wordpress Database
```

## 18. Suggested Next Learning Steps

After completing the installation, continue with these topics:

1.  **WordPress content management:** Create posts, pages, menus, and
    categories.
2.  **Themes and plugins:** Install a theme and explore plugin
    functionality.
3.  **WordPress database architecture:** Learn how WordPress stores
    posts, users, comments, and settings in MariaDB.
4.  **Apache Virtual Hosts:** Host more than one local website on the
    same Apache server.
5.  **Linux permissions:** Understand users, groups, ownership, and file
    permissions in more depth.
6.  **WordPress security:** Learn about updates, backups, administrator
    accounts, and secure configuration.
7.  **Backup and restoration:** Back up both the WordPress files and
    MariaDB database.
8.  **Cloud deployment:** Deploy the application on a public Linux
    server with a domain name and HTTPS.

------------------------------------------------------------------------

## Conclusion

We successfully installed WordPress on Ubuntu 24.04.1 LTS using the LAMP
stack.

Apache handles browser requests, PHP executes WordPress, and MariaDB
stores website information. The WordPress application is available
locally through `http://localhost`, and its administration dashboard is
available through `http://localhost/wp-admin`.

This practical exercise provides a foundation in Linux administration,
Apache configuration, PHP, MariaDB, and CMS deployment.
