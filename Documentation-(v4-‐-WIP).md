**This is documentation (work in process) for the upcoming release of IconCaptcha 4.**

## Requirements
* __PHP__ >= __7.4__
* Have the [JSON extension](https://www.php.net/manual/en/json.installation.php) installed and enabled.
* Have the [GD extension](https://www.php.net/manual/en/book.image.php) or [ImageMagick](https://www.php.net/manual/en/book.imagick.php) installed and enabled for image processing.

### Database support
In order to use one of the provided database storage drivers, ensure these requirements are met.
* Have the [PDO extension](https://www.php.net/manual/en/book.pdo.php).
* Have the required [PDO driver](https://www.php.net/manual/en/pdo.drivers.php) for your database type installed and enabled.   

## Installation

### Composer
Install IconCaptcha with Composer by using the following command.
```
composer require fabianwennink/iconcaptcha
```

### Manual
1. Download <a href="https://github.com/fabianwennink/jQuery-Icon-Captcha-Plugin/releases">IconCaptcha for PHP</a>.
2. Download the <a href="https://github.com/fabianwennink/IconCaptcha-Plugin-Front-End/releases">IconCaptcha client-side package</a>.
3. Unpack both repositories to somewhere on your computer.
4. Drag the content of the ```dist/``` folder of the IconCaptcha client-side package into the ```assets/``` folder of the IconCaptcha PHP package.
5. Check the ```assets/``` folder and make sure you see the following sub-folders: ```css/```, ```icons/``` and ```js/```.

_Note: To make it easier to try out the example captchas, the client-side package is already included in this repository.
However, these files might not always be up-to-date. To ensure you always have the latest version, please follow the instructions above._

## Implementation

### 1. HTML

Add the IconCaptcha widget inside the form you wish to protect. The widget will be generated inside this element.
Use the `data-theme` attribute to specify which theme should be used. By default, IconCaptcha comes with 2 themes: `light` and `dark`. If no theme is given, IconCaptcha will default to the light theme.

To further improve the security of your form, a CSRF token may be added as shown in the example. **Note that if you can't run PHP in your HTML page, this feature will not function and should be disabled in the IconCaptcha configuration (by setting the `token` option to `false`).**

```html
<form method="post">

    <!-- The IconCaptcha widget will be rendered in this element -->
    <div class="iconcaptcha-widget" data-theme="light"></div>
    
    <!-- Additional security token to prevent CSRF. Optional but highly recommended - disable in config. -->
    <?php echo \IconCaptcha\Token\IconCaptchaToken::render(); ?>

</form>

<!-- Include the IconCaptcha assets - Change the paths according to your installation -->
<link href="/path/to/assets/css/icon-captcha.min.css" rel="stylesheet" type="text/css">
<script src="/path/to/assets/js/icon-captcha.min.js" type="text/javascript"></script>

```
___

### 2. PHP

The following code processes every captcha request and can be found in [captcha-request.php](https://github.com/fabianwennink/IconCaptcha-Plugin-jQuery-PHP/blob/master/examples/captcha-request.php). It must be accessible as an endpoint to be used in the client-side. In the JavaScript code, this endpoint must be specified in the `validationPath` configuration option. The [captcha-config.php](https://github.com/fabianwennink/IconCaptcha-Plugin-jQuery-PHP/blob/master/examples/captcha-config.php) script loaded in the example below contains the IconCaptcha configuration and must be included before the `IconCaptcha` class is called. 

**If you haven't installed installed IconCaptcha with Composer, make sure you still load the autoloader included in the downloaded ZIP.**

```php
<?php

require_once __DIR__ . '/../vendor/autoload.php';

use IconCaptcha\IconCaptcha;

try {

    // Start a session.
    // Note: check the documentation to see whether you need this.
    session_start();

    // Load the IconCaptcha options.
    $options = require 'captcha-config.php';

    // Create an instance of IconCaptcha.
    $captcha = new IconCaptcha($options);

    // Handle the CORS preflight request.
    $captcha->handleCors();

    // Process the request.
    $captcha->request()->process();

    // Request was not supported/recognized.
    http_response_code(400);

} catch (Throwable $exception) {

    http_response_code(500);

    // ADD YOUR CUSTOM ERROR LOGGING SERVICE HERE.

}
```

___

### 3. JavaScript

To render the IconCaptcha widget, the following code should be added to the page. Both plain JavaScript and jQuery are supported and function exactly the same. Use the implementation you prefer. An example for jQuery can be found further down.

```html
<script type="text/javascript">
    
    // JavaScript implementation.
    document.addEventListener('DOMContentLoaded', function() {
        IconCaptcha.init('.iconcaptcha-widget', {
            general: {
                validationPath: '/path/to/captcha-request.php', // required, change path according to your installation.
                fontFamily: 'inherit',
                credits: 'show',
            },
            security: {
                clickDelay: 500,
                hoverDetection: true,
                enableInitialMessage: true,
                initializeDelay: 500,
                selectionResetDelay: 3000,
                loadingAnimationDelay: 1000,
            },
            messages: {
                initialization: {
                    verify: 'Verify that you are human.',
                    loading: 'Loading challenge...',
                },
                header: 'Select the image displayed the <u>least</u> amount of times',
                correct: 'Verification complete.',
                incorrect: {
                    title: 'Uh oh.',
                    subtitle: "You've selected the wrong image.",
                },
                timeout: {
                    title: 'Please wait.',
                    subtitle: 'You made too many incorrect selections.'
                }
            }
        });
    });
</script>
```

#### jQuery
If you wisht to use jQuery, make sure that the jQuery library is loaded **before** initializing IconCaptcha.

```html
<script src="//ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
<script type="text/javascript">
    
    // IconCaptcha hooks into jQuery, if you rather use jQuery instead of plain JavaScript.
    // Note that the jQuery library should be loaded prior to initializing IconCaptcha.
    $(document).ready(function() {
        $('.iconcaptcha-widget').iconCaptcha({
            // The captcha options go here like demonstrated in the example above.
        })
    });
</script>
```

___

## Options

The following options allow you to customize IconCaptcha to your liking. All the options are __optional__, however you might still want to take a look at the ```captchaAjaxFile``` option and make sure the path is set correctly.

### PHP

Note: Every dot (.) in the Option value means it's a level deeper (nested array).

| Option | Description | Default |
| ------ | ------ | ------ |
| `iconPath` | The absolute path to the `/assets/icons` folder. This path will vary depending on how you implement IconCaptcha. For the example implementations, the absolute path `__DIR__ . '/../assets/icons/'` is used. Make sure this path is correct, or else no image can be generated by the server. | `null` |
| `themes` | See the 'Custom Themes' section at the bottom of the page. |  |
| `messages` | See the 'PHP' message options in the 'Messages' section below. |  |
| `image.availableIcons` | Number of unique icons available. By default, IconCaptcha ships with 180 unique icons. | `180` |
| `image.amount.min` | The minimum amount of icons which can be shown in the captcha. Value must be lower or equal to the max. amount, not lower than 5 or higher than 8. | `5` |
| `image.amount.max` | The maximum amount of icons which can be shown in the captcha. Value must be higher or equal to the min. amount, not lower than 5 or higher than 8.| `8` |
| `image.rotate` | If the icons in the captcha should (sometimes) randomly rotate 90, 180, or 270 degrees. | `true` |
| `image.flip.horizontally` | If the icons in the captcha should (sometimes) randomly flip horizontally. | `true` |
| `image.flip.vertically` | If the icons in the captcha should (sometimes) randomly flip vertically. | `true` |
| `image.border` | If the separator between the icons should be visible. | `true` |
| `attempts.amount` | The number of times a user can make a wrong selection before having to wait some time (`attempts.timeout`). Will be ignored if `attempts.timeout` is set to `0`.  | `5` |
| `attempts.timeout` | The time _(in seconds)_ the user must wait before being able to use the captcha again, after reaching the set amount of wrong selections (`attempts.amount`). Set to `0` to disable the timeout function completely. | `30` |
| `token` | If the CSRF token security feature should be used or not. When enabled, a hidden input field `<input type="hidden" name="_iconcaptcha-token" value="<?= IconCaptcha::token() ?>"/>` should be included in the form in which the captcha holder element is located (see the 'HTML form' in the 'Usage' section above). Optional, but highly recommended to leave enabled. | `true` |

### JavaScript / jQuery

Note: Every dot (.) in the Option value means it's a level deeper (nested object).

| Option | Description | Default |
| ------ | ------ | ------ |
| `general.validationPath` | The path to ```captcha-request.php```. Make sure you use the correct path else IconCaptcha won't be able to request the images or validate the input. | `null` |
| `general.fontFamily` | Changes the font family used by the captcha. Leaving this blank will default the captcha to using the page font family. | `null` |
| `general.credits` | Show, hide or disable the credits element of the captcha. Hiding the credits will still add the credits to the HTML, but it will not be visible (only to crawlers). Disabling the credits will neither show or add the HTML. Use `show`, `hide` or `disabled`. __Please leave it enabled so people can find and use the captcha themselves.__ | `'show'` |
| `security.clickDelay` | The time _(in milliseconds)_ during which the user can't select an image. Set to `0` to disable. | `1500` |
| `security.hoverDetection` | Prevent clicking on any icon until the cursor hovers over the captcha icon selection area. | `true` |
| `security.enableInitialMessage` | Show the initial 'verify that you are human' screen and make the user initialize the captcha. Keeping this enabled increases security and prevents additional load on the server. Set to `false` to instantly load the captcha data and image from the server upon page load (not recommended!). | `true` |
| `security.initializeDelay` | The time _(in milliseconds)_ between the user clicking on the captcha to initialize it, and the captcha fetching it's data from the server. Set to 0 to instantly disable the delay. This option is ignored when `security.enableInitialMessage` is set to `false`.  | `500` |
| `security.selectionResetDelay` | The time _(in milliseconds)_ it takes to reset the captcha after a wrong icon selection. Set to `0` to disable. | `3000` |
| `security.loadingAnimationDelay` | The time _(in milliseconds)_ during which a loading animation will play until the user input actually gets validated. | `1000` |
| `security.invalidateTime` | The time _(in milliseconds)_ after which an initialized captcha will automatically invalidate and reset itself. Set to `0` to disable. | `1000 * 60 * 2` |
| `messages` | See the 'Javascript / jQuery' message options in the 'Messages' section below. |

## Messages
The following strings will be used by IconCaptcha, and can be changed / translated to your liking.

### Javascript / jQuery
See the JavaScript / jQuery implementation example at the 'Usage' section to see how to set these messages.

| Message | Default value |
| ------ | ------ |
| `messages.header` | Select the image displayed the `<u>least</u>` amount of times |
| `messages.correct` | Verification complete. |
| `messages.incorrect.title` | Uh oh. |
| `messages.incorrect.subtitle` | You've selected the wrong image. |
| `messages.timeout.title` | Please wait 60 sec. |
| `messages.timeout.subtitle` | You made too many incorrect selections. |
| `messages.initialization.verify` | Verify that you are human. |
| `messages.initialization.loading` | Loading challenge... |

```html
<script type="text/javascript">
    document.addEventListener('DOMContentLoaded', function() {
        IconCaptcha.init('.iconcaptcha-holder', {
            messages: {
                initialization: {
                    verify: 'Verify that you are human.',
                    loading: 'Loading challenge...'
                },
                header: 'Select the image displayed the <u>least</u> amount of times',
                correct: 'Verification complete.',
                incorrect: {
                    title: 'Uh oh.',
                    subtitle: "You've selected the wrong image."
                },
                timeout: {
                    title: 'Please wait 60 sec.',
                    subtitle: 'You made too many incorrect selections.'
                }
            }
        });
    });
</script>
```

___

## Events
Events will be triggered at various point in the client-side code. You can use a custom script to hook into the events and execute your own code if necessary.
**Note that you should not rely on these events, as these are purely client-side and can be triggered manually by attackers. ALWAYS PERFORM THE SERVER-SIDE VALIDATION!**

| Event | Description |
| ------ | ------ |
| `init` | Fires when the IconCaptcha has been fully built and the image details have been requested from the server. |
| `selected` | Fires when the user selects an icon, regardless of if the icon is correct or not. |
| `refreshed` | Fires when the user selected an incorrect icon and IconCaptcha is done refreshing it's challenge. |
| `timeout` | Fires when the user made too many incorrect selections and the captcha is in timeout mode for a period of time. |
| `invalidated` | Fires when the IconCaptcha invalidated itself after a period of time without user interaction. |
| `reset` | Fires when the a captcha instance was manually reset using the `reset` function. |
| `success` | Fires when the user selected the correct icon. |
| `error` | Fires when the user selected the incorrect icon. |

## Reset a captcha instance
It is possible to manually reset a specific captcha instance, and even every captcha instance present on the webpage.   

To do so, simply call the `IconCaptcha.reset()` function from within your custom JavaScript code. This will reset every rendered captcha instance on the page. If you only wish to target a specific instance, pass the instance identifier _(a `number`, going up from `1` to the maximum number of instances rendered on the page)_ to the reset function: `IconCaptcha.reset(1)`.

## Custom Themes

To register a custom CSS theme, you must register it in the IconCaptcha PHP options before it can be properly used.
For each custom theme, an icon color and icon separator color must be picked. The example code below shows the custom theme `black` being registered.

```php
<?php
    return [
        ...
        // Configurations for additional custom themes.
        'themes' => [
            'black' => [
                // Specifies which icon type should be used: light or dark.
                'iconStyle' => 'light',
                // Specifies the RGB color of the icon separator.
                'separatorColor' => [20, 20, 20],
            ],
        ],
        ...
    ]);
?>
```

By default, the icon theme colors `light` and `dark` are available. The icons can be found in the `dist/icons/` folder of the client-side package, or the `assets/icons/` folder of the PHP package. If you wish to add any other icon color, you must copy all the icons from either the `light` or `dark` folder to a new folder, and use photo editing software to change the icons into your desired color.

For reference:
- Captcha theme `light` uses the `light` icon color, which use **black** icons.
- Captcha theme `dark` uses the `dark` icon color, which use **white** icons.