## Html entities

You can pass html entities into every attribute, for example if you want to use unicode symbols, svg, image tags, etc. Example:

```html
<static-terminal :prompt="prompt"></static-terminal>
```

```javascript
export default {
  data: () => {
    return {
      prompt: '<img src="something.jpg" />'
    }
  }
}
```

## CSS

Every part of the component can be easily customized via css. The following classes are set on the elements:

| class                                        | description                                                                  |
| -------------------------------------------- | ---------------------------------------------------------------------------- |
| `static_terminal`                            | Main wrapper class                                                           |
| `static_terminal__header`                    | Header wrapper class                                                         |
| `static_terminal__header__text`              | Header text (on the left)                                                    |
| `static_terminal__header__toolbar`           | Header toolbar (on the right)                                                |
| `static_terminal__body`                      | Body wrapper class                                                           |
| `static_terminal__command_with_result`       | Wrapper for each given `command` object (so `prompt` + `command` + `result`) |
| `static_terminal__command_with_prompt`       | Wrapper for `command` and `prompt` of a command                              |
| `static_terminal__prompt`                    | Prompt of a single command                                                   |
| `static_terminal__command`                   | Single command                                                               |
| `static_terminal__result`                    | Result of a command                                                          |