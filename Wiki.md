- **Dynamoco** is a small wrapper around most methods of DynamoDB. It adds some convention and reduce boilerplate stuff that even the minimal JS type system can get ride of.

- **MocoQuery** is a query builder. Every method of a the mocoquery returns a new mocoquery with different internal state. The last thing you do when you have configured your query, you can call `.extract` (similar to fold) and it will pull out the state of the query builder. If you want a mind bender - think hardcord functional programming and you `.fold()` to get your final result.
- [Documentation](https://github.com/federalies/dynamoco/wiki/Documentation)

## What's with the name?
MoCo is short for `modus components` an upcoming lib from the Federalies.
Which if you are a geek too - you will see it as a play on words from `Modus Ponens` which is a logic rule, and wildly fun to say.