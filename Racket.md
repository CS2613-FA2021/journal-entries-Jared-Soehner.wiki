# Racket Avoid At All Costs.... Terrible Language 
![](https://upload.wikimedia.org/wikipedia/commons/d/db/Tennis_racket.svg) 
# **• Values, definitions, and expressions** 
      Racket is weird..... ideally you use (define _aName) when you want to use a variable
      however, racket is also king of recursion where if you want to write a function the last value that is computed is the value that is 
      returned.
      For example definitions/expressions:
         (define a 5) Will define a with the value 5
         (define result(iterate (rest lst))) was used in my question 3 to define results with the value returned from the iteration function

    As for functions/methods you use (define (aName Ninputs.....) with the closing bracket being the end of this function
    For example:
       (define (entry-frames text) 
          (define in(string->number(list-ref (se-path*/list '(entry #:in) text) 0)))
          (define out (string->number(list-ref (se-path*/list '(entry #:out)  text) 0)))
          (+(- out in) 1))

    the function is called "entry-frames" that takes in an input denoted text 

# **• Pairs/Lists** <br/>
    For finding if something is a pair or of simpler conditions simple ask the question
    Ex  (define return (if(void? result)0 result))
     notice how for this example the void? is looking at results if results is indeed a <#void> it will return true else false or in racket #t or #f. 
    Which respectfully if true will take the first option (the 0) if false will use the second one which is the result itself.
    There are many other instances you can use simply by googling the pair you want to compare it will send you to the racket documentation 
    the site which shows many instances of comparing pairs.

# **• Looping/Recursion** <br/>
    For this particular assignment, I didn't really use any looping since it's way easier to just use recursion however you could of easily 
    used looping by using lambda function nevertheless I didn't use them to complete any part of this assignment.
    So an example of recursion was used for Q3.
    (define (count-frames xexpr)
      (define 1st(se-path*/list '(playlist) xexpr))
      (iterate 1st))
   Also you can use For Loops example:
     (for ([i '(1 2 3)]) 
     (print I) )
     -> 123


    (define (iterate lst)
         (unless (empty? lst)
           (define thisIteration (entry-frames (first lst)))
           (define result(iterate (rest lst)))
           (define return (if(void? result)0 result))
           (+ thisIteration return)))
  
    So this function will take in a list to which it will be narrowed to the keys denoted '(playlist) to which it will then get sent to the recursive 
    function which will iterate each row until there are no rows left. Then it will ultimately return when empty is hit which will ultimately cause a all 
    the 
    instances of recursion to return producing the total sum. Again it is also important to note that the racket will return the last value computed 
    within the function!!

# **• Packages** <br/>
    For packages, not that much was done corresponding to the assignment. Nevertheless, if you want to download packages simply navigate to 
    files-package manager then within the package manager you will have many different options to download said package. If a refresher is 
    needed can easily google how to download
    

# **• XML Parsing** <br/>
    For XML you will need the following packages 
    (require xml)
    (require xml/path) 
   
    Loads the data and converts it to an X-expr
    (define (load-xexpr path)
     (define cleaner (eliminate-whitespace '(property) not))
     (xml->xexpr (cleaner (document-element (read-xml/document (open-input-file path))))))

# **• Under The Hood** <br/>
    Racket is a compiled language, it is a part of the Lisp family and is derivative of Scheme. Racket has built-in functionality just like other 
    functional/non-function languages
  
    Programmer defined Modules:
    Functions and modules are available to the programmer to increase the complexity of the program without attempting every task or function from 
    scratch
   
    Dev Environment:
    For this block we used Dr. Racket as our dev environment- The user has the option to increase or decrease the memory being used

# **• Syntax And Semantics** <br/>
    Most importantly, racket uses prefix notation 
    and requires encapsulation by brackets
    Example: (+ 3 5)

    ; is used for short comments
    |# text #| is used for long comments

    Racket programs can be run from the 
    command line, or from the DrRacket GU
