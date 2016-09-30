**Introduction**     
This document provides a technical description of the project and explains the working of the project by explaining the major functions used to build this application
 
**Background**     
In this application a user can apply following three different types of searches on the documents placed in a specified folder    
 1. Simple Search    
 2. Boolean Search    
 3. Regex Search     

**APIs Used**      
This application makes use of the **GroupDocs.Search API for .Net v1.2.0** [Download Link](http://www.groupdocs.com/downloads/search/net) (Download link) to perform the search on documents

**Application Information**      
Built in Visual Studio 2015, .Net Framework 4.5.2 using ASP.Net WebForms     

**Description of the Code**
* The [Default.aspx](https://github.com/ridamohsin/aspose-search-assignment/blob/master/Aspose.Search.Assignment/Default.aspx) file contains the Front end UI i-e the main page.
* The UI based logic is performed in [Default.aspx.cs](https://github.com/ridamohsin/aspose-search-assignment/blob/master/Aspose.Search.Assignment/Default.aspx.cs) file.      
* The [Search.cs](https://github.com/ridamohsin/aspose-search-assignment/blob/master/Aspose.Search.Assignment/Helpers/Search.cs) class contains the search related functions
* The [UIBasedUtility.cs](https://github.com/ridamohsin/aspose-search-assignment/blob/master/Aspose.Search.Assignment/Helpers/UIBasedUtility.cs) file contains all the functions required to update/format the UI
* The [App_Data](https://github.com/ridamohsin/aspose-search-assignment/tree/master/Aspose.Search.Assignment/App_Data) folder contains the application related data, including the Sample documents folder and the indexed folder
1. **On Page Load** The Drop Down List is populated on the initial page load and gets the values of available search types     

    ```ruby
      protected void Page_Load(object sender, EventArgs e)    
        {    
            List<string> list = Helpers.UIBasedUtility.GetSearchTypesData();    
            //populate drop down with search types on initial pageload    
            if (!IsPostBack)    
            {    
                SearchTypeDropDownList.DataSource = from i in list select new ListItem(){Text = i,Value = i};    
                SearchTypeDropDownList.DataBind();    
                searchType = Helpers.CommonValues.SimpleSearch;    
            }    
        }
     ```
2. Upon search button click, a call to the requisite search type is made and the results are bind with the list view to show found records on front end.  
```ruby
 protected void SearchSubmitButton_Click(object sender, EventArgs e)
        {
            //get the search terms value from the text boxes
            string searchTerm1 = SearchTerm1TextBox.Text.Trim().ToString();
            string searchTerm2 = SearchTerm2TextBox.Text != null ? SearchTerm2TextBox.Text.Trim().ToString():String.Empty;
            //initialize the results list as empty listview
            ResultsListView.DataSource = null;
            ResultsListView.DataBind();
            List<Document> searchResults = new List<Document>();
            string[] searchTerms = new string[2];
            //fetch search results on the basis of search type
            switch (searchType)
            {
                case CommonValues.SimpleSearch:
                    searchResults = Helpers.Search.SimpleSearch(searchTerm1);
                    break;
                case CommonValues.BooleanSearch:
                    searchResults = Helpers.Search.BooleanSearch(searchTerm1, searchTerm2);
                    break;
                case CommonValues.RegexSearch:
                    searchResults = Helpers.Search.RegexSearch(searchTerm1, searchTerm2);
                    break;
            }
            //show the results in the list view
            ResultsListView.DataSource = searchResults;
            ResultsListView.DataBind();
        }
```        
3.Before performing any of the search operation, the documents in which the terms are to be searched are first indexed. For this we use the API and first Create the index and then add the documents to that index so they can now be manipulated for performing search     
   ```ruby
   private static Index CreateDocumentIndex()
        {
            // Create index
            Index index = new Index(CommonValues.indexPath);
            //adding a test custom extractor
            index.CustomExtractors.Add(new CustomizedFieldExtractor());
            // adding all files from folder and its subfolders to the index
            index.AddToIndex(CommonValues.documentsDir);
            index.Update();
            return index;
        }
```
4.For simple search the documents are indexed and then search function is called   
```ruby
  public static List<Document> SimpleSearch(string searchString)
        {
            //Create index and documents to index
            Index index = CreateDocumentIndex();

            // Search for the term in index
            SearchResults searchResults = index.Search(searchString);

            //Generate a list of documents from the search results
            List<Document> documentList = GenerateDocumentList(searchResults, searchString);
            
            return documentList;
        }
```  
5.Boolean search requires two terms 
```ruby
 public static List<Document> BooleanSearch(string firstTerm, string secondTerm)
        {
            // Create index and add documents to index
            Index index = CreateDocumentIndex();

            // Search in index based on applying OR operation on first and second term
            SearchResults searchResults = index.Search(firstTerm + "OR" + secondTerm);

            //Generate a list of documents from the search results
            List<Document> documentList = GenerateDocumentList(searchResults, firstTerm + "OR" + secondTerm);
            return documentList;
        }
```
6.Regex Search performs two searches after indexing the documents,one based on relevent key and the other based on regex string and then comvines both results in a single list    
```ruby
 public static List<Document> RegexSearch(string relevantKey, string regexString)
        {
            // Create index and add documents to index
            Index index = CreateDocumentIndex();

            // Search for documents based on the relevent key
            SearchResults searchResults1 = index.Search(relevantKey);

            //Search for documents based on the regex string
            SearchResults searchResults2 = index.Search(regexString);

            //Generate a list of documents from the search results for both relevent key and regex string
            List<Document> releventKeyResults = searchResults1.Count > 0 ? GenerateDocumentList(searchResults1, "Relevent Key (" + relevantKey + ") Based Results") : GenerateEmptyResult("Relevent Key(" + relevantKey + ") Based Results");
            List<Document> regexStringResults = searchResults2.Count > 0 ? GenerateDocumentList(searchResults2, "Regex String (" + regexString + ") Based Results") : GenerateEmptyResult("Regex String(" + regexString + ") Based Results"); ;

            //combine the results in a single list
            List<Document> documentList = releventKeyResults.Concat(regexStringResults).ToList();

            //return the list
            return documentList;
        }
```
7.A Custom Validator is applied to check if the term entered is boolean. For the time being it only tests if the term is enclosed in round brackets     
**In Default.aspx.cs**
```ruby
<asp:CustomValidator ID="BooleanStringValidator"
                        runat="server" ControlToValidate="SearchTerm1TextBox"
                        ErrorMessage="Not a boolean expression"
                        ForeColor="Red"
                        ClientValidationFunction="validateBoolean" Display="Dynamic"></asp:CustomValidator>
```
**Validation performed in Custom.js**    
```ruby
function validateBoolean(oSrc, args) {
    args.IsValid = true;
    var searchType = $('.searchtype-list').find(":selected").text();
    if (searchType == "Boolean") {
        var searchText = $.trim($('.search-term').val());
        if ((searchText[0] == "(") && (searchText[searchText.length - 1] == ")")) {
            args.IsValid = true;
        }
        else {
            args.IsValid = false;
        }
    }
}
```
8.This code snippet from GenerateDocumentList(SearchResults searchResults, string searchTerm) function gets only our required fields from result 
```ruby
 foreach (DocumentResultInfo documentResultInfo in searchResults)
            {
                documentList.Add(new Document { FileName = documentResultInfo.FileName, HitCount = documentResultInfo.HitCount, SearchTerm = searchTerm });
            }
```
