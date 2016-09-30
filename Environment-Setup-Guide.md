This page contains the necessary information needed to run the project on the user's system    
**Pre Requisites**
This Project has been built on Visual Studio 2015 with .Net Framework 4.5.2. In order to run the application the user must have the same or higher version of .net Framework installed on his system  

**Download Project**    
[Download Zip](https://github.com/ridamohsin/aspose-search-assignment/archive/master.zip)  
Besides downloading the compressed folder, the project can also be cloned from the [project's link](https://github.com/ridamohsin/aspose-search-assignment) on github  

**Project Setup**     
* Once downloaded and extracted(in case of zipped folder), you can run the project by opening the Porjects's solution file namely **Aspose.Search.Assignment.sln** in Visual Studio.   
* Build the solution(Build->Build Solution or Ctrl+Shift+B). Visual Studio will take care of restoring the Nuget packages required for the application.   
![Building the solution](https://raw.githubusercontent.com/ridamohsin/aspose-search-assignment/master/screen%20shots/build.png)
* Run the application. For this simply click on the Green play button or pres F5. 

**Application in Action**     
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