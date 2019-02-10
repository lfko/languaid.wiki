_Some remarks on clean coding and the exemplary use of functional programming!_

### Clean coding ###
1. clear defined functions logic per function (isolation and separation of concerns)
2. avoid code repetition (DRY-principle)
3. comments in the code and on the function definitions
4. naming principles
5. generalization, where applicable
6. use pattern, if possible
(these are just some principles; there are many more, which should be considered :-) )

Since I have a somewhat solid Java background, I tried to implement the application in a more object-oriented manner (which is per se not forbidden in python). Therefore most of the logic is encapsulated in classes (e.g. Noun or Verb). Besides that every class/module encapsulates a specific functionality (-> separation of concerns), as well as the functions itself.
Futhermore comments are used in critical parts to explain them and variables are named with reasoning. Modules are stored in separate packages, with self-speaking names. So a new programmer could identify more easily which package contains what. GUI code and business logic was stratified, using a GuiController as a second layer.  
The code for deconstructing a word ('Lemmatisierung') is implemented in a more general fashio, so it is used for nouns and verbs respectively, to avoid code repetition.

https://clean-code-developer.de/die-tugenden/

### Functional programming ###
https://github.com/lfko/haskell/blob/master/hello-haskell.hs -> _ For some simple hacks made in Haskell. I'm quite hooked with this functional programming language and I hope to somewhat master it sometime_