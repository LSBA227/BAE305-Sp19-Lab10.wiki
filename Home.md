# Lab 10 - Android Lab
# By: Lukas Banhidy and AJ Smith
# Summary

The goal of this lab was to design an app for an Android device. Our app was an Ohm's Law calculator that would solve for the missing variable when two were given. This type of app is designed for younger children or student just beginning to learn electronics in order to help them learn how to use Ohm's Law as well as solving for the missing variable in their work.. It can also be used by engineers doing work in electronics and forget Ohm's Law or don't have a calculator with them. 

# Materials

The materials used for this lab was the App Inventor software to design the app and a LG K7 phone to test our app.

# Assembly Procedure

Assembly for this lab involved building the program. For the layout (user interface), a text box and two labels were added for each variable as well as button so that the user could run the program. The labels, text boxes, and button were all edited to make it simple to understand and use.

For the blocks side where the code was created, we had to use a "" in order for it to run through each scenario so it could solve for the missing value. A multiplication or division block was incorporated into each "then" statement so the calculation could be performed and printed into the blank text box, which was the value it was solving for. several "and" statements were used to account for the empty text box when performing the calculation and to allow the program to understand that it needed to use the numbers in the text boxes to perform the calculation.

# Test Procedure

The testing procedure for this lab was using the app on the Android phone to see if the interface we wanted to use displayed correctly as we made changes. Testing continued with attempting to insert values into two of the inputs, Voltage, Current, and Resistance, to see if the code would work and output the correct value for the third variable. Several different inputs were put into each variable to test the correctness of the calculation after insuring it would run with only two inputs and a blank value.

# Test Results

Testing the user interface was straightforward. As we made changes such as adding the text boxes, labels, a button, background color, and images, each change would show up on the screen of the phone as we had made in in the software. Testing the code wasn't as simple at first because we used only "if else" statements rather than "if else if". This caused the code only to read the first test procedure but would send an error if we attempted to use a different two-variable set. Another issue arose with leaving one input empty causing an error in the code. This was fixed by adding "and" statements within the "if" and "then" statements to account for the empty input. After these two major issues were resolved, the code worked flawlessly and the app correct outputs the value for the missing variable in its respective text box.

# Discussion

This lab was a rather simple lab once we figured out what was giving us trouble. Using the program is extremely straightforward and doesn't require much to make a simple app. It took some thinking in order to figure out why we kept receiving errors for the code because of being unfamiliar with how the software ran the code. However, after discovering how to account for the blank input in the code so that it would run through the "if-else-if" statements until it got to the right calculation, the app worked without problem. Changes to the interface early on made the app easy to use and visually appeasing to the user. Overall, this lab was a good lab and provides a solid base for how to create a simple app that can be bridged on later to understand how to make more complex codes run without problem.