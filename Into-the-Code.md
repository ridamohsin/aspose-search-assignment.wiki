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
**On Page Load**    
 1. The Drop Down List is populated on the initial page load and gets the values of available search types     

    `protected void Page_Load(object sender, EventArgs e)
        {
            List<string> list = Helpers.UIBasedUtility.GetSearchTypesData();
            //populate drop down with search types on initial pageload
            if (!IsPostBack)
            {
                SearchTypeDropDownList.DataSource = from i in list
                                                    select new ListItem()
                                                    {
                                                        Text = i,
                                                        Value = i
                                                    };
                SearchTypeDropDownList.DataBind();
                searchType = Helpers.CommonValues.SimpleSearch;
            }


        }`

