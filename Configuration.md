The package comes with various configurable options. To override the default options, you need to publish the config file using the following command:

`
php artisan vendor:publish --provider="Froiden\RestAPI\Providers\ApiServiceProvider"
`

After running this command, a new file api.php will be created in your config directory.