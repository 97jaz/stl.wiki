2015-09-26T10:11:XX-05:00 [America/Chicago]

- People thing PL theory is difficult, but it's your fuzzy friend
- How do you integrate a DSL with a host language?
  * quotation (McCarthy)
  * normalization (Gentzen)
- A functional language is a DSL for implementing other DSLs

- Particular example: integrating SQL into F#
1. View the DB as data (row => record)
2. query => function on the data

- Problem: inefficient in space and time
- So, quote the expression and run it.
  * Running the expression can convert it to SQL and execute the code on a DB server
- `run` generates one query if:
  * the answer type is flat
  * the query uses permitted operations
  * the query only refers to one DB

- Abstraction: quote a function, which we can turn into a parameterized SQL query
- Higher order functions (straightforward)

- closed (no free variables) quotation vs. open
- Wadler makes a distinction between a QDSL (closed quotation) and EDSL (open)

- Gentzen: the normalization of our DSL has to work, despite the fact that we're starting with things that don't exist in the target language (viz. functions), because of the subformula principle. As long as these features don't appear in the free variables or the result, we're guaranteed to be able to eliminate all of the functions.
