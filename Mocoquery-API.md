# Contents

Topic/Method listed alphabetically starting with item 3

1.  [Importing](#importing)
2.  [Constructor](#constructor)
3.  [ascending](#asending)
4.  [consistentRead](#consistentread)
5.  [descending](#descending)
7.  [expressionAttributeNames](#expressionAttributeNames)
6.  [expressionAttributeValues](#expressionAttributeValues)
8.  [extract](#extract)
6.  [filter](#filter)
9.  [filterExpression](#filterExpression)
10. [limit](#limit)
11. [projectionExpression](#projectionExpression)
13. [returnConsumedCapacity](#returnConsumedCapacity)
14. [select](#select)
15. [startKey](#startKey)
12. [usingIndex](#usingIndex)
17. [where](#where)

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

## ascending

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

## consistentRead

`mocoQuery.consistentRead: (useConsistent:boolean) => mocoQuery` 
- returns a `mocoQuery` object with internal state changed
- Everything is chainable

#### Exmaple

```js
const moco1 = mocoQuery('myTable')
const moco2 = moco1.consistentRead(true)
//or 
const moco3 = mocoQuery('myTable').consistentRead(false)
```

## descending

`mocoQuery.consistentRead()` 
- returns a `mocoQuery` object with internal state changed
- Everything is chainable

#### Exmaple

```js
const moco1 = mocoQuery('myTable')
const moco2 = moco1.descending()
//or for example:
const moco3 = mocoQuery('myTable').select('*').consistentRead(false).descending()
```

## expressionAttributeValues

`mocoQuery.expressionAttributeValues()` 
- returns a `mocoQuery` object with internal state changed
- Everything is chainable

#### Exmaple

```js
const moco1 = mocoQuery('myTable')
const moco2 = moco1.expressionAttributeValues()
//or 
const moco3 = mocoQuery('myTable').expressionAttributeValues()
```

## expressionAttributeNames

`mocoQuery.expressionAttributeNames()`
- returns a `mocoQuery` obj with internal state thsat has updated
- Chain All the thangs

#### Example

```js
const moco = mocoQuery('MyTable').expressionAttributeNames()
```

## extract

`mocoQuery.extract()`
- returns a `mocoQuery` obj with internal state thsat has updated
- Chain All the thangs

#### Example

```js
const moco = mocoQuery('MyTable').extract()
```

## filterExpression

`mocoQuery.filterExpression()`
- returns a `mocoQuery` obj with internal state thsat has updated
- Chain All the thangs

#### Example

```js
const moco = mocoQuery('MyTable').filterExpression()
```

## filter

`mocoQuery.filter()`
- returns a `mocoQuery` obj with internal state thsat has updated
- Chain All the thangs

#### Example

```js
const moco = mocoQuery('MyTable').filter()
```

## limit

`mocoQuery.limit()`
- returns a `mocoQuery` obj with internal state thsat has updated
- Chain All the thangs

#### Example

```js
const moco = mocoQuery('MyTable').limit()
```

## projectionExpression

`mocoQuery.projectionExpression()`
- returns a `mocoQuery` obj with internal state thsat has updated
- Chain All the thangs

#### Example

```js
const moco = mocoQuery('MyTable').projectionExpression()
```

## usingIndex

`mocoQuery.usingIndex()`
- returns a `mocoQuery` obj with internal state thsat has updated
- Chain All the thangs

#### Example

```js
const moco = mocoQuery('MyTable').usingIndex()
```

## returnConsumedCapacity

`mocoQuery.returnConsumedCapacity()`
- returns a `mocoQuery` obj with internal state thsat has updated
- Chain All the thangs

#### Example

```js
const moco = mocoQuery('MyTable').returnConsumedCapacity()
```

## select

`mocoQuery.select()`
- returns a `mocoQuery` obj with internal state thsat has updated
- Chain All the thangs

#### Example

```js
const moco = mocoQuery('MyTable').select()
```

## startKey

`mocoQuery.startKey()`
- returns a `mocoQuery` obj with internal state thsat has updated
- Chain All the thangs

#### Example

```js
const moco = mocoQuery('MyTable').startKey()
```

## where

`mocoQuery.where()`
- returns a `mocoQuery` obj with internal state thsat has updated
- Chain All the thangs

#### Example

```js
const moco = mocoQuery('MyTable').where()
```



ascending: ()=>mocoQuery
    descending: ()=>mocoQuery
    consistentRead: (useConsistent:boolean)=>mocoQuery
    expressionAttributeValues: (input: validJs2DynamoDict)=>mocoQuery
    expressionAttributeNames: (input: {[key: string]: string })=>mocoQuery
    limit: (n:number)=>mocoQuery
    projectionExpression: (projectionExpr: string[])=>mocoQuery
    usingIndex: (index:string)=>mocoQuery
    returnConsumedCapacity: (input?: 'INDEXES' | 'TOTAL' | 'NONE')=>mocoQuery
    select: (input:'*'| 'COUNT'|  'ALL_PROJECTED_ATTRIBUTES' | string[] )=>mocoQuery
    startKey: (lastKeyEvaluated:Key)=>mocoQuery
    filterExpression: (filterExpr: string)=>mocoQuery
    filter: (_input: string | MocoPredicateClause  | ['AND' | 'OR', MocoPredicateClause] )=>mocoQuery
    where: (_input: string | MocoPredicateClause  | ['AND' | 'OR', MocoPredicateClause] )=>mocoQuery