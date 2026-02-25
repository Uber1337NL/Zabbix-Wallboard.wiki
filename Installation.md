# Requirements

- **PHP**: 8.2 or higher
  - The v8.2 requirement is for the upcoming impementation of the match() function *which, as, in v2.0 of the wallboard, isn't implemented yet. The upcoming Zabbix v8.0 LTS release will requires PHP 8.2 we stick to this version and follow the Zabbix requirements. Apart from that, all versions older than PHP8.2 are End of Life. PHP 8.2 is supported till December 31, 2026
- **PHP Extensions**:
  - curl
  - json
  - openssl
  - session
- **Web Server**: Apache 2.4+ or Nginx 1.18+
- **Zabbix**: 6.4 or higher (API access required)
- **Composer** (optional, for .env file support)

# 1. Clone or Download

```bash
cd /var/www
git clone https://github.com/yourusername/zabbix-wallboard.git
cd zabbix-wallboard
```

# 2. Set Permissions

```bash
sudo chown -R www-data:www-data /var/www/zabbix-wallboard
sudo chmod -R 755 /var/www/zabbix-wallboard
```

# 3. Configure Web Server

## Configuration

### Environment Variables

The application supports three methods for setting environment variables:

#### Required Variables

| Variable | Description | Example |
| -------- | ----------- | ------- |
| `ZABBIX_URL` | Full URL to Zabbix API endpoint | `https://zabbix.example.com/api_jsonrpc.php` |
| `ZABBIX_API_TOKEN` | Zabbix API user | `123456xxxxxx` |
| `BASIC_AUT` | Use Basic HTTP Authentication | false |
| `ZABBIX_BASIC_AUTH_USER` | Zabbix Basic HTTP auth username | zbxwallboard |
| `ZABBIX_BASIC_AUTH_PASS` | Zabbix Basic HTTP auth password | MySuperSecretPassword |

# Apache Setup

## Method 1: Virtual Host (Recommended)

Create/edit Apache virtual host configuration:

```bash
sudo nano /etc/apache2/sites-available/zabbix-wallboard.conf
```

Add the following:

```apache
<VirtualHost *:80>
    ServerName wallboard.example.com
    ServerAdmin admin@example.com
    DocumentRoot /var/www/zabbix-wallboard

    # Environment Variables
    SetEnv ZABBIX_URL "https://zabbix.example.com/api_jsonrpc.php"
    SetEnv ZABBIX_USERNAME "zbxwallboard"
    SetEnv ZABBIX_PASSWORD "your_password_here"
    SetEnv ZABBIX_BASIC_AUTH "0"

    <Directory /var/www/zabbix-wallboard>
        Options -Indexes +FollowSymLinks
        AllowOverride All
        Require all granted

        # Security Headers
        Header always set X-Frame-Options "SAMEORIGIN"
        Header always set X-Content-Type-Options "nosniff"
        Header always set X-XSS-Protection "1; mode=block"
    </Directory>

    # Protect sensitive files
    <FilesMatch "^\." >
        Require all denied
    </FilesMatch>

    # Enable compression
    <IfModule mod_deflate.c>
        AddOutputFilterByType DEFLATE text/html text/plain text/xml text/css text/javascript application/javascript
    </IfModule>

    ErrorLog ${APACHE_LOG_DIR}/wallboard_error.log
    CustomLog ${APACHE_LOG_DIR}/wallboard_access.log combined
</VirtualHost>
```

**Enable the site:**

```bash
sudo a2enmod env headers rewrite deflate
sudo a2ensite zabbix-wallboard
sudo systemctl restart apache2
```

## Method 2: .htaccess

Create `.htaccess` in the application root:

```apache
# Environment Variables
SetEnv ZABBIX_URL "https://zabbix.example.com/api_jsonrpc.php"
SetEnv ZABBIX_USERNAME "zbxwallboard"
SetEnv ZABBIX_PASSWORD "your_password_here"
SetEnv ZABBIX_BASIC_AUTH "0"

# Security
<Files .env>
    Require all denied
</Files>

<FilesMatch "^\." >
    Require all denied
</FilesMatch>

# Rewrite rules
<IfModule mod_rewrite.c>
    RewriteEngine On
    RewriteBase /
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteRule ^(.*)$ index.php [L,QSA]
</IfModule>
```

