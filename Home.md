## Lab 10: Python and AI: Surrender your Data to our future AI Helpers 

- Kyler Kromer  
- Submitted: 4/23/25

## Introduction

The main idea of this lab is to use an AI interface to help create a software that will search a database for specific information. The AI helper will create code functions in Python that will search for a water quality database. The goal is to, with the help of the AI, develop a code that will efficiently locate specific information within a large water database file, clean the data, and then display those results. After this, you will use Streamlit to develop an app for the water qualities. I chose to use Claude 3.7 Sonnet as the AI helper to create the code for this lab. After completion of this lab, I was able to learn that AI is an extremely useful tool in coding, but as humans we need to not just blindly use AI, we need to check over the work AI has created in coding as it makes mistakes sometimes. 

## Materials

A computer with internet access and a Python compiler and IDE such as Anaconda Cloud or Google Colab, access to an LLM AI to generate the code and app. 

## Methods

Prior to coming to this lab, there are a couple quick things that need to be downloaded to complete the lab. Make sure to download a Python compiler of your choice, either Anaconda Cloud or Google Colab.  

### Part 1 - Map it
The first portion of this lab includes a few things such as using the pandas Python library to access a .csv file. It also entails feeding the AI a prompt to create a function that can access the database, filter the database, and display that information on an interactive map. 

1. Locate the station.csv file and download the file in excel. Then open the file in excel and look through the file to understand the different headings and sections.

2. Use your preferred LLM AI helper (our case Claude 3.7) and ask the AI to generate a Python function that accesses the database, filters for the names of the water quality measurement sites, and displays the location information for all of the sites with no repetition. Make sure to keep track of the prompts you use with the following table format shown: 

