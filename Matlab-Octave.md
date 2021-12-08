# MatLab
![](https://www.nicepng.com/png/full/98-984896_science-flask-png-diagram-of-conical-flask.png) 
# **• Data Structure/Values, definitions, and expressions** 
      [ArrayReferences](https://www.mathworks.com/help/matlab/learn_matlab/matrices-and-arrays.html)
      Matlab is simplistic at defining values since it's a very high-level language.
      Regualar definition: 
            value = 5;             %defines interger
            value = 'string';      %defines string 
            value = [];            %defines Open ended ARRAY
            value = {};            %defines a Cell
            value = [2,3,4;4,3,2];  %defines a 3x2 array
            value = zeros(1,5);    % defines an array with 0 placeholders in each of the 5 prelocated addresses 
      Some Expressions: 
         value = [2,3,4;4,3,2];
         temp = value(:,2);          %displays all elements for the index at 2
         temp = max(value);         %gives the value of the max value in the array could do min also   
         [xTemp,yTemp] = (value ==min(value)); %gives the index of the min value in cordinates 
         temp = length(value)  %gives the length of the array
      Addition Notes:
          Arrays
            -One Of the Few Languages That Is Indexed At 1 Rather Than 0
            -Uses Circle Brackets Rather Then Square For Most Procedures
            -Ex. array = [1:10];
               array = array(:,5);
            -This Defines An Array From 1-10 Then Isolates The 5th Element Yielding 5
          Cell Arrays
            -Very Similar To Arrays Except It's Denoted By {} And Is Purely String Based     
            -Ex.  strings = strings([1,4]);   
            - Gives a 4x1 cell matrix with "" initalized at every instance
          Structure Changes
             -char(x) Changes The Value Of X To a String
             -str2double(x) Converts A String To A Double
             -str2int(x) converts a String To A Int
             -table2cell(x) Converts A Table To Cell
             -cell2mat() Converts A Cell To A Matrix
# **• Librarys** 
        [Fitting Library Reference ](https://www.mathworks.com/help/curvefit/fit.html)
        -Curve Fitting Toolbox - Allows you to take various x and y components and generate a line of best fit
        -Ex. fit(x,y,'poly1')
        ![](https://www.mathworks.com/help/examples/curvefit/win64/FitaQuadraticCurveExample_01.png)

# **• Under The Hood** <br/>
    [Supporting Help](https://www.mathworks.com/help/matlab/)
    Under The Hood, the user environment: Allows for use of the command window that can get executed as code one line at a time
    As for the directory: MATLAB runs with all files in the current directory available for use in the program. We can often make use of excel docs for 
    example without writing our entire directory path
    Vectorized Code: Operations on a vector that is done at the same time from a single statement
    Matrices: MATLAB is based on the premise of Matrix operations. Every variable in MATLAB is a multi-dimensional array. However, the term Matrix is 
    often used to describe a 2-d Array

# **• Syntax And Semantics** <br/>
    [Supporting Help](https://www.mathworks.com/help/matlab/)
    Variables do not have to be defined, the compiler will automatically interpret the variable. 
    Semicolons are not necessarily required in Matlab. 
    If there is no semi-colon at the end of the statement, Matlab will output the result.
    Comments are done by using "%".
    Loops: Very similar to python, requires an "end" to close off the condition.
           Ex. for allArrayElements = 1:length(arrayK)
                   dataInAsString =(strsplit(char(dataIn(arrayK(1,allArrayElements),:)),','));
                   strArray(allArrayElements) = char(dataInAsString(1,5));
               end
               This will loop for the length of the arrayK variable with allArrayElements being the loop counter until the max
               loop condition is met
                                 
    Arithmetic: Very similar to Python, but focused more on matrix operations 
            Example: A = [2 4 4];
                 sum(A) % output: 10;
            Ex.  array = (zeros(1,k))+ 1000;
                 This will define an array of 0's for dimensions dependant on k then it will add 1000 to each element of the 
                 pre-allocated array

    Functions: Done using the following syntax:function [y1,...,yN] = myfun(x1,...,xM)which creates function "myFun" that allows inputs x1-xM
              Ex.  function value = getEuclideanDistance(w2,x2,y2,z2,w1,x1,y1,z1)
                          value = sqrt(cal(w2,w1)+cal(y2,y1)+cal(x2,x1)+cal(z2,z1));
                   end
                  This gets called by getEuclideanDistance(w2,x2,y2,z2,w1,x1,y1,z1); with its the variables being the 
                  inputs then the value desired is calculated and as stated in the function line value is returned
                  very simple and easy and same as always put an end at the end.
 
    Conditionals: Very similar to python, where it is done via spaces or tabs. 
                  Requires an "end" to close off the condition.
 
    Printing: A bit different from normal languages
          Ex. disp("x"); 
              will display x
          Ex. X = sprintf('Curve %d Had The biggest Error with %4.2f',loop,matrix(loop,1));
              disp(X);
          Will display a bit more advanced string with multiple variables pretty much like a printf function in java.

# **• Supported Paradigms** <br/>
      While Matlab has a hefty price tag attached to it offers many amazing tools and packages that take care of practically any application 
      required. Nevertheless with these many packages pre-loaded this takes up a lot of memory space and power leading it to not be the most
      portable with respect to lower-level hardware
