# How to use zipcelx
The library takes a simple javascript `config` object and then runs it through the parser and will in the end then create a single `.xlsx` file with a single sheet where all the rows of data given is parsed to the Excel XML format.

```js
import zipcelx from 'zipcelx'

const config = {
  filename: 'general-ledger-Q1',
  sheet: {
    data: [
      [{
        value: 'Income - Webshop',
        type: 'string'
      }, {
        value: 1000,
        type: 'number'
      }]
    ]
  }
}

zipcelx(config)
```
When zipcelx gets called it will take the config and create a a `.xlsx` that is then downloaded.