![image](https://github.com/user-attachments/assets/30342141-288c-4615-b2ae-1ee5a170a8b7)

Figure 1: A figure showing the way to keep a record of the prompts you ask the AI helper. 

3. Using the prompt above, ask the AI helper to create a map that pinpoints the location of every station in the database. You can do this by just asking the AI helper to create the map based on the code you used. 

### Part 2 - What's Trending 
Part 2 involves using AI to create code that will allow the user to search for a specified characteristic (at first only one, then two), and plot the characteristic on the y-axis of a graph and time on the x-axis of the created graph. 

4. The first step of part 2 of the lab is to download the narrowresult.csv from the canvas assignment. After this, open the file using Excel and examine the contents of the file, taking note of the headers and different information in the file so you can understand it.

5. Using the chosen AI helper, create a prompt to feed the AI that will generate a Python function that accesses the database, filters for a desired water quality characteristic, and plots those results. Make sure each site is represented as a separate line with a different color, with the Y-axis representing the desired characteristic and the X-axis representing time. 

6. Generate a prompt to feed to the AI that will modify the code so you can ask for two characteristics on the graph at the same time. 

7. Test your code by asking for two characteristics and seeing if they are plotted correctly on the graph. 

### Part 3 - Streamlit

The third portion of this lab is the most time consuming, and involves developing a Streamlit app that allows a user to upload both the databases used in part 1 and 2, to search for a contaminant in the databases. After the contaminant has been chosen, you must be able to define a range of values and dates that you want to display. After the range and dates are modified, the map must show the location of the stations with the chosen contaminant and range measured during the chosen date range. Lastly, you should ask the AI to show a trend over time of the contaminant in all the stations shown. 

8. This step involves setting up the Streamlit environment. Steps 9-12 are grouped together. 

9. Open your Github account, leave the tap open, and then go to streamlit.io. You may browse the website if you would like to better understand how to create the app. 

10. Click the free link on the top right corner of the site to access the sign-in page. Use your Github login to link your Github account to the site. 

11. Authorize Streamlit Community Cloud to access your Github account and verify your email account. 

12. Authorize Streamlit's access again to finish setting up your account. 

Steps 13-18  help with creating the app itself. 

13. Go back to your open Github tab and create a new public repository that will allow you to store your app code. 

14. Under your newly created repository and within the main branch add/create a new empty file and name it streamlit_app.py. Commit these changes. Make sure when doing the commit you make a comment stating what the changes did so the commit will process. 

15. In the Streamlit portal click on "Create app" on the top right corner and after that, select the "Deploy a public app from Github" when asked. 

16. Next, in the repository field select the name of the repository you created for the app. Then, choose the main branch and select the file you just created in step 14 as the maain file path. 

17. You can change the name of your app to something easy to remember. I suggest using your name and Lab10 app as the name. 

18. Click "Deploy". This will then send you to a blank page after the app is finished being creating. Make sure the URL has the correct name. 

Steps 19-22 Help with adding the functions needed to run the app

19. Click the edit button which is the pencil icon and wait for your Github codespaces environment to be created and open. 

20. Ask your AI helper to help you generate the app for Streamlit using the prompt table from earlier and paste your result in the file created in step 14 (streamlit_app.py). 

21. When the code has been typed in, you may now run your app and see if the app works. You can test it by using the simple browser window to run the app. Inevitably, you will run into errors. This is where you can use the prompt table and ask the AI helper to try and debug the program by telling the AI what problems you are having and what errors the code is saying. NOTE: Every time you run the codespaces, you will likely have to install the libraries you want each time. 

22. In the repository for this lab, after you have successfully created an app that does the required actions, you will need to add the file that is named "requirements.txt" into the repository. You will add all of the libraries that need to be installed to run your app. Type each library in a separate line and save and commit the file. 



## Test Results

The results will be formatted with the prompt tables for each part being shown and explained first and then the following generated code from Claude. If debugging was needed, all of the prompts will be shown before the final generated code. At the bottom of the results will be a link to the repository for the final code and a link to the app. 

### Part 1 

![image](https://github.com/user-attachments/assets/b996484c-5bf5-4ca0-970d-4bf361ca7ffc)

Figure 2: Shows the goal, AI model, and prompt that was fed into the AI helper to generate a function that provides the information about the location of water quality measurement sites from a file. 

The provided code for this section was changed after debugging, so I will be posting the second prompt that resulted in the final code for part 1, and then will post the generated code. 

![image](https://github.com/user-attachments/assets/2b30e3b6-d313-40e5-a703-29038f8a8334)

Figure 3: Shows the prompt created that asked the AI helper to debug an issue regarding finding the water sites. 

![image](https://github.com/user-attachments/assets/070d0a4b-3079-449d-b6fa-78131b46f137)

Figure 4: Asks the AI to create the interactive map that shows the water quality measurement sites found

### Generated Code from Prompts 1, 2, and 3: 
![image](https://github.com/user-attachments/assets/835c1212-6c0b-4a02-89c4-46c72bd3efe4)
![image](https://github.com/user-attachments/assets/b652848e-73be-4e7e-99c2-3dd6828edf8d)

Figures 5 and 6: Shows the generated code for Part 1. This code will read the file and search for water quality measurement sites and then when found, store these locations. Then, a interactive map will be created that shows all of the found water quality measurement sites. 

### Part 2 
![image](https://github.com/user-attachments/assets/4ae57d35-8afd-46f5-a352-c9a2f8fb020c)

Figure 7: Prompts the AI to create a graph that can plot a desired characteristic on the y-axis and time on the y-axis. 

### Generated code from Figure 7: 
![image](https://github.com/user-attachments/assets/ca9506ac-0dfd-44a6-8954-6d0df76a6a89)
![image](https://github.com/user-attachments/assets/ffaf6634-2cfe-4252-b60f-77b18669be81)
![image](https://github.com/user-attachments/assets/468f7145-c026-40c5-917e-ffe9d76b02dd)

Figures 8-10: Show the generated code from Claude 3.7 that plots a desired characteristic on the y-axis and time on the x-axis. 

![image](https://github.com/user-attachments/assets/cecda97d-177d-4ef7-9d0f-362a7d17683a)

Figure 11: Shows the prompt fed into Claude 3.7 to be able to plot multiple characteristics at the same time. 

### Generated code from Figure 11: 
![image](https://github.com/user-attachments/assets/362b98b5-5c7d-46f2-9bcc-a3c3a45a013d)
![image](https://github.com/user-attachments/assets/a988c612-0de2-4be5-a2ff-f5c7ca97d3f5)
![image](https://github.com/user-attachments/assets/d62f4625-2d68-4230-bed6-292031918152)

Figures 12-14: Shows the code that will allow the user to plot two characteristics on the graph on the y-axis and time on the x-axis. 




### Part 3
![image](https://github.com/user-attachments/assets/6e9effd7-27f4-4ef3-ad41-0bf378dd9f5d)

Figure 15: Shows the prompt that was fed to the AI that prompted the AI to create the app on Streamlit. 

![image](https://github.com/user-attachments/assets/74104047-ea81-4967-b02f-2f6699253354)

Figure 16: Shows a prompt fed to the AI that is asking for help debugging a coding error. 

![image](https://github.com/user-attachments/assets/a9f4fbda-e1b5-4a9f-a968-d1773babc308)

Figure 17: Shows the prompt fed to the AI to help debug an error in the app code. 



Link to repository for final code (It is in this repository labeled as Part1Code, Part2OneCharacteristic, and Part2TwoCharacteristic): https://github.com/22kromerky/Lab10.git

Link to App (the code is located in this repository under the name streamlit.app.py): https://github.com/22kromerky/Lab10.git

Link to URL to run app: https://upgraded-space-goldfish-4jv6rv4wxp4pf7457-8501.app.github.dev/


## Discussion
This lab was very useful, but there were some roadblocks that were hit when trying to have the AI helper generate code. One of the problems I ran into was making sure the correct libraries were installed in the code. In some of my cases, I did not install the correct library that the AI told me to install prior to inserting the code. In addition, I had to ask the AI helper to debug my code for both the part one and the app creation. For part one, the issue was my code at first was just printing out that there were no water quality measurement sites found. After requesting the AI debug my code, it ended up working after code was added to correctly read the data. For the app, I had multiple small errors that occurred, that were a ValueError and an error with trying to compare two values. After asking the AI to help debug the app, it was able to quickly add code that worked correctly. From the results obtained, we can learn that AI can be very quick in not only writing code to use, but debugging code if there is an error. It can be a useful tool for coding. 



## Conclusion

After the completion of this lab, we were able to use an LLM AI helper to write code in Python that could read through a database and not only output things such as a map and graph, but also create an app that a user could interact with. The AI, which in my case was Claude 3.7, was fed prompts that asked the AI to create functions and in the end create a streamlit app that could be interacted with by the user. This lab was very useful to us as it not only introduced us to how powerful AI tools can be to help write code, but also to help debug code that has been written by a user. After completing this lab, I learned that while the AI is extremely quick at writing code, it does make mistakes sometimes, and as a human, we need to check the AI created code to make sure it works as expected, and if it does not, we can use AI to help debug the code. In the end, this lab helped us create a code to read databases, filter through data, and either make a map, a graph, or a whole app for use. 

I think this lab does a great job of showing us how we can use AI to help us create code quickly, but also a very useful way to check our own code and debug issues. I have in the past spent hours in high school looking through my code for mistakes, and if I were to use a quick search from the AI, it would have saved me a lot of time. Especially with how quickly AI has grown recently, we as future engineers need to know how to use it to help us. 






















