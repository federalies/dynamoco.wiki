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

`mocoQuery` is a funciton that, first, takes a table name string, and then it almost always returns a new mocoQuery object that allows users to chain together multiple method calls - in a fluent style API expression. 

Each method called, adds information to an internal state that is managed for the user, until the time of `.extract()` (The only method that does not return a `mocoQuery`). Most methods only add to the state, and there is no way to remove a specific change set. However, you can clear out parts of the internal state and build it up again. 

The goal of `mocoQuery` is to guide the calls of the user to easily compose an always valid `QueryRequestInput` object. Using the fluent API, users can hopefully manage the internal state, in concrete, sensible steps, method by method, as opposed to composing a JSON object that has plenty of invalid states.

As an example of invalid state, users can query Dynamo DB, return keys in ascending or descending order. And hopefully, obviously, not both at the same time. This example leads us to some principles of how mocoQuery works.

If you call conflicting methods, there are no errors, it is a simple "last method called wins". And as a rule, `mocoQuery` attempts to always add in new information to the internal state. However, there are some methods that just assume you know what you are doing. As another rule of thumb, long method names (corresponding to direct to `DynamoQueryRequestInput` key) are the methods that clear out state allowing you to start again.

`mocoQuery` does not return Error, but incorporates new information as its given (using the "last method wins" philosophy). This can often be a poor design decision, however the goal of this project is simplicity, and to add developer experience guide rails when composing query objects, all for the end goal of making invalid queries impossible.

You can stack filters (or predicates), using linking words like 'OR' + 'AND'.  And of course can be omitted for the initial clause.

As a reminder not giving a linking word, assumes the input is an intial input - which is akin to forgetting whatever was already in the internal state, in order to start anew. 

Regarding filter and where clauses, to add a second clause, you would include a link type for that new clause/predicate, and follow the similiar pattern. 

Again for `.filter()` & `.where()`, failing to give a linking word assumes you want to overwrite any prior data.

As an example, a typical query might look like this:

```js
const queryParam = mocoQuery('myTable')
                             .select('*')
                             .where(['Year', 'BETWEEN', [1999,2019]])
                             .where(['AND',['Author', 'begins_with','Eric'])
                             .filter(['Stars', '>=', 4])
                             .filter(['AND',['Comments', '>',0])
                             .limit(1000)
                             .extract()
const d = new Dynamo({credentials})
const queryResultsPromise = d.query(queryParam).promise()
```

Each method organizes changes to the internal state so that if you break the chained methods at any point, you still have valid, albeit different, queryParam ready to go into a `dynamo.query()` call

Some things worth calling out.

