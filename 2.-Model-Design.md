# RESTful API
The RESTful API is accessible from our server, because we have it as a public API. The main idea for it is for clients to be able to extract information from our database. The client should be able to get  list all jobs, locations, programming languages, and companies, as well as retrieve them by searching IDs. Following is the documentation for listing and retrieving. Currently, the data is being accessed from JSON files in our repo. The next step would be add model logic to the methods responsible for our GET endpoints


### List all jobs [GET]
Jobs [/job]
Response 200 (application/json)
     [{
                "id": 1, 
                "title": "Web Developer", 
                "locationID": 1, 
                "companyID": 1, 
                "languageID": 1, 
                "skillsetID": 1, 
                "description":"something", 
                "link": "some link"       
            }
     ]
###Retrieve a job [GET]
Job [/job/{id}]
Response 200 (application/json)
     Body
            {
                "id": 1, 
                "title": "Web Developer", 
                "locationID": 1, 
                "companyID": 1, 
                "languageID": 1, 
                "skillsetID": 1, 
                "description": "something", 
                "link": "some link"
            }
Response 404
     Header   
            Content-type: application/json
    Body    
            {"error": "Item does not exist"}

Locations
### List all Location [GET]
Locations [/location]
Response 200 (application/json)
    [{
                "Location_ID" : 1
                "Location": "Austin, TX",
                "Location_description" : "A great city to live in",
                "Location_image" : "http://www.seesawaustin.com/wp-content/uploads/2014/07/Austin-jobs.jpg"          	
        	},{
                "Location_ID" : 2
        	    "Location": "Seattle, WA",
                "Location_description" : "A big city",
                "Location_image" : "http://upload.wikimedia.org/wikipedia/commons/2/2f/Space_Needle002.jpg"          	
 	}]
###Retrieve a location [GET]
Location [/location/{id}]
Response 200 (application/json)
 	Body
        	{
                "Location_ID" : 1
                "Location": "Austin, TX",
                "Location_description" : "A great city to live in",
                "Location_image" : "http://www.seesawaustin.com/wp-content/uploads/2014/07/Austin-jobs.jpg"           	
        	}
 Response 404
     	Header
	            Content-type: application/json
	     Body
	            {"error" :  "Item does not exist."}

Languages
### List all Languages [GET]
Languages [/language]
Response 200 (application/json)
    [{
                "Language_ID" : 1,
                "Language_Name" : "java",
                "Language_description" : "multi platform",
                "Language_image" : "link"
    	},{
                "Language_ID" : 2,
                "Language_Name" : "python",
                "Language_description" : "snake",
                "Language_image" : "link"
  	}]
###Retrieve a language [GET]
Language [/language/{id}]
Response 200 (application/json)
    Body
        	{
                "Language_ID" : 1,
                "Language_Name" : "java",
                "Language_description" : "muti platform",       
                "Language_image" : "link"    	
        	} 	
 Response 404
     	Header
	            Content-type: application/json
	     Body
	            {"error" :  "Item does not exist."}

Company
### List all Companies [GET]
Companies [/company]
Response 200 (application/json)
    [{
                "Company_ID": 1,
                "Company_Name": "Google",
                "Company_description" : "Search engine",
                "Company_image" : "http://www.google.com/doodle4google/images/splashes/featured.png"           	
        	},{
                "Company_ID": 2,
                "Company_Name": "Oracle",
                "Company_description" : "Database"
                "Company_image" : "http://192.95.57.65/wp-content/uploads/2014/07/logo-oracle.jpg"       	
   	}]
###Retrieve a company [GET]
Company [/company/{id}]
Response 200 (application/json)
 	Body
        	{
                "Company_ID": 1,
                "Company_Name": "Google",
                "Company_description" : "Search engine",
                "Company_image" : "http://www.google.com/doodle4google/images/splashes/featured.png"    	
        	}
 Response 404
     	Header
	            Content-type: application/json
	     Body
	            {"error" :  "Item does not exist."}

Skillset
### List all skills [GET]
Skillsets [/skillset]
Response 200 (application/json)
    [{
                "Skillset_ID" : 1,
           	 "Skillset": "Spring, J2EE, Hibernate",
                "Skillset_description" : "Spring, J2EE, Hibernate",
    	 },{
                "Skillset_ID" : 2,
                "Skillset": "Mobile computing",
                "Skillset_description" : "Mobile computing, IOS, Andriod",
    }]
###Retrieve a skillset [GET]
Skillset [/skillset/{id}]
Response 200 (application/json)
 	Body
        	{
                "Skillset_ID" : 1,
                "Skillset": "Spring, J2EE, Hibernate",
                "Skillset_description" : "Spring, J2EE, Hibernate",
        	} 	
 Response 404
     	Header
	            Content-type: application/json
	
