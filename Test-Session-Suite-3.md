### Test Session Suite 3

**Company Name**: Team Yoyodyne

**Product Name**: The Asker Master - College Edition

**Team Members**: Nick Huey, Rachel Smith, Regan Townsend, David Watanabe

### Setup Information

1. Go to the Github repository: https://github.com/rachel-smith/asker-master
1. Download the contents of the repository as a zip file. Make sure to be on the Master branch when downloading.
1. Unzip the contents of "asker-master-master.zip" to a chosen location. The location of this directory shall be referred to as ~.

### Tests

**Test Case Number**: YOY-3-00

**Author**: David Watanabe and Rachel Smith

**Name**: "Are the Initial States of the Buttons Correct?"

**Purpose**: When successful, this test demonstrates that the buttons are displayed in their proper state when first loading the page.

**Precondition**: Computer has the Google Chrome Browser installed and a working Internet connection.

**Steps**: 

1. Open the file ~/asker-master/public/index.html on the Google Chrome Browser.
1. The browser should display the page with buttons and a graph.
1. WITHOUT CLICKING any of the buttons, look at the button corresponding to the initial graph (Comp Sci, Math, or Engineering)
1. It should appear like the following:

![](http://i.imgur.com/HElDvqK.png)

**Postcondition**: 
On the initial load of the page, the "Computer Science, Math, or Engineering" button has yellow text. The rest of the buttons have white text.

----

**Test Case Number**: YOY-3-01

**Author**: David Watanabe

**Name**: "Does the Selected Button Change Style?"

**Purpose**: When successful, this test demonstrates that pressing a button changes its style to indicate that it is currently selected.

**Precondition**: Computer has the Google Chrome Browser installed and a working Internet connection.

**Steps**:

1. Open the file ~/asker-master/public/index.html on the Google Chrome Browser.
1. The browser should display the page with buttons and a graph.
1. Press any of the buttons listed under "Select a Major:".
1. For example, the buttons should appear like the following after pressing the button labeled "Business":

![](http://i.imgur.com/YU5nW4T.png)

**Postcondition**: 
The last button pressed should have yellow text. All the other buttons should have white text. Only one button should have yellow text at a time. If the last button pressed was the one that was already selected, then the text should remain yellow.

----