
### **Section 0. Top Matter** 

Team Yoyodyne | Product Name: The Asker Master - College Edition | github.com/rachel-smith/asker-master
Nick Huey, Rachel Smith, Regan Townsend, David Watanabe

### **Section 1.  Introduction** 
 
Our team, Team Yoyodyne, is asking the question, “who do students ask for help when they have a research assignment?” Furthermore, our team is asking, “how does this answer differ by major?” Our data visualization provides insight on which majors are more likely to use the library as an immediate resource. This information is practical because the library may consider raising awareness of its services within groups of students that seldom ask librarians for help. By helping the librarians, this in turn benefits the students of University of Portland by allowing the librarians to offer help to each major appropriately.

### **Section 2. Domain Knowledge** 

This project utilizes two questions from a survey constructed in 2014 by Credo. The first question in the survey that we are focusing on is Q13_ASK,  “Who do you ask for help when you have a research assignment?” The results from the survey are recorded in a numerical format: 
* 0 = Missing
* 1 = Your Professor 
* 2 = Librarian
* 3 = Classmate 
* 4 = Friend 
* 5 = Family
* 6 = Other (please specify)

The students also have been asked for their major in question Q3_MAJOR. The options were: 
* 0 = Missing 
* 1 = Business 
* 2 = Humanities or History 
* 3 = Arts 
* 4 = Hard Sciences (Biology, Chemistry, etc.)
* 5 = Computer Science, Mathematics, and Engineering 
* 6 = Health Professions 
* 7 = Social and Behavioral Sciences (Psychology, Sociology, etc.) 
* 8 = Education 
* 9 = Other (please describe)


For the purposes of organization and usability, we are omitting the “Missing” categories from our visualization. 
For the “Other” categories, we are not examining the individual qualitative specifications. Instead, we intend to only visualize this category quantitatively.  


### **Section 3.  Visualization Requirements**

![](http://i.imgur.com/T6ED0R9.png)

**Figure 1.** A visualization of our final website design. This is an accurate representation of the dataset for Computer Science, Math, or Engineering majors.

**1. Group of majors selection.** As indicated by the number (1) label in Figure 1, the user is able to click on different buttons representing groups of majors. Clicking on a button highlights the text of the button to a different color and makes the text italic, indicating that the graph is visualizing data of students from that group of majors. The chart also transitions to show information from only the highlighted group of majors.  
**2. Graph column selection.** As indicated by the number (2) in Figure 1, when a particular column in the graph is hovered-over, the box above the column will summarize who students ask for help in a particular category.  
**3. Updated title.** As indicated by the number (3) in Figure 1, clicking on a major from the left side updates the title of the graph to be tantamount to the group of majors the user selects.

These features will be implemented according the the following schedule:
* **Test Session 1 [Nov 10] | Main Layout of Page Implementation.** All buttons, titles, pictures and graphs will be present on our webpage. In addition, all data will be put into an appropriate Google Fusion Table.  
* **Test Session 2 [Dec 1] | Different Major Selection Implementation.** All buttons on left hand side of the graph when clicked on will display the appropriate graph. It will also change the title of the graph accordingly.  
* **Test Session 3 [Dec 10] | Colors and Fonts Change Appropriately.** Buttons on left hand side will change from black to red and become italicized when pressed.  