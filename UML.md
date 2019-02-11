* A package and a (verbose) class diagram of the application can be found in the .uml folder
* They were generated using `pyreverse` (part of `pylint`): `pyreverse -ASmy -k -o png -p languaid .`

### class diagramm ###
![](https://github.com/lfko/languaid/blob/master/.uml/classes_languaid.png)

### package diagram ###
![](https://github.com/lfko/languaid/blob/master/.uml/packages_languaid.png)

### use case diagram ###
![](https://github.com/lfko/languaid/blob/master/.uml/use_cases_diagram.png)
The basic use cases of the application:
* Check Noun: Check, whether a given noun is valid respectively segment it's parts
* Check Verb: Same for the verbs
* Deconstruct: used by Check Verb/Noun
* Translation: self-explainatory
* Construct Verb: Conjugate a verb with given parameters (e.g. 3rd person singular past)
* Construct Noun: Decline a noun with given parameters (e.g. plural or 1st person possession)