**Note**: Ensure `AllowOverride All` is set in your Apache configuration.

# Nginx Setup

Create/edit Nginx server block:

```bash
sudo nano /etc/nginx/sites-available/zabbix-wallboard
```

Add the following:

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name wallboard.example.com;
    root /var/www/zabbix-wallboard;
    index index.php index.html;

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;

    # Logging
    access_log /var/log/nginx/wallboard_access.log;
    error_log /var/log/nginx/wallboard_error.log;

    # Hide sensitive files
    location ~ /\. {
        deny all;
        access_log off;
        log_not_found off;
    }

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.2-fpm.sock;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;

        # Environment Variables
        fastcgi_param ZABBIX_URL "https://zabbix.example.com/api_jsonrpc.php";
        fastcgi_param ZABBIX_USERNAME "zbxwallboard";
        fastcgi_param ZABBIX_PASSWORD "your_password_here";
        fastcgi_param ZABBIX_BASIC_AUTH "0";
    }

    # Static files caching
    location ~* \.(jpg|jpeg|png|gif|ico|css|js|svg|woff|woff2|ttf|eot)$ {
        expires 30d;
        add_header Cache-Control "public, immutable";
    }

    # Deny access to config files
    location ~ /config\.php$ {
        deny all;
    }
}
```

**Enable the site:**

```bash
sudo ln -s /etc/nginx/sites-available/zabbix-wallboard /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

# Using .env File

This method keeps sensitive credentials out of web server configuration files.

## 1. Install PHP dotenv Library

```bash
cd /var/www/zabbix-wallboard
composer require vlucas/phpdotenv
```

## 2. Create .env File

```bash
nano .env
```

Add your configuration:

```bash
# Zabbix API Configuration
ZABBIX_URL=https://zabbix.example.com/api_jsonrpc.php
ZABBIX_USERNAME=zbxwallboard
ZABBIX_PASSWORD=SuperSecretPassword123
ZABBIX_BASIC_AUTH=0
```

## 3. Secure .env File

```bash
chmod 640 .env
chown www-data:www-data .env
```

## 4. Update config.php

Add at the top of `config.php`:

```php
<?php

require_once __DIR__ . '/vendor/autoload.php';

$dotenv = Dotenv\Dotenv::createImmutable(__DIR__);
$dotenv->load();

return [
    'ZABBIX' => [
        'URL' => $_ENV['ZABBIX_URL'] ?? 'https://zabbix.example.com/api_jsonrpc.php',
        'USERNAME' => $_ENV['ZABBIX_USERNAME'] ?? '',
        'PASSWORD' => $_ENV['ZABBIX_PASSWORD'] ?? '',
        'BASIC_AUTH' => (bool)($_ENV['ZABBIX_BASIC_AUTH'] ?? false),
        'VERIFY_SSL' => true,
        'TIMEOUT' => 30,
        'CONNECT_TIMEOUT' => 5
    ],
    // ... rest of configuration
];
```

## 5. Add .env to .gitignore

```bash
echo ".env" >> .gitignore
echo "vendor/" >> .gitignore
```

# Additional Configuration Options

Edit `config.php` to customize:

```php
'DISPLAY' => [
    'TITLE' => 'Zabbix Wallboard',            // Page title
    'PROBLEM_COUNT_SHOW' => 0,                // Max problems to show (0 = unlimited)
    'LUNCH_REMINDERS' => [                    // Now an array for multiple breaks and shifts
        ['start' => 1200, 'end' => 1230],     // Obvious. Break starts at 1200 and stops at 1230
        ['start' => 1730, 'end' => 1800],     // Keep in mind. The break logo with cutlery is onli
    ]                                         // Visible is there are no problems to display.
],

'SESSION' => [
    'LIFETIME' => 3600,                        // Session lifetime in seconds
    'COOKIE_HTTPONLY' => true,                 // HttpOnly flag
    'COOKIE_SECURE' => true,                   // Secure flag (HTTPS only)
    'COOKIE_SAMESITE' => 'Strict'              // SameSite policy
],

'ZABBIX' => [
    'VERIFY_SSL' => true,                      // Verify SSL certificates
    'TIMEOUT' => 30,                           // API timeout in seconds
    'CONNECT_TIMEOUT' => 5                     // Connection timeout in seconds
]
```
