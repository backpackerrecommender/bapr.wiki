## Technical Report

###  1.  	Introduction
The purpose of ”Backpacker Recommender” application is to help the backpackers who travel a lot through foreign countries, often get lost or don't know how to get around in an unfamiliar place. [1]
The user has the posibility to create an account. He/she can specify his/her interests, preferred cuisines and if needs a wheelchair. All this information will be used when we are searching for places. The application can be accessed from the following address:  http://54.201.108.24:81/Bapr

![](https://github.com/backpackerrecommender/bapr/blob/master/mock-ups/tehnical_report_images/userPreference.jpg)

user: test@test.ro
password: qwertyu

The application offers the user possibility to choose if he/she wants to search restaurant/hospitals/hotels/shops/museums nearby its current location or another selected city.
The application offers the posibility to monitor the travel progress. This includes the places visited by the user. User can also mark a location as favourite.

![](https://github.com/backpackerrecommender/bapr/blob/master/mock-ups/tehnical_report_images/searchPage.jpg)

### 2. Used technologies
#### 2.1  Web API
Asp.Net Web API is a framework for building HTTP services that can be consumed by a broad range of clients including browsers, mobiles, iphone and tablets. It is very similar to ASP.NET MVC since it contains the MVC features such as routing, controllers, action results, filter, model binders, IOC container or dependency injection. But it is not a part of the MVC Framework. It is a part of the core ASP.NET platform and can be used with MVC and other types of Web applications like Asp.Net WebForms. It can also be used as an stand-alone Web services application.[2]
In order to create the specification of the API we used RAML[3] because it offers a simple and intuitive way to describe the resources, methods, parameters and responses. The API will be accessed using the following methods:

*	/Locations/Get?text=”park”&&latitude=42.6574&&longitude=23.5643&&userEmail=””
*	/Hospitals/GetAllHospitalsNearby?latitude=42.6574&&longitude=23.5643&&userEmail=””
*	/Hotels/GetByCoordinates?latitude=42.6574&&longitude=23.5643&&userEmail=””
*	/Museums/GetMuseumsNearby?lat=42.6574&&lng=23.5643&&userEmail=””
*	/Restaurants/GetRestaurantsNearby?lat=42.6574&&lng=23.5643&&userEmail=””
*	/Shops/GetShopsNearby?lat=42.6574&&lng=23.5643&&userEmail=””
*	/UserPreference/GetUserPreference?user=”email1@gmail.com”
*	/UserPreference/SaveUserPreference?user=”email1@gmail.com”&&userPreference=”{’needWheelchair’ : ’true’}”

#### 2.2  Data sources
The data sources that we will use are listed below. They can provide information about major points of interest for the user by their SPARQL endpoints. The namespace “geo” enables us to search by location latitude and longitude. This fulfills a major need of the application, since all the searches are based on geographical coordinates or based on the id of a resource.
*	DBPedia
*	LinkedGeoData

#### 2.3  BrightstarDB
BrightstarDB is a native .NET NoSQL semantic web database. It can be used as an embedded database or run as a service.
BrightstarDB supports the W3C RDF and SPARQL 1.1 Query and Update. standards, the data model stored is triples with a graph context (often this is called a quad store). [4]
The RDF Client API provides a simple set of methods for creating and deleting stores, executing transactions and running queries. It should be used when the application needs to deal directly with RDF data. An RDF Client can connect to an embedded store or remotely to a running BrightstarDB instance. [5]

The BrightstarDB Entity Framework is a powerful and simple to use technology to quickly build a typed .NET domain model that can persist object state into a BrightstarDB instance.To use this you create a set of .NET interfaces that define the data model. The BrightstarDB tooling takes these definitions and creates concrete implementing classes. These classes can then be used in an application. The flexibility of the underlying storage makes evolving the model very easy and straight forward. BrightstarDB is optimized for associative data which provides a high performance when working with objects. As this is a fully typed domain model it also provides LINQ and OData support. [6]

BrightstarDB is used to keep users preferences and the travel progress. See below a sample from the application that shows how the preferred/visited location is saved :

                var marker = ctx.Locations.Create();
                marker.name = markedLocation.name;
                marker.latitude = markedLocation.latitude;
                marker.longitude = markedLocation.longitude;
                marker.attributes = markedLocation.attributes;
                if(type == "fav")
                   marker.IsFavorite = markedLocation.IsFavorite;
                else
                   marker.IsVisited = markedLocation.IsVisited;
                usr.MarkedLocations.Add(marker);


#### 2.4  dotNetRdf

SPARQL is the standard query language for the Semantic Web and can be used to query over large volumes of RDF data. dotNetRDF provides support for querying both over local in-memory data using it's own SPARQL implementation and for querying remote data using SPARQL endpoints or through other stores SPARQL implementations. [7]
In our application we use dotNetRdf for doing sparql queries to http://dbpedia.org/sparql and http://linkedgeodata.org/sparql.

The query from Fig 3 will retrieve restaurants from DBpedia, which have the cuisine  selected by the user. The search returns places existing in an area of 55 kilometers around.

![](https://github.com/backpackerrecommender/bapr/blob/master/mock-ups/tehnical_report_images/dbpediaQuery.jpg)

The query from Fig 4 will retrieve hotels from LinkedGeoData. If the user specified that he needs wheelchair, then the query will return only the hotels that are  wheelchair accessible. The search returns places existing in an area of 55 kilometers around.

![](https://github.com/backpackerrecommender/bapr/blob/master/mock-ups/tehnical_report_images/linkedgeodataQuery.jpg)

#### RDFS Reasoner
RDFS is an RDF vocabulary for expressing schemas for RDF data specified by the W3C. It allows for the definition of class and property hierarchies and specifying things like the domains and ranges of properties. We provide both a StaticRdfsReasoner which has to be initialised with one/more schemas and uses only those to make inferences and a RdfsReasoner which is dynamic in that every Graph you apply reasoning to can extend the set of rules that the reasoner uses. [8]
The RDFS reasoner does not apply the full range of possible RDFS based inferencing but does do the following:
*	Asserts additional type triples for anything which has a type which is a sub-class of another type
*	Asserts additional triples where the property (predicate) is a sub-property of another property
*	Asserts additional type triples based on the domain and range of properties. [8]

#### 2.5  Schema.org and RDFa

Schema.org vocabulary can be used with many different encodings, including RDFa, Microdata and JSON-LD. These vocabularies cover entities, relationships between entities and actions, and can easily be extended through a well-documented extension model. [9]
We use schema.org construct when we display options for searching. A sample from the application can be seen below:

![](https://github.com/backpackerrecommender/bapr/blob/master/mock-ups/tehnical_report_images/categoryOptions.jpg)

We use geo microformat for keeping user coordinates as it is shown below:

![](https://github.com/backpackerrecommender/bapr/blob/master/mock-ups/tehnical_report_images/geodata.jpg)

In  Contact page  we use vCard for describing the contact details about application developers. An sample can be observed in the image below:

![](https://github.com/backpackerrecommender/bapr/blob/master/mock-ups/tehnical_report_images/vCard.jpg)

#### 2.6  Google Maps API
Google Maps API is used to geographically represent the places searched by the user and also to extract his current position.
We also used „Place Autocomplete” [10] service providing autocomplete functionality for text-based geographic searches.
 

### 3. Bibliography

1.	http://profs.info.uaic.ro/~busaco/teach/courses/wade/projects/
2.	http://www.dotnet-tricks.com/Tutorial/webapi/VG9K040413-What-is-Web-API-and-why-to-use-it-?.html
3.	https://www.mulesoft.com/platform/api/api-designer
4.	https://brightstardb.readthedocs.org/en/latest/Concepts/
5.	https://brightstardb.readthedocs.org/en/latest/RDF_Client_API/#rdf-client-api
6.	http://brightstardb.readthedocs.org/en/latest/Getting_Started/
7.	https://bitbucket.org/dotnetrdf/dotnetrdf/wiki/UserGuide/Querying%20with%20SPARQL
8.	https://bitbucket.org/dotnetrdf/dotnetrdf/wiki/UserGuide/Inference%20and%20Reasoning
9.	https://schema.org
10.	https://developers.google.com/places/web-service/autocomplete
11.	http://profs.info.uaic.ro/~busaco/teach/courses/wade/web-film.html
