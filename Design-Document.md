
Team Yoyodyne | Asker Master: College Edition
github.com/rachel-smith/asker-master
Nick Huey, Rachel Smith, Regan Townsend, David Watanabe

I. Introduction
Our team, Team Yoyodyne is designing the Asker-Master: College Edition to be a useful tool for informing librarians on which people get asked for help on research assignments by students of different majors. 

Users will see a graph that displays the results of a survey constructed in 2014 by Credo. They will also be able to select which category of major they wish to view the data for. 

Team Yoyodyne wants the final product to be usable by the librarians using the product and consist of maintainable code for the developers.


II. Views
The two views below describe the structure of the code for the Asker Master: College Edition project. They also provide information on what each component is and how they work together. These views are intended to help Team Yoyodyne reach the quality goals that were specified in the introduction.  
Figure 0: A Model View Controller Diagram for the Asker Master: College Edition. This diagram uses the Model View Controller design pattern to show how each component interacts with the others.

Figure 1: A component & connector view, client-server style visualization of the Asker Master: College Edition. When the user selects a major, the selection is passed to ui.js, which will update the title of the graph in index.html, and pass the selection to viz.js. In viz.js, a query is sent to the Google Fusion Table in order to gather the appropriate data for that major on the server side. Finally, that data is passed to index.html, which will use the given info in conjunction with style.css to update the graph for the user on the client side appropriately.


III. Goals

a. Usability
Definition: 
According to an article by Cavano and McCall, this is the “effort required to learn, operate, prepare input, and interpret output of a program.”




How the product does or does not achieve this:
The final product should be easy for Heidi Senior and the librarians to understand both how to use and how to interpret the results of the data analysis. It is our goal to design our product in a way that helps the librarians understand the web page with minimal effort.

In Figure 1, it shows exactly how the users’ actions will be interpreted by the code. By outlining how this interaction will work, we can ensure a usable product by analyzing and optimizing each step in this process. 


Figure 2: This is a picture of the current website. Selecting a button from the column on the left updates the graph on the right to show the corresponding information. The information displayed on the bar graph shows how many people in the Credo survey asked for help in each category.

As seen in Figure 2, the website is simple, containing a minimalistic title and one column of selectable buttons. This reduces the effort required to understand the page. Instructions and descriptions are straightforward, not requiring much interpretation of the website. All of this makes the product very usable.








b. Maintainability
Definition: 
According to an article by Cavano and McCall, this is the “effort required to locate and fix an error in an operational program.”

How the product does or does not achieve this:
When we run into problems with our code, we will be able to use these figures to pinpoint which file is the most likely cause of the problem. 

In Figure 0, we split the code using the model view controller design pattern in order to separate the code into three distinct sections. By doing so, we are able to quickly see how editing one file while coding, will impact other files that depend on it. This way, we can more precisely understand the infrastructure of our code. Furthermore, if an error develops, we can use Figure 0 to locate the source of the problem with minimal effort, rather than searching each file for the error.

We are also able to pinpoint errors in our code by utilizing Figure 1, as depicted by the words on the arrows of the view; the diagram accurately outlines what each file passes to the other. This view offers an in-depth analysis of the code, and may offer a different perspective on resolving specific issues. For example, if the title is not updating properly, we can look at the figure and see exactly where the title gets updated in order to trace the bug more closely. 

Our code is currently straightforward to read, making it easy to interpret where the issues emerge from. This makes the code easier to maintain. One way Team Yoyodyne worked on improving maintainability was by adding more useful comments so that the purpose of each instruction in our program is clear. 
