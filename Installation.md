## # Requirements

This package has been tested with PHP versions 5.6 - 8.0 (basically those that Laravel supports). 
It has been developed targeting Laravel 5.x and tested on Laravel 5.2 and Laravel 5.3. Laravel 8 version is the latest version.

## Installation

1. If you are running Laravel 7 or above add this line to composer.json:
<pre>
`"require": {
	"laravel-rest-api": "^7.0"
}`
</pre>
 
2. If you are running Laravel 6 or above but below laravel 7 add this line to composer.json:
<pre>
`"require": {
    "laravel-rest-api": "^6.0"
}`
</pre>

3. If you are running Laravel 5.8 or above but below laravel 6 add this line to composer.json:
<pre>
`"require": {
    "laravel-rest-api": "^5.0"
}`
</pre>

4. If you are running Laravel 5.6 or 5.7 add this line to composer.json:
<pre>
`"require": {
    "laravel-rest-api": "^4.0"
}`
</pre>

5. If you are running Laravel 5.5 add this line to composer.json:
<pre>
`"require": {
    "laravel-rest-api": "^3.0"
}`
</pre>

6. If you are running Laravel 5.4 add this line instead:
<pre>
`"require": {
    "laravel-rest-api": "^2.0"
}`
</pre>

7. If you are running Laravel 5.3 add this line instead:
<pre>
`"require": {
    "laravel-rest-api": "^1.0"
}`
</pre>

8. If you are running Laravel 5.2 or lower:
<pre>
`"require": {
    "laravel-rest-api": "^0.0"
}`
</pre>

9. Run `composer update`

10. Add service provider and facade alias in `app.php`
<pre>
`'providers' => [
    ...
    \RestAPI\Providers\ApiServiceProvider::class
    ...
];`
</pre>
<pre>
`'alias' => [
    ...
    "ApiRoute" => \RestAPI\Facades\ApiRoute::class
    ...
];`
</pre>