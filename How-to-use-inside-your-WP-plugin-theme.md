Install the package:

```
composer require iamntz/wp-vite-manifest
```

### Register assets like so:

```php
$assetsContainer = new AssetsContainer();
$assets = new Assets(
  [
    'my-custom-script-name' => ['handle' => 'your-script-name-handle-registered-to-wp', 'src' => 'your-script-name-as-it-is-inside-manifest'],
    // ... register as many assets as you need
  ],
  plugins_url('assets/dist', __FILE__), // <<< the URL of where the build files are stored
  plugin_dir_path(__FILE__) . 'assets/dist', // <<< the PATH of the manifest' **directory**
  $assetsContainer
);

$assets->hooks();
```

Note that you don't have to worry about `wp_enqueue_scripts` hook; this must be run as early as possible!

### Enqueue assets:

Note that you don't have to use the WP handle, but the handle you used to register the asset inside the `Assets` class!

```php
$assetsContainer->enqueue('my-custom-script-name'); // this must be called _after_ `wp_enqueue_scripts` was triggered
$assetsContainer->frontendEnqueue('my-custom-script-name'); // this must be called at any time
$assetsContainer->adminEnqueue('my-custom-script-name'); // this must be called at any time
```

You can also add an inline script (e.g. used for JS config):

```php
$assetsContainer->enqueue('your-script-name', 'my_inline_js', [
  'foo' => 'bar'
]);
```

You can even have a callable as a third param, so you have a lazy callback:
```php
$assetsContainer->enqueue('your-script-name', 'my_inline_js', fn() => [
  'foo' => 'bar'
]);
```

Then in your JS code you'll use:

```javascript
console.log(my_inline_js)
```

If you want, you can also have the second argument as a tuple, so you can use the generated component on multiple instances (e.g. on Elementor Widgets):

```php
$assetsContainer->enqueue('your-script-name', ['the_global_object_var_name', 'the_id'], fn() => [
  'foo' => 'bar'
]);
```

Which internally will generate a code similar to this:

```javascript
window.the_global_object_var_name = window.the_global_object_var_name || {}
window.the_global_object_var_name['the_id'] = { foo: 'bar' }
```

You'll then use it like so:

```javascript
console.log( the_global_object_var_name['the_id'] )
```
