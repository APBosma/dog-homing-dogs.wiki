## API Index Explanation

![API Code for the Index.html](https://github.com/APBosma/dog-homing-dogs/blob/main/Screenshot%202025-10-31%20124200.png)
This code is from api.py in the app folder under website. 

***
Line 13 is obviously just declaring a constant with the database file name for creating the connection in lines like 18.

Lines 15 and 16 both of course show the route that tells the API when to post the information. The methods has to gave 'GET' as far as I know. I think I actually need to delete 'POST', but I am unsure. It may be worth looking up "API methods meaning" before you begin to get an idea of all the methods and you can put and what they do.

Lines 18 and 19 just set up the connection and get things started.

Line 20 takes my SQL statement and puts the value of shelterID in the spot of the question mark. THE STUFF YOU PUT IN THE QUESTION MARK NEEDS TO BE IN THE FORMAT OF A TUPLE. This is why there is a comma a when I do (shelterID,). This makes it a tuple with just one item in it. The .fetchone() takes the output of the SQL statement and returns a tuple with a length of one. Because I know that there is only one value in the tuple and it's the only value I need, this is why in line 23 I put the 0 in shelterName = shelterName[0]. If you do not include the [0], it will output in a tuple format (Ex. ('shelterName here') instead of just shelterName here).

In line 21 you may notice that I only call the columns I need. Please try to only call the needed columns rather than just using *. This makes it easier for keeping track of information and displaying it. The .fetchall() returns a tuple containing all rows that query would return. The column order corresponds with the order you put them in after the SELECT. Please keep this in mind for indexing.

Line 22 just closes out the connection. Please make sure that when you are done, you close the connection.

Line 23 puts the information in the webpage with 'index.html' being the webpage. All parameters following that when rendering the template is in the format of valueInHTMLFile = variableNameInAPICode. This is why shelterName = shelterName[0] is formatted in the way it is. In Index.html, it is looking for shelterName and the value it needs is at index 0 of the tuple shelterName created by line 20.

Please message me if you have more questions. I may change this up as time goes on.