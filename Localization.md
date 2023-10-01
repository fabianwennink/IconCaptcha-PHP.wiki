## Strings
You have the flexibility to customize the text strings used by IconCaptcha within your JavaScript code during initialization. This allows you to change the language displayed in the widgets to suit your needs. Below you'll find all text strings that can be modified, including their default values.

| Text string | Default value |
| ------ | ------ |
| `messages.header` | Select the image displayed the `<u>least</u>` amount of times |
| `messages.initialization.verify` | Verify that you are human. |
| `messages.initialization.loading` | Loading challenge... |
| `messages.correct` | Verification complete. |
| `messages.incorrect.title` | Uh oh. |
| `messages.incorrect.subtitle` | You've selected the wrong image. |
| `messages.timeout.title` | Please wait. |
| `messages.timeout.subtitle` | You made too many incorrect selections. |

## Configuration
The code below shows how you can modify these text strings during the widget initialization process. The text strings are part of the widget configuration.

```js
IconCaptcha.init('.iconcaptcha-widget', {
    // ...
    messages: {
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