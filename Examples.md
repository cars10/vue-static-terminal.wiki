1. Default
2. Simple
3. Complex

## 1. Default

Codepen for this example: [vue-static-terminal - example 1 (default)](https://codepen.io/cars10/pen/gvvKML)

```html
<vue-static-terminal></vue-static-terminal>
```

```javascript
export default {}
```

## 2. Simple

Codepen for this example: [vue-static-terminal - example 2 (simple)](https://codepen.io/cars10/pen/JppZNP)

```html
<vue-static-terminal :header="terminal.header"
                     :prompt="terminal.prompt"
                     :commands="terminal.commands"></vue-static-terminal>
```
```javascript
export default {
  data: () => {
    return {
      terminal: {
        header: {
          text: 'some Terminal',
          toolbar: '&#x2715;'
        },
        prompt: '/>',
        commands: [
          {command: 'ls', result: 'file1 file2'},
          {command: 'whoami', result: 'root'}
        ]
      }
    }
  }
}
```

## 3. Complex

Codepen for this example: [vue-static-terminal - example 3 (complex)]()

```html
<vue-static-terminal :header="terminal.header"
                     :prompt="terminal.prompt"
                     :commands="terminal.commands"></vue-static-terminal>
```
```javascript
export default {
  data: () => {
    return {
      terminal: {
        header: {
          text: 'some Terminal',
          toolbar: '&#x2715;'
        },
        prompt: '/>',
        commands: [
          {command: 'ls', result: 'file1 file2'},
          {command: 'whoami', result: 'root'}
        ]
      }
    }
  }
}
```