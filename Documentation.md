##  Introduction

### Helpful Concepts for Dynamo

- DynamoDB from AWS is a managed service.
- Local Development via Docker or Java Jar
- When Creating a Table you only setup the table to know about required keys. The ones mentioned in the KeySchema or in an index.
- Dynamo accepts connections from all kinds of programming languages. As such, it requires an element to have a type annotation with it - using one of the ENUM values for types. 

## Module: Dynamoco 

- [Guide](#guide)
- [Dynamoco's small but useful goal](#goals)
- [API Reference](#api-ref)

### Guide

Dynamoco is for JS/TS users who:

- Want to use Promises
- Want to a simple experience moving data in and out of AWS-DyamoDB
- Some of the simplicity comes from a unified interface, and some of it comes from MocoQuery

### Goals

Dynamoco aims to wrap the regular DynamoDB connection and provide an easy button for getting data into and out of DynamoDB

### API Ref

See the detailed page on for [API Documentation](https://github.com/federalies/dynamoco/wiki/Dynamoco-API)

## Module: Mocoquery 

- [Guide](#guide-1)
- [MocoQuery's small but useful goal](#goals-1)
- [API Reference](#api-ref-1)

### Guide

If you study the `Query Request Input Parameter` for the standard sdk, there are many things you can configure and sometimes they are in conflict, or have to have multiple coordinated changes at once.

The best example of this is a key condition expression.

`mocoQuery` also does not intend to support all of the legacy attributes for scanning, and querying. Just the current expression statements.

### Goals

In the spirit of a delightful [talk by Richard Feldman about making impossible cases impossible](https://www.youtube.com/watch?v=IcgmSRJHu_8) - we are trying to make the necessary state changes based on inputs from a user.

- Do not make invalid queryParams
- Expose some types of changes to the state that use user can do via method calls.

### API Ref

See the detailed page on for [API Documentation](https://github.com/federalies/dynamoco/wiki/Mocoquery-API)