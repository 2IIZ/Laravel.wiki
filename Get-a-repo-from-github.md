### Update your composer 
`composer update`

### Generate a new key 
`php artisan key:generate`


	1. Create database
	2. .env conf
	3. php artisan migrate
		a. verify composer is installed
			i. php composer dump-autoload
		b. Then install libraries
			i. php composer install --no-scripts
		c. Generate key 
php artisan key:generate