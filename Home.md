- **Dynamoco** is a small wrapper around most methods of DynamoDB. It adds some convention and reduces the boilerplate that even the minimal JS type-system can get rid of. (Spoiler Alert: all of it)

- **Mocoquery** is a query builder, that always makes valid queries. Every method of a the `mocoquery` returns a new `mocoquery` with a different internal state. The last thing you do, after composing your query, is call `.extract` (similar to fold in functional programming world) and it will pull out the state of the query builder. 

- [Documentation](https://github.com/federalies/dynamoco/wiki/Documentation)

## Winter Is Coming???
Really?? 

Q: Why would some meme laden Game of Thrones Phrase be out in such prominent display?

A: It serves as my (and possibly your) daily reminder that if you do not own/house your data then you remain gravelling at the feet of your overlords. There will be a day when you are at odds with your overlord, and on that day it will be too late. The best time to prepare was two years ago, the next best time is today. The Coming Digital Winter will be cold. 

## What's with the name?

MoCo is short for `modus components` an upcoming lib from the `Federalies`. 
Which if you are a geek too - you will see it as a play on words from `Modus Ponens` which is a logic rule, and is also wildly fun to say.

## For Extra Credit

If you want a mind bender - think hard core functional programming and you `.fold()` to get your final result.
