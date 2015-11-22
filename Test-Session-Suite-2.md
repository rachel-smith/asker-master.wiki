### Test Session Suite 2

**Company Name**: Team Yoyodyne

**Product Name**: The Asker Master - College Edition

**Team Members**: Nick Huey, Rachel Smith, Regan Townsend, David Watanabe

### Setup Information

1. Go to the github repository: https://github.com/rachel-smith/asker-master
1. Download the contents of the repository as a zip file. Make sure to be on the Master branch when downloading.
1. Unzip the contents of "asker-master-master.zip" to a chosen location. The location of this directory shall be referred to as ~.

### Tests

**Test Case Number**: YOY-2-00

**Author**: David Watanabe

**Name**: "Does the Graph Change?"

**Purpose**: When successful, this test demonstrates that the graph changes when buttons are pressed.

**Precondition**: Computer has Google Chrome Browser installed and a working Internet connection.

**Steps**:

1. Open the file ~/asker-master/index.html on the Google Chrome Browser.
1. The browser should display the page with buttons and a graph.
1. Press the buttons listed under "Select a Major:".
1. The graph should display data according to the button that was pressed. For example, when the "Comp Sci, Math, or Engineering" button is pressed, the following should appear on the screen:
![](http://i.imgur.com/u1rQcA0.png)


**Postcondition**: All buttons on left hand side display the appropriate graph when pressed. The data for each graph should be consistent. Pressing a button for a graph that is already being displayed should not change the graph.

----

**Test Case Number**: YOY-2-01

**Author**: David Watanabe

**Name**: "Does the Graph Header Change?"

**Purpose**: When successful, this test demonstrates that the graph header changes when buttons are pressed.

**Precondition**: Computer has Google Chrome Browser installed and a working Internet connection.

**Steps**:

1. Open the file ~/asker-master/index.html on the Google Chrome Browser.
1. The browser should display the page with buttons and a graph.
1. Press the buttons listed under "Select a Major:".
1. The graph header should change to match the text of the button that was just pressed.

**Postcondition**: All buttons on left hand side display the appropriate graph header when pressed. The header should not change if it already matches the button that was pressed.

----