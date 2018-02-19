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