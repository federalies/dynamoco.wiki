1. [Importing]
2. [Constructor]
3. [ascending]
4. [consistentRead]
5. [descending]
5. [descending]
5. [descending]
5. [descending]



## Importing 

```js
// after 
// npm i dynamoco -S
import { mocoQuery } from 'dynamoco' // ES Modules
const {mocoQuery} = require('dynamoco')  // CJS
```

## Constructor

`mocoQuery(table:string, startingState?: {})` 
- returns a `mocoQuery` object with methods to change the resulting queryParam 
- it will remember the table to query

#### Exmaple

```js
const moco = mocoQuery('myTable')
```

## Ascending

`mocoQuery.ascending()` 
- returns a `mocoQuery` object with internal state changed to give results in ascending order based on a Range Key
- Everything is chainable

#### Exmaple

```js
const moco1 = mocoQuery('myTable')
const moco2 = moco1.ascending()
//or 
const moco3 = mocoQuery('myTable').ascending()


```




