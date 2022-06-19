Welcome to the assessment_three_sdv503_2022-NewFacesV2 wiki!

# Project Requirements

SDV503 Assessment 3 required me to create a C# program that can take 2 inputs that are numbers, and then select a math operator to perform a function with the two numbers.

Variables### 

The program will require only 2 variables,  num1,  and num2. These values will have to be set to 0 at the start of the program.

Operators### 

The assessment required me to perform 6 math operators, those operator are as followed;

Addition +
Subtraction -
Multiplication *
Division /
Remainder %
To the power ^

Input### 

The application will need to take input from the user for the numbers entered and also for the operator.

This will require the use of Convert.ToDouble(Console.Readline()) to take input for the numbers. It will only accept numbers including decimals.

Performing operators### 

The application will need to give the user a list of options, with a single letter representing the operator, a (addition) s (subtraction) m (multiplication) d (division) r (remainder) p (power).

A switch will be required to perform a different function for each case, including a default case for any input other than the letters provided as options.

For performing the math inside the switch cases, we can use the standard operators (+, -, /, *, % ) for every case, except for the to the power case.
For this case we will need to use Math.Pow, followed by the two numbers seperated by a comma, inside of brackets (3,4)

The switch will also need to include different foreground and background colours in each case, the colours will need to make sure the text is still readable, so I will use black and white text to ensure readability.



