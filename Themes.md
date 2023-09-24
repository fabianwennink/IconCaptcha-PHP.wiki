## Available themes

By default, IconCaptcha ships with 2 themes: `light` and `dark`. These themes are designed in such a way that they fit most modern website designs. 

## Custom themes

To register your custom theme, you must configure it in the IconCaptcha PHP options before it can be properly used.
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
- Captcha theme `light` uses the `light` icon set, which contains **black** icons.
- Captcha theme `dark` uses the `dark` icon set, which contains **white** icons.