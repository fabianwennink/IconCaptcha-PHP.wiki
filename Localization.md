## Strings
You have the option to customize the text strings used in the widget within your JavaScript code. This allows you to change the language displayed in the widgets to suit your needs. Below you'll find all text strings that can be modified, including their default values.

| Text string | Default value |
| ------ | ------ |
| `locale.header` | Select the image displayed the `<u>least</u>` amount of times |
| `locale.initialization.verify` | Verify that you are human. |
| `locale.initialization.loading` | Loading challenge... |
| `locale.correct` | Verification complete. |
| `locale.incorrect.title` | Uh oh. |
| `locale.incorrect.subtitle` | You've selected the wrong image. |
| `locale.timeout.title` | Please wait. |
| `locale.timeout.subtitle` | You made too many incorrect selections. |

## Configuration
The code below shows how you can modify these text strings. The text strings are part of the widget configuration, which must be passed to the `init` function during initialization.

If you do not wish to modify the strings, you may leave out the `locale` property of the object completely, as the default values will be used in that case.

```js
IconCaptcha.init('.iconcaptcha-widget', {
    // ...
    locale: {
        header: 'Select the image displayed the <u>least</u> amount of times',
        initialization: {
            verify: 'Verify that you are human.',
            loading: 'Loading challenge...',
        },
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
```