This is where you learn to be super pessimistic. You can't trust ANYTHING in software.

The patterns in this library will help to provide infrastructure for making secure and robust applications. The lessons in this repository are based on the following sources:

Secure Coding Patterns by Andreas Halberg at GOTOCON 2016 https://www.youtube.com/watch?v=oqd9bxy5Hvc

When designing and implementing an application that interacts with any outside system, you make the following assumptions
* Cannot trust the user
* Cannot trust the request data
* Cannot trust the 3rd party services
* Cannot trust the database

So how do you use data that you cannot trust? Validation!

Validation is your tool to make sure that you are working with data that you can trust.

Validation types:
* domain validation (cannot transfer "a" dollars)
* canonicalization and/or normalization (access control)
* sanitization (cleaning up data or unknown data, such as log injection)
* ALWAYS prefer whitelisting over blacklisting (you can never know all the things that are not valid)
* Validation allows you to catch bugs early.

Implementing validation:
* What is the minimum acceptable range for a variable? Use those values. Even if you think that you might need to expand eventually, choose the most restrictive options now and handle expansion later if required.

Domain Driven Security
* Simple and profound pattern that helps to establish a trust barrier by nature of the domain.
* Should validate even from "internal sources", such as databases.
* Primitive types and data structures are not trusted, by default.
* Instead of using primitive types, create classes that represent their business context and use the context to apply validation to the values they store. Doing so means that they become domain objects which have built in validation. These objects should be immutable, so that once they are validated and constructed, they cannot be changed into an invalid state.