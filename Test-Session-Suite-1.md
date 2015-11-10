### Test Session Suite 1

**Company Name**: Team Yoyodyne

**Product Name**: The Asker Master - College Edition

**Team Members**: Nick Huey, Rachel Smith, Regan Townsend, David Watanabe

### Setup Information

1. Go to the github repository: https://github.com/rachel-smith/asker-master
1. Download the contents of the repository as a zip file. Make sure to be on the Master branch when downloading.
1. Unzip to contents of "asker-master-master.zip" to a chosen location. The location of this directory shall be referred to as ~.

### Tests

**Test Case Number**: YOY-1-00

**Author**: David Watanabe

**Name**: "Got Google Fusion Table?"

**Purpose**: When successful, this test demonstrates that the data required for the visualization can be accessed publicly by link on a Google Fusion Table.

**Precondition**: Computer has Google Chrome Browser installed and a working Internet connection. You might need to be signed off of your UP student email address.

**Steps**:

1. Open the Google Chrome Browser
1. Go to: https://www.google.com/fusiontables/DataSource?docid=1fn29ujEZ0bobQsAqwnpqQ6ufIE46OWGZRr5JOjWR
1. The browser should display:  
![Google Fusion Table](http://i.imgur.com/NXWG2kA.png)

**Postcondition**: The Google Fusion Table is accessible. The spreadsheet contains 54 rows and 3 columns for Major, Asked, and Total.

----

**Test Case Number**: YOY-1-01

**Author**: David Watanabe, Regan Townsend

**Name**: "Implementation of Page Layout"

**Purpose**: When successful, this test demonstrates that the main layout of the page is implemented, and that the page can be viewed using the Google Chrome Browser.

**Precondition**: Computer has Google Chrome Browser installed and a working Internet connection.

**Steps**:

1. Open the file ~/asker-master/index.html on the Google Chrome Browser.
1. The browser should display:  
![Asker Master](http://i.imgur.com/sJtmJxi.png)

**Postcondition**: The website should be visible on the screen and you should be able to confirm that there are:

1. non-functional buttons on the left hand side of the page beside the graph
1. titles of the page and the graph are in there proper place
1. pictures (e.g. header, Yoyodyne logo) are visible
1. the graph is visible to the user with its proper labels on the x and y axis

----