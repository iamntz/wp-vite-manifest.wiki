## Installation & setup 

```
composer require iamntz/wp-vite-manifest
```

Configure vite.js as described [here (ddev)](https://github.com/iamntz/wp-vite-manifest/wiki/Vite.js-config-for-DDEV) or [here (no ddev)](https://github.com/iamntz/wp-vite-manifest/wiki/Vite.js-config-(no-DDEV))

## Usage

To use it, you'll have to follow the same two steps as you'd normally do (register, then enqueue).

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

Note that you don't have to worry about `wp_enqueue_scripts` hook; instead, this must be run as early as possible and the plugin will hook into the right places.

### Enqueue assets:

⚠️ Note that you don't have to use the WP handle, but the handle you used to register the asset inside the `Assets` class!

```php
$assetsContainer->enqueue('my-custom-script-name'); // this must be called _after_ `wp_enqueue_scripts` was triggered
$assetsContainer->frontendEnqueue('my-custom-script-name'); // this can be called at any time
$assetsContainer->adminEnqueue('my-custom-script-name'); // this can be called at any time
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

### Alternative approach

For convenience, sometimes is nice to define all of your stuff in one place. To do so, you first create a container class:

```php
use iamntz\WpViteManifest\Assets\AssetsContainer;

class MyAssetsContainer
{
    private AssetsContainer $assetsContainer;

    private array $registeredAssets = [];

    public function __construct() {}

    /**
     * @param string                                                                              $handle
     * @param string                                                                              $src
     * @param array{frontend_only: bool, admin_only: bool, enqueue: bool, dependencies: string[]} $overrides
     * @return $this
     */
    public function register(string $handle, string $src, array $overrides = []): self
    {
        $this->registeredAssets[$handle] = array_merge([
            'handle' => $handle,
            'src' => $src,
        ], $overrides);

        return $this;
    }

    public function init(): void
    {
        $this->assetsContainer = new AssetsContainer();

        $baseURL = 'http://my-url/my-dist-folder/dist';

        $assets = new \iamntz\WpViteManifest\Assets\Assets($this->registeredAssets,
            $baseURL, // <<< the URL of where the build files are stored
            ABSPATH . '/my-dist-folder/dist/.vite', // <<< the PATH of the manifest' **directory**
            $this->assetsContainer
        );

        add_action('my-namespace/assets/enqueue', function ($name, $inline_js_var_name = null, $inline_js_data = []) use (
            $assets
        ) {
            try {
                $this->assetsContainer->enqueue($name, $inline_js_var_name, $inline_js_data);
            } catch (\Exception $exception) {
            }
        }, 10, 3);

        $assets->hooks();
    }
}
```

Then register your assets as follows (in either `functions.php` or your init plugin):

```php
(new MyAssetsContainer)
  ->register('my-script-handle', 'your-script-name-as-it-is-inside-manifest.ts')
  // [...etc]
  ->register('another-script-handle', 'another-script-name-as-it-is-inside-manifest.ts');
```
Then, in your theme/plugin, you enqueue the assets as follow:

```php
do_action('my-namespace/assets/enqueue', 'my-script-handle');
do_action('my-namespace/assets/enqueue', 'another-script-handle', 'the_global_object_var_name', [
  'foo' => 'bar'
]);
```

In your JS file you'll be able then to use `the_global_object_var_name.foo`.