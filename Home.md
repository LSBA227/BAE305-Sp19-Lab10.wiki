# Lab 10 - Android Lab
# By: Lukas Banhidy and AJ Smith
# Summary

The goal of this lab was to design an app for an Android device. Our app was an Ohm's Law calculator that would solve for the missing variable when two were given. This type of app is designed for younger children or student just beginning to learn electronics in order to help them learn how to use Ohm's Law as well as solving for the missing variable in their work.. It can also be used by engineers doing work in electronics and forget Ohm's Law or don't have a calculator with them. 

# Materials

The materials used for this lab was the App Inventor software to design the app and a LG K7 phone to test our app.

# Assembly Procedure

Assembly for this lab involved building the program. For the layout (user interface), a text box and two labels were added for each variable as well as button so that the user could run the program. The labels, text boxes, and button were all edited to make it simple to understand and use.

![](https://github.com/LSBA227/BAE305-Sp19-Lab10/blob/master/c4d21709f59c43728ee0909970de041d.png)

For the blocks side where the code was created, we had to use a "if-else-if" in order for it to run through each scenario so it could solve for the missing value. Due to having text boxes and typing numbers into the boxes, we had to use both the variable input text and numbers for it to understand the logic we were trying to use. Several "not" and "is empty" blocks were used to account for the empty text box when the program ran and was trying to decide what calculation to do and allowed the program to understand that it needed to use the numbers in the text boxes to perform the calculation. Many "and" blocks were needed to combine the other pieces of the puzzle together so that it would run the program as desired. In each then statement, we would use the "set" block to set the missing variable equal to the calculation, which was made using a multiplication or division block. In order for all of this to happen, we used the "when *button* click do" block so that the program would initiate with click of our "Perform Calculation" button. While the basics behind the code aren't difficult, the blocks are fairly complex to understand when just looking at it without much background knowledge of what each block needs to do or account for.

![](https://raw.githubusercontent.com/LSBA227/BAE305-Sp19-Lab10/master/002755811f564e10bacaf230f84caace.png)

# Test Procedure

The testing procedure for this lab was using the app on the Android phone to see if the interface we wanted to use displayed correctly as we made changes. Testing continued with attempting to insert values into two of the inputs, Voltage, Current, and Resistance, to see if the code would work and output the correct value for the third variable. Several different inputs were put into each variable to test the correctness of the calculation after insuring it would run with only two inputs and a blank value.

# Test Results

Testing the user interface was straightforward. As we made changes such as adding the text boxes, labels, a button, background color, and images, each change would show up on the screen of the phone as we had made in in the software. Testing the code wasn't as simple at first because we used only "if else" statements rather than "if else if". This caused the code only to read the first test procedure but would send an error if we attempted to use a different two-variable set. Another issue arose with leaving one input empty causing an error in the code. This was fixed by adding "and" statements within the "if" and "then" statements to account for the empty input. After these two major issues were resolved, the code worked flawlessly and the app correct outputs the value for the missing variable in its respective text box.

![](https://github.com/LSBA227/BAE305-Sp19-Lab10/blob/master/33bcc1e0b7654463a5b7f0c05d5a6e4f.png)

# Discussion

This lab was a rather simple lab once we figured out what was giving us trouble. Using the program is extremely straightforward and doesn't require much to make a simple app. It took some thinking in order to figure out why we kept receiving errors for the code because of being unfamiliar with how the software ran the code. However, after discovering how to account for the blank input in the code so that it would run through the "if-else-if" statements until it got to the right calculation, the app worked without problem. Changes to the interface early on made the app easy to use and visually appeasing to the user. Overall, this lab was a good lab and provides a solid base for how to create a simple app that can be bridged on later to understand how to make more complex codes run without problem.