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

Codepen for this example: [vue-static-terminal - example 3 (complex)](https://codepen.io/cars10/pen/mXXKBR)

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
          text: "xterm",
          toolbar: "&#x2501;&nbsp;&nbsp;&#x2716;"
        },
        prompt:
          '<svg width="15" height="10" style="fill: #fff"><rect width="10" height="10"></rect><polygon points="10 0, 10 10, 15 5"></polygon></svg>',
        commands: [
          {command: 'whoami', result: 'root'},
          {command: 'uname -r', result: '4.15.1-2-ARCH'},
          {
            command: 'ls -a',
            result: '<strong>.</strong>&nbsp;&nbsp;<strong>..</strong>&nbsp;&nbsp;README.MD&nbsp;&nbsp;.gitignore&nbsp;&nbsp;<strong>src</strong>'
          },
          {command: 'asdf', result: 'command not found: asdf'},
          {prompt: '<svg width="15" height="10" style="fill: #fff"><rect width="10" height="10"></rect><polygon points="10 0, 10 10, 15 5"></polygon><line x1="2" y1="2" x2="8" y2="8" style="stroke:#f00; stroke-width:2"></line><line x1="2" y1="8" x2="8" y2="2" style="stroke:#f00; stroke-width:2"></line></svg>'}
        ]
      }
    }
  }
}
```