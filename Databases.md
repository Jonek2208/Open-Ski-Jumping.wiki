# Data types in game
Right now we have to store and handle two types of data: translations and information about competitions, jumpers, hills etc. Translations are rather simple, but they are important for UI/UX design. The second part is core of the game, becouse it will allow player to create custom tournaments of any type.
## Competition data
### Competitor
We use parameters that are usually shown along with official results

Parameters:
* Id
* First Name
* Last Name
* Date of Birth
* Country
* Gender

We have also visual data such as color of suit and skis etc.

### Team
Team contains 4 jumpers.

### Jump
We store only data about jump, i.e. we do not store any information about jumper and hill. 

Parameters:
* Distance
* Judges points:
  * A
  * B
  * C
  * D
  * E
* Gate position
* Average Wind
* Bib
* Total points
* Speed 

### Individual result
We need information about competitor and information about his/her jumps. 

Parameters
* Competitor data
* List of Jumps

### Competition
There are two main components of competition data: results and additional information about hill and rounds. If we have it all, then we can calculate distance/gate/wind points using hill info and jump info. 

Parameters:
* Competition info
* Hill info
* Rounds info:
  * start/end time
  * gate position at the begin
* List of results
## Translations

# Useful links
[FIS ski jumping xml template for competitions](ftp://ftp.fisski.ch/Software/XML/XMLdescription_JP.pdf)

[FIS competitors csv (from 2019-07-24)](ftp://ftp.fisski.ch/Software/Files/Competitors/Fiscompet_2019-07-24.zip)

