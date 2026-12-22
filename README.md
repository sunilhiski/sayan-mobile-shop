Sayan Mobile Shop

Complete PHP-based GSM Service, Mobile Repair & Unlock Shop Management Platform.

Sayan Mobile Shop is a web-based platform designed for GSM service centers, mobile repair shops and online mobile service businesses. It combines product sales, IMEI unlocking services, customer accounts, payments, supplier automation and shop administration in one system.

🌐 GitHub: https://github.com/Sunilhiski/sayan-mobile-shop

🚀 Features

🛒 Online Shop

* Product catalogue and categories
* Product search and sorting
* Shopping cart and checkout
* Coupon and discount management
* Order tracking
* Stock management

📱 GSM & Unlock Services

* IMEI-based unlock requests
* IMEI validation
* Carrier unlock services
* Server and remote services
* Automatic supplier order processing
* Dhru Fusion-compatible API integration
* Unlock request tracking

💳 Payment System

* Khalti ePayment integration
* Bank transfer payments
* Payment receipt uploads
* Cash on delivery
* Customer wallet
* Wallet top-ups
* Refund management

👤 Customer Management

* Customer registration and login
* Secure password hashing
* Password reset
* Customer wallet
* Order history
* Customer search and management

⚙️ Admin Dashboard

* Sales dashboard
* Order management
* Product management
* Unlock request management
* Customer management
* Payment management
* Inventory management
* Reports and analytics
* Database backups
* Email and SMTP settings

🤖 Automation & AI-Style Tools

* Automated supplier processing
* Supplier API testing
* Automatic service pricing
* Currency exchange rate updates
* Marketing content generator
* Automated PHP security and bug audit
* PHP syntax checking
* Security issue detection
* Optional automatic code fixes

The marketing and audit tools use application logic and templates; they do not require an external AI API.

📈 SEO & Marketing

* SEO score checker
* Meta titles and descriptions
* XML sitemap
* Robots.txt
* Open Graph metadata
* Structured data
* Marketing post generator
* Coupon management

🔐 Security

* Password hashing
* CSRF protection
* Secure session handling
* File upload validation
* Admin authentication
* Payment verification
* Protected database and configuration files

🛠️ Technology Stack

Technology	Purpose
PHP 8.1+	Backend
SQLite	Database
HTML5	Frontend
CSS3	Responsive design
JavaScript	Interactive features
cURL	API communication
Apache / Nginx	Web server
Python 3	Test utilities

📋 Requirements

* Ubuntu Linux or compatible hosting
* PHP 8.1 or newer
* PDO SQLite
* cURL extension
* Fileinfo extension
* Apache or Nginx
* Python 3 and curl for the test suite

No Composer or separate database server is required by the documented setup.

📥 Installation

1. Clone repository

git clone https://github.com/Sunilhiski/sayan-mobile-shop.git
cd sayan-mobile-shop

2. Configure PHP

Install the required packages on Ubuntu:

sudo apt update
sudo apt install -y \
php php-cli php-sqlite3 \
php-curl php-fileinfo \
php-mbstring php-xml \
php-zip unzip

3. Configure shop settings

Edit:

includes/config.php

Configure:

* Shop name
* Website URL
* Currency
* WhatsApp number
* Email address
* Shipping settings
* Bank payment details
* Payment API credentials

Never publish real API keys or passwords.

4. Set folder permissions

Ensure PHP can write to the application’s data directory:

sudo chown -R www-data:www-data data
sudo chmod -R 750 data

Adjust the web server user if your hosting uses a different account.

5. Run locally

php -S 0.0.0.0:8000 router.php

Open:

http://YOUR_SERVER_IP:8000

6. Admin setup

Open:

/admin/login.php

Follow the first-admin setup process. A setup key is required to create the initial owner account.

🔄 Cron Automation

Run the scheduled automation every five minutes:

*/5 * * * * /usr/bin/php /path/to/sayan-mobile-shop/cron.php

This handles scheduled order and supplier processing.

🧪 Testing

Run the automated test suite:

bash tests/run_all.sh

Warning: Run tests only in a disposable test environment. The test suite can delete the application’s database and backup data.

🌐 Deployment

Supported deployment environments:

* Ubuntu VPS
* aaPanel
* Apache
* Nginx
* PHP hosting

Enable HTTPS before accepting real payments.

⚠️ Security Notice

* Never commit database credentials or API secrets.
* Do not upload customer information or payment receipts.
* Keep production backups private.
* Test payment integrations in sandbox mode.
* Review security findings before applying automatic fixes.
* Only process unlock requests for devices the customer owns or is authorized to unlock.

📌 Project Status

Active development.

Features, compatibility and security should be tested in your own deployment environment before production use.

👨‍💻 Developer

 Sunil Hiski Magar

GitHub: https://github.com/Sunilhiski

📄 License

No open-source license has been specified yet. All rights are reserved unless a license is added to this repository.
