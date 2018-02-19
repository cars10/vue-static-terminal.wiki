* Default
* Simple example

## Default 

```html
<vue-static-terminal></vue-static-terminal>
```

```javascript
export default {}
```

## More complex example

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
        prompt: '/ >',
        commands: [
          {command: 'ls', result: 'file1 file2'},
          {command: 'whoami', result: 'root'}
        ]
      }
    }
  }
}
```