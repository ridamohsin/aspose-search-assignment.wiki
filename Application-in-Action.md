Once the application is in running state the user can see the following screen on his browser
![Application main screen](https://github.com/ridamohsin/aspose-search-assignment/blob/master/screen%20shots/application.png?raw=true)    

* The Main Screen of the application contains the following components:   
    1. A single text box in case of simple search and two text boxes for boolean and regex search. This is where the user will enter the terms he wants to search in the documents.     
    2. A drop down menu to select the search type.    
    3. A search button to carry out the search action.    
    4. A region that gives the path of the folder where the documents on which search will be carried out are kept           
    5. A List View that shows the results of a particular search

* **Simple Search** allows user to simply search for a term that has been indexed from the documents
![Simple Search](https://github.com/ridamohsin/aspose-search-assignment/blob/master/screen%20shots/Simple.png?raw=true)

* **Boolean Search** allows user to search for a Boolean expression. To apply boolean search a user enters two conditions in two text boxes. These conditions needs to be enclosed in round brackets and have any of the AND,OR or NOT operation between them e-g a sample input can be **(term1 AND term2)** . The two expressions are then ORed and a result is displayed containing all the documents that satisfy the particular condition. 

![Boolean Search](https://github.com/ridamohsin/aspose-search-assignment/blob/master/screen%20shots/Boolean.png?raw=true)

* **Regex Search** allows user to perform a search based on regex expression. Here again we have two text boxes, the first box contains the relevant key while second box contains the regular expression. A search is done both on the basis of relevant key and the regular expression.
![Regex Search](https://github.com/ridamohsin/aspose-search-assignment/blob/master/screen%20shots/Regex.png?raw=true)

* Some **Validation Controls** have also been added to check for required text fields and whether or not the expressions are enclosed in round brackets in case of boolean search
![validation messages](https://github.com/ridamohsin/aspose-search-assignment/blob/master/screen%20shots/Validation.png?raw=true)