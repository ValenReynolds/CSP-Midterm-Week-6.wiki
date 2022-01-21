Welcome to the CSP-Midterm-Week-6 wiki!

# Code Sequence, Procedures/Functions, Procedural Abstraction

## Code Sequence
A set of computer instructions that are executed in a logical order.
Depending on the language, code sequences are either interpreted or compiled then executed.
Compiled lines of code are expected to run faster than interpreted languages.
Interpreted languages like Python and Javascript are converted to byte code before being executed.


## Procedures
In object-oriented languages like C++ these are called methods.
In functional programming languages, they are often called functions.
A good procedure is used to perform a single behavior that makes code easier to understand, test, and maintain
While not desirable, a procedure can be used to run any code sequence of lengthy and unrelated steps

***
Example where same procedure is called with another procedure passed as a variable argument
depending on whether we use the any match or all match algorithm

```
    sortBestBeaches(anyBeachCriteriaCanMatch, 'surf', 'bonfires')
    sortBestBeaches(allBeachCriteriaMustMatch, 'surf', 'bonfires')

```



## Procedural Abstraction
Creating logical abstractions in code can enable greater re-use of the individual method behaviors.
Procedural abstractions may take a variable number of arguments, as I did in my Favorite Beach example below.
Procedural abstraction may also include abstracting the procedure itself, which I also used in my second example
from my assignment below where I abstract the search method.

***
Example of sort that takes variable arguments
```
def sortBestBeaches(match, *argv):
    best_beaches = []
    print("\nBeach Criteria", argv)
    sorted_beach_spots = sorted(local_beach_features, key=attrgetter(*argv), reverse=True)
    k = 0
    while k < len(sorted_beach_spots):
        bestspot = sorted_beach_spots[k]
        k = k + 1
        if (match(bestspot, *argv) == True):
            best_beaches.append(bestspot.__getattribute__("beach"))
            print("\r", bestspot)
    return best_beaches
```