- Always call `extract()` to get the "internal data" out so you can use it
- Once you call extract you can not chain any more changes, but you can use it as a starting point for a another moocQuery. _See [Advanced Usages](#AdvancedUsage)_
- `Where` and `Filter` do nearly the same thing. But they do so in vastly different ways.
- When possible prefer `.where()` since it is much faster. 
- `.where()` leverages how the entries in the table are organized, and it can go right to a starting point of the data you ask for - and only pull the entries needed - but it can only do that for the Attributes that define your table.
- Filter on the other hand does not care about your table structure it is a simple `pass` or `eject` filter. But it has to look at much more data to give results - in a worst case, all the data in the table.
- You can and should use `.where()` and `.filter()` together. a `.where()` query gets you close, and then `.filter()` gets you all the way.
- **WARNING:** since MocoQuery does not retrn Errors - mocoQuery users must remember which Attributes go in the `.filter()` vs the `.where()` methods. Luckily, once a Table is setup, it's usually pretty easy to remember.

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

#### Example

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
- since a few methods ( like the `.where()` method) allow you to "take off the training wheels", this method allows you coordinate needed changes in a continued DIY manner.
- this method is not usually called unless you chose to take off the guide rails.
- There is not currently a way to clear out this element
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

- When you are filtering out data via KeySchema/Index/ or with the post-filtering, a string expression is submitted to Dyanmo behind the scenes, but there are a plethora of reserved words (573 exactly). 
So if you have a data field called 'Year', 'Date', 'Url', 'Uuid' etc, you will need to remember to substitute the reserved word for a placeholder string and put the Attribute name in the ExpressionAttrinbuteNames dict.
- Lucky for you this behaviour is automatic if you just use the regular filter and where methods.
- Not usually called directly
- input a normal JS object string mapping to string {string : string}
- There is not currently a way to clear out this element
- the key for the values should be prefixed with a `#` for a name placeholder
- returns a `mocoQuery` obj with internal state ready to be extracted
- Still a Monad. If that does not mean anything to you. Don't worry, just keep chaining more methods.

#### Example

```js
const moco = mocoQuery('MyTable').expressionAttributeNames({'#Dt:'Date'})
```

## extract

`mocoQuery.extract() => QueryRequestInputObject`
- DOES NOT return a `mocoQuery` obj 
- returns an object ready to plop into the `.query()` method
- CUT THOSE CHAINS LOOSE - you are free!

#### Example

```js
const queryParam = mocoQuery('myTable')
                             .select('*')
                             .where(['Year', 'BETWEEN', [1999,2019]])
                             .where(['AND',['Author', 'begins_with','Eric'])
                             .filter(['Stars', '>=', 4])
                             .filter(['AND',['Comments', '>',0])
                             .limit(1000)
                             .extract()
```

## filterExpression

`mocoQuery.filterExpression: (filterExpr: string) => mocoQuery`

- This is a DIY method, by calling this method the user is opting out of guardrails.
- Input a string
- Recommended For Advanced Usage
- This method will clear out any state replacing it with what ever you give the method.
- Returns a `mocoQuery` obj where the string input is added to any existing internal state (with a space first)
- Still in the Chain Gang

#### Example

```js
const moco = mocoQuery('MyTable').filterExpression('MyAttribute > :attr AND OtherAttr <= :other')
```

## filter

- `mocoQuery.filter: ( input: string ) => mocoQuery`
- `mocoQuery.filter: ( input: [Attr:string, oper:string, Val:js | [loVal:js,hiVal:js] as MocoPredicateClause ] ) => mocoQuery`
- `mocoQuery.filter: ( ['AND' | 'OR', MocoPredicateClause] ) => mocoQuery`

With the same function signature as the speedier `.where()` method, the filter is a similar type of function that can exclude data based on the criteria you give it. But Filter is the ultimate utility function to help you get to just the data you want. Filter is a post-processing function, meaning that Dynamo applies filter criteria first to reduce the potential dataset size, and then applies to the filter method criteria to get just the data you want.

- input (3 modes) 
   - a BYO Context string (more on that in a second) 
   - an array with [ AtrinbuteNameString, OperationTypeString, and a JS value ,or JS Value Tuple (for the BETWEEN) operator - let's call this whole 3 arg array - a `MocoPredicateClause`
   - an array with 2 args, 1: a linkerWordString, 2: MocoPredicateClause
- If you use the "no guard", "BYOC" string, then "bring your own context" means that you will need to coordinate your filter expression with - type-annotate attribute values, inlcude your own linker WORD if needed, and stay away from the reserved words.
- returns mocoQuery
- The Chain is unbroken

#### Example

```js
const moco = mocoQuery('MyTable')
                      .filter(['Year','>',1999])
                      .filter(['AND',['Month','>',12]])
                      .filter(['AND', ['Day','>',25]])
```

## limit

`mocoQuery.limit: (n:number) => mocoQuery`

- returns a `mocoQuery` obj with internal state that will stop the results set at a size of `n`
- You are still, still, able to connect more chains

#### Example

```js
const moco = mocoQuery('MyTable').limit()
```

## projectionExpression

`mocoQuery.projectionExpression: (projectionExpr: string[])=>mocoQuery`
- Allows you to set Attribute Names that you want coming back in the response.
- Keep in mind that a dot notation is used like `Attr1.attrA` in order to grab nested attributes.
- Returns a `mocoQuery` obj with internal state ready to be extracted
- Chain Chain Chain of hopefully not fools - its just a Monad - said Aretha (almost)

#### Example

```js
const queryParam = mocoQuery('myTable')
                             .projectionExpression('Attr1','Attr2.subGroup1','Attr3')
                             .where(['Year', 'BETWEEN', [1999,2019]])
                             .where(['AND',['Author', 'begins_with','Eric'])
                             .extract()

```

## usingIndex

`mocoQuery.usingIndex: (index:string) => mocoQuery`

- Sometimes you might need to use a Global Secondary Index or a Local Secondary Index
- If you know the name of the index then provide it to this methiod
- Returns a `mocoQuery` obj with internal state ready to be extracted
- Since we are still in getting back a `mocoQuery`, we are still chainable.

#### Example

```js
const moco = mocoQuery('MyTable').usingIndex('url').where(['uri','=','/'])
```

## returnConsumedCapacity

`mocoQuery.returnConsumedCapacity: (input: 'INDEXES' | 'TOTAL' | 'NONE') => mocoQuery`

- Depending on how you might have setup your Dynamo Table, you might have run into through put issues. (AKA. You asked for a query to scan your whole table) - or maybe you have just asked easy questions, but a lot of them all very recently, you may be coming into rate limiting based on how you setup the table - with providsioned throughput etc.
- This method sets the query to ask for information (or not if using 'NONE') on how much the request used up of your provisioned capacity.
- Returns a `mocoQuery` obj with internal state ready to be extracted
- Keep On Chaining

#### Example

```js
const moco = mocoQuery('MyTable').returnConsumedCapacity('TOTAL')
```

## select

`mocoQuery.select()`
- Dynamo Does not have a Select clause like SQL - but in the same spirit as SQL sometimes you want everything back, sometimes know what you want, sometimes you want a `COUNT` 
- This method brings some SQL familiarity to Dynamo for this part.
- If list the Attributes you want, it will go ahead and fill those in with the projectionExpression - that happens automatic.
- Returns a `mocoQuery` obj with internal state ready to be extracted
- Chain All the thangs

#### Example

```js
const moco = mocoQuery('MyTable').select()
```

## startKey

`mocoQuery.startKey: (lastKeyEvaluated:Key) => mocoQuery`
- Say you choose to limit some potentially giant response, you limit it to 100, the response will include a key of  `LastKeyEvaluated` and that is a Key that you can plugin here to page through results.
- internally there is only room for one StartKey so if you call it again it will replace the old value withe new one coming in.
- returns a `mocoQuery` obj with internal state ready to be extracted
- A chain of monads is never broken, unless of course you fold or extract.

#### Example

```js
const qparam = mocoQuery('MyTable')
                        .limit(100)
                        .filterExpression('someCrazyAttr <= :val')
const resPage1 = await db.query(qparam.extract())
const resPage2 = await db.query(qparam.startKey(resPage1.LastKeyEvaluated).extract())
const resPage3 = await db.query(qparam.startKey(resPage2.LastKeyEvaluated).extract())
```

## where

- `mocoQuery.where: ( input: string ) => mocoQuery`
- `mocoQuery.where: ( input: [Attr:string, oper:string, Val:js | [loVal:js,hiVal:js] as MocoPredicateClause ] ) => mocoQuery`
- `mocoQuery.where: ( ['AND' | 'OR', MocoPredicateClause] ) => mocoQuery`

This is the heart of getting some data back quickly. Again drawing inspiration on SQL syntax, a where clause is more of a synthesized concept for Dynamo - as it does not have a regular `where` clause.

If you can filter your data to just a set of keys that are close to what you want, then you can use filter to whittle it down to the exact match.

Filter works on you Tables Keys that are setup when you create the table.
You have to create a table with a PK (partition key - not Primary Key in case you were thinking that - explanation to follow), just think of a regular JS object - it has a key for every value.

You can optionally create a table with a PK + SK or Sort Key. When you are creating the table these are often called the HASH key(PK) and RANGE key (SK).

You can filter on just the hash, leaving off the range, and then use filter to whittle it down.

- returns a `mocoQuery` obj with internal state ready to be extracted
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