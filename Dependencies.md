A secondary goal of this development is to extract reusable components. 
Those will commonly be developed within this repository and pulled out into another repository when identified as a potential standalone component.

Actually, there are already some of those. 

Here's the hierarchy matrix: 

```
   -----------
   | Mamumau | _
   -----------|\
       /|\      \
   -----------   \
   |Webserver| <--\
   -----------     \
       /|\          \
   -----------      -----------
   | Logger  |<-----| Config  |
   -----------      -----------
```
So that means, there are 3 configs, 1 webserver and 1 logger. 
The webserver will expose the logger to the Maumau consumer (the loggers config file will be within maumau, anyway).