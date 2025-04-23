## Lab 10: Python and AI: Surrender your Data to our future AI Helpers 

- Kyler Kromer  
- Submitted: 4/23/25

## Introduction

The main idea of this lab is to use an AI interface to help create a software that will search a database for specific information. The AI helper will create code functions in Python that will search for a water quality database. The goal is to, with the help of the AI, develop a code that will efficiently locate specific information within a large water database file, clean the data, and then display those results. After this, you will use Streamlit to develop an app for the water qualities. I chose to use Claude 3.5 Sonnet as the AI helper to create the code for this lab.  

## Materials

A computer with internet access and a Python compiler and IDE such as Anaconda Cloud or Google Colab

## Methods

Prior to coming to this lab, there are a couple quick things that need to be downloaded to complete the lab. Make sure to download a Python compiler of your choice, either Anaconda Cloud or Google Colab.  

# Part 1 - Map it
The first portion of this lab includes using the pandas Python library to access a .csv file. 

1. Locate the station.csv file and download the file in excel. Then open the file in excel and look through the file to understand the different headings and sections.

2. Use your preferred LLM AI helper (our case Claude) and ask the AI to generate a Python function that accesses the database, filters for the names of the water quality measurement sites, and displays the location information for all of the sites with no repetition. Make sure to keep track of the prompts you use with the following table format shown: 

![image](https://github.com/user-attachments/assets/30342141-288c-4615-b2ae-1ee5a170a8b7)

Figure 1: A figure showing the way to keep a record of the prompts you ask the AI helper. 





 




        








          

 



## Test Results

This lab did not accrue any numerical data, but overall, our code was successful in running the robot forward or backward based on keeping the robot a desired distance from an object. Below will be code snippets of the added code to the original Arduino Sketch from previous labs. We also will provide a picture of the serial monitor readings during the running of the code. 


![image](https://github.com/user-attachments/assets/1fdcc68c-4f5d-42b3-a896-8b27a80edea1)
Figure 3: Shows the output of the serial monitor of the measured distance, setpoint, measurement, and output values. 

![IMG_2958](https://github.com/user-attachments/assets/12ffa298-ceb8-4977-800b-b5f8d5142077)
Figure 4: Shows the robot being tested a distance away from the object we chose of the back of a computer as the "wall". 

![image](https://github.com/user-attachments/assets/45912da2-ca5a-48cc-8d11-dc0ce47083a7)
Figure 5: Shows the line of code added that pulls in the library that was installed and uses that library. 

![image](https://github.com/user-attachments/assets/6f5868aa-3cc2-4a3c-a6d6-9fcbb80495da)
Figure 6: Shows the lines of code added that initialize the different variables of type double that are used in the PID controller, along with the desired distance and a map value that changes the speed range. 

![image](https://github.com/user-attachments/assets/e74259e4-9735-4074-a700-c01cece42c57)
Figure 7: Shows the code that creates the PID instance and names it myPID. This will later be used to do things such as set the mode to automatic, set the tunings, and compute. 

![image](https://github.com/user-attachments/assets/5ea73921-353c-4783-8b0b-f8eee99ce880)
Figure 8: Shows the code added to initialize the PID, which sets the parameters and allows the PID controller algorithm to automatically control the output. 

![image](https://github.com/user-attachments/assets/4bd9791a-7d87-4313-8c30-64c03a579e41)
Figure 9: These two lines of code run the PID and then sets the variable check to a scaled down number from the output value of 0-255 to a new check value from 60-255. The reason for 60 is that is the lowest value that runs the wheels. 

![image](https://github.com/user-attachments/assets/91a3b18f-71b7-4d3e-8b9f-81713bf64ab0)
Figure 10: These lines of code say that if the distance value read is less than the setpoint value, then run the robot backwards at the speed of the output mapped to check, and if distance is not less than the setpoint value, then run the robot forward at the speed of the output mapped to check. Also the 3 serial print lines print out the variables, setpoint, measurement, and output. 


## Discussion

There are no proposed questions that need answered, but there are some issues we ran into when doing this lab. First off, it took us a long time to find the correct values for Kp, Ki, and Kd and even after we settled on the values we did, our robot was still not transitioning as smooth as we wanted to. The reasoning behind this we believe, is because we had to borrow motors from Dr. Jarro, therefore, the motors are old and have different strengths. We noticed when testing the minimum value needed to move the wheels that the two were different for each motor, which would cause a problem when the smooth transition tried to be found. From our results, we can learn that finding the perfect value for the PID controller constants is extremely hard, and also many problems arise when using two motors two run two wheels, such as the issue we ran into of different powered motors due to old motors. 

## Conclusion

The main thing learned in this lab is how a PID controller works and how the PID controller can be used in our lives, such as with a robot that is on wheels to keep the robot a desired distance away from an object. This lab allowed us to work with a PID controller and use it in an Arduino IDE sketch. We were able to experiment with different Kp, Ki, and Kd values in order to see how smooth the transition of the robot was from the forward direction to reverse direction and vice versa. The main goal of the lab was to integrate a PID controller into the code used to run the robot, and use that PID controller to keep the robot a desired distance away from an object, by moving either in the forward or backward direction. The values we found that worked best were 10 for Kp, 1.4 for Ki, and 0.3 for Kd. 

Overall, this lab did a good job of introducing us to PID controllers, and allowed us to see in a simple example of how the different constants affect the output which in our case was the robot moving forward or backward. It also helped us understand the loop that is involved in a PID controller. 















Code From lab 6: 

![image](https://github.com/user-attachments/assets/48097507-c46f-4fee-9460-4008a7afd312)
![image](https://github.com/user-attachments/assets/b8729245-8446-4ddf-bb47-dafe9faf73de)
![image](https://github.com/user-attachments/assets/5787cfd0-527f-45c1-8e96-1fcf44425e99)
![image](https://github.com/user-attachments/assets/f8b45fee-0e00-4bc8-9213-4444a3882b90)
![image](https://github.com/user-attachments/assets/a07ad990-ae5a-4102-a64e-e09be4aab015)
![image](https://github.com/user-attachments/assets/2f50a785-cc23-4eda-8792-80cbfa4a0f77)

Figures 11-16: These figures show the code used from lab 6 as source code that was added onto in this lab. Since this code was written by our group we do not need to cite any author. 


