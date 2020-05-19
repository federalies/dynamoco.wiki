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


## Overview

Each Method adds information to an internal state that is managed for you. There is no way to remove. Only to start over an add. If you call conflicting methods, there are no errors, it is a simple last method called wins.

This is usually poor design decision, however the goal of this is to add visual guiderails to the query anyway on how you might build a out a query.

you can stack filters (or predicates). To do so, the syntax permits you to omit the linking word.
However, to add a second clause, you would need to include your link type for that new new clause/predicate. Or else it will start over assuming the second one is intending to overwrite the first.

A Typical Query might look like this

```js
const queryParam = mocoQuery('myTable')
                             .select('*')
                             .limit(1000)
                             .where(['Year', 'BETWEEN', [1999,2019]])
                             .where(['AND',['Author', 'begins_with','Eric'])
                             .filter(['Stars', '>=', 4])
                             .filter(['AND',['Comments', '>',0])
                             .extract()
```
Each method organizes changes to the internal state so that if you break the chained methods at any point, you still have valid, albeit different, queryParam ready to go into a `dynamo.query()` call

Somethings worth calling out.

- Always call extract() to get the "internal data" out so you can use it
- once you call extract you can not chain any more changes, but you can use it as a starting point for a another moocQuery. _See Advanced Usages_


## Importing 

```js
// after 
// npm i dynamoco -S
import { mocoQuery } from 'dynamoco'      // ES Modules
const { mocoQuery } = require('dynamoco') // CJS
```

## Constructor

`mocoQuery(table:string, startingState?: {})` 
- returns a `mocoQuery` object with methods to change the resulting queryParam 
- it will remember the table to query

####cExample

```js
const moco = mocoQuery('myTable')
```

## ascending

`mocoQuery.ascending()` 
- returns a `mocoQuery` object with internal state changed to give results in ascending order based on a Range Key
- Everything is chainable

#### Example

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

#### Example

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

#### Example

```js
const moco1 = mocoQuery('myTable')
const moco2 = moco1.descending()
//or for example:
const moco3 = mocoQuery('myTable').select('*').consistentRead(false).descending()
```

## expressionAttributeValues

`mocoQuery.expressionAttributeValues: (input: {[Attribute: string]: validJsDynamoTypes}) => mocoQuery` 

- When you use a `.filter()` or `.where()` methods, you indirectly fill out the the expressionAttributeValues - which holds a dictionary of `{[placeholder : string] : {'type': value}}` for example `{':attr1':{'S':'myStringFilterValue'}}`
- since a few methods ( liek the `.where()` method) allow you to "take off the training wheels", this methof allows you coordinate needed changes in a continued DIY manner.
- this method is not usually called unless you chose to take off the guide rails.
- input is a normal JS object - the method handles all the type annotations for you based on the input - key:value. where the key is left alone and the value type drives a type prefix.
- returns a `mocoQuery` object with internal state changed
- Still chainable

#### Example

```js
const moco1 = mocoQuery('myTable')
const moco2 = moco1.expressionAttributeValues({myValueToBeRefd: 'The Incredible String'})
//or 
const moco3 = mocoQuery('myTable').expressionAttributeValues({placeholder1: 1000.0})
```

## expressionAttributeNames

`mocoQuery.expressionAttributeNames: (input: {[key: string]: string }) => mocoQuery`

- When you are filtering out data via KeySchema/Index/ or with the post-filtering, a string expression is submitted to Dyanmo behind the scenes, but there are a plethora of reserved words. So if you have a data field called 'Year', 'Date', 'Url', 'Uuid' etc, you will need to remember to substitue the reserved word for a placeholder string and put the Attrinute name in the ExpressionAttrinbuteNames dict.
- Lucky for you this behavior is automatic if you just use the regular filter and where methods.
- Not usually called directly
- input a normal JS 
- returns a `mocoQuery` obj with internal state thsat has updated
- Still a Monad. If that does not mean anything to you. Don't worry, just keep chaining more methods.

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