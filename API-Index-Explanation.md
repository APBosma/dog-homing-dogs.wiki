## API Index Explanation

![API Code for the Index.html](https://github.com/APBosma/dog-homing-dogs/blob/main/Wiki_Pictures/Screenshot%202025-10-31%20191259.png)
This code is from api.py in the app folder under website. 

***
Lines 173-175 are just setup for getting the database connected. The row_factory stuff in line 174 allows you to refer to the data by their column in the HTML, allowing significantly better readability for people. Please use this. This means the return type for all cursor.execute stuff is now a list.

Line 176 will probably be deleted eventually.

Line 177 just gets one result from the query. I already know there will only be one result but still. The stuff replacing question marks needs to be a tuple, this is why it is formatted the way it is.

Line 178 gets all the animals for the shelter with the ID as a list. The stuff replacing question marks needs to be a tuple, this is why it is formatted the way it is.

PLEASE IN ALL QUERIES SPECIFY WHAT COLUMNS YOU WANT. PLEASE MINIMIZE ALL * USAGE.

Line 180 checks if there is a shelter that exists with that ID and if there isn't, it doesn't send the shelter info (since there is none).

Please message me if you have more questions. I may change this up as time goes on.