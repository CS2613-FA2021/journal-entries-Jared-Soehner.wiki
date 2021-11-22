# **• Values, definitions, and expressions**  <br/>
## Racket is weird..... ideally you use (define _aName) when you want to use a variable
## however racket is also king of recursion where if you want to write a function the last value that is computed is the value that is returned.
## For example definitions/expressions:
## (define a 5) Will define a with the value 5
## (define result(iterate (rest lst))) was used in my question 3 to define results with the value returned from the iteration function

As for functions/methods you use (define (aName Ninputs.....) with the closing bracket being the end of this function
For example:
(define (entry-frames text) 
   (define in(string->number(list-ref (se-path*/list '(entry #:in) text) 0)))
   (define out (string->number(list-ref (se-path*/list '(entry #:out)  text) 0)))
   (+(- out in) 1))

the function is called "entry-frames" that takes in a an input denoted text 

# **• Anonymous functions and Lambda** <br/>
     Can ask for a users imut by first off define prompt as such:
          const prompt = require('prompt-sync')()
     Then within your code wherever you wish to have user input simple take the prompt for example:
          movie[i] = prompt("Enter In A Movie: ");
    
     As for if you want to take information from a site you first off need access such as from an API, then with that access you can generate a request 
     using Axios within a promise lambda function 
            axios.request(value.getMovieFinder(movie[i])).then(function (dataMovies) {

# **• Pairs** <br/>
     Exactly the same as java for example take this for statement the only thing that is is different is variables initiation
        for (let k = 0; k < actors.length; k++) {

# **• Lists** <br/>
     For this module anonymous functions were used within the asynchronous function as an "arrow function" while for other languages it's called a lambda 
     function. It ultimately acts as an anonymous shorthand return further simplifying code. 

# **• Looping** <br/>
      Keys are very important to javascript since it's how most data is stored to isolate the data in a key simple take the data and take the list of the 
      key to get the values within. The example below takes the returned promise from the API data site, and factors the results to the data within 
      results, the first element then the data in id. Which is very useful in allowing you to extrapolate big data.
          dataMovies.data['results'][0]['id']
    
# **• Recursion** <br/>
    For object-oriented programming within JavaScript. It is simply done by defining the objects the parent class will be calling at the start and the 
    class that is the object just has to write the class as a module exporter which is shown in the below two examples: This is a class called BigDog 
    which is a child class to the dog, however, this class is also called in the main class. So as you can see it calls in the parent class it extends 
    upon so that it can be called with a reference. Then by being a module export it can be used by other classes. Such as the main class will define the 
    constant BigDog allowing it to be used. 
      Example:      
        const Dog = require("./Dog") 
        module.exports = class BigDog extends Dog{ 
     

# **• Packages** <br/>
      Make sure the following packages are installed:
      npm i --dev jest
      npm i -g jsonserver
      npm i axios
      Then create a test file that will use ideal inputs to determine if the resultant makes sense within the constraint**  <br/>
     JavaScript has a variety of syntax for instance:
          let - open-ended variables used to denote anything
          const - variables that cannot be changed or are dependent
          function  - used to define a function or method that can be called and executed 
          async function - used similar to a function but can be called in parallel and returns to the stack when finished

# **• Command Line Tools* <br/>
     Can ask for a users imut by first off define prompt as such:
          const prompt = require('prompt-sync')()
     Then within your code wherever you wish to have user input simple take the prompt for example:
          movie[i] = prompt("Enter In A Movie: ");
    
     As for if you want to take information from a site you first off need access such as from an API, then with that access you can generate a request 
     using Axios within a promise lambda function 
            axios.request(value.getMovieFinder(movie[i])).then(function (dataMovies) {

# **• XML Parsing** <br/>
     Exactly the same as java for example take this for statement the only thing that is is different is variables initiation
        for (let k = 0; k < actors.length; k++) {
