# **• Expressions, Statements, Variables**  <br/>
     JavaScript has a variety of syntax for instance:
          let - open-ended variables used to denote anything
          const - variables that cannot be changed or are dependent
          function  - used to define a function or method that can be called and executed 
          async function - used similar to a function but can be called in parallel and returns to the stack when finished

# **• File I/O** <br/>
     Can ask for a users imut by first off define prompt as such:
          const prompt = require('prompt-sync')()
     Then within your code wherever you wish to have user input simple take the prompt for example:
          movie[i] = prompt("Enter In A Movie: ");
    
     As for if you want to take information from a site you first off need access such as from an API, then with that access you can generate a request 
     using Axios within a promise lambda function 
            axios.request(value.getMovieFinder(movie[i])).then(function (dataMovies) {

# **• Looping** <br/>
     Exactly the same as java for example take this for statement the only thing that is is different is variables initiation
        for (let k = 0; k < actors.length; k++) {

# **• Anonymous Functions** <br/>
     For this module anonymous functions were used within the asynchronous function as an "arrow function" while for other languages it's called a lambda 
     function. It ultimately acts as an anonymous shorthand return further simplifying code. 

# **• Lists, Dictionaries, Tuples** <br/>
      Keys are very important to javascript since it's how most data is stored to isolate the data in a key simple take the data and take the list of the 
      key to get the values within. The example below takes the returned promise from the API data site, and factors the results to the data within 
      results, the first element then the data in id. Which is very useful in allowing you to extrapolate big data.
          dataMovies.data['results'][0]['id']
    
# **• Object Oriented Programming/Modules** <br/>
    For object-oriented programming within JavaScript. It is simply done by defining the objects the parent class will be calling at the start and the 
    class that is the object just has to write the class as a module exporter which is shown in the below two examples: This is a class called BigDog 
    which is a child class to the dog, however, this class is also called in the main class. So as you can see it calls in the parent class it extends 
    upon so that it can be called with a reference. Then by being a module export it can be used by other classes. Such as the main class will define the 
    constant BigDog allowing it to be used. 
      Example:      
        const Dog = require("./Dog") 
        module.exports = class BigDog extends Dog{ 
     

# **• Unit Testing with jest** <br/>
      Make sure the following packages are installed:
      npm i --dev jest
      npm i -g jsonserver
      npm i axios
      Then create a test file that will use ideal inputs to determine if the resultant makes sense within the constraint
      