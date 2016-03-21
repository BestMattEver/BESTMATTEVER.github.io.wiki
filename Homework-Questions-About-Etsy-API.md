##How do I make API requests?
####What is the base URL for all requests?
The base url for making a call to the Etsy API is:
    https://openapi.etsy.com/v2/listings/

The example given in the API documentation (at: https://www.etsy.com/developers/documentation/getting_started/api_basics) is:

    https://openapi.etsy.com/v2/listings/active?api_key={YOUR_API_KEY}

but this specifically gets the most recent active listings, and has no API key inserted. 

####Are there any headers or query parameters required?
you need an API key to get access to the API and even then its only to public information about projects and not user data. you also need to use HTTPS instead of HTTP. a request with HTTP in the head will return a '400: bad request' error.
####What kind of response should I expect?
You will get a response in either JSON or JSONP. JSON is the default and will be used if you dont specify you want JSONP. which is fine because i'm not even sure what JSONP is exactly. 

each call will get a response with the data requested and some meta-data about the response. it'll look like this:

    {
         "count":integer,
         "results": [
             { result object }
         ],
         "params": { parameters },
         "type":result type
    }

'results' is the thing we're most interested in. its an array of results that fit the criteria of our call. 
'count' is the number of total results we could get from etsy. There is a way to get more results using 'pagnation' information about which is located in the documentation mentioned above. 
'type' is what the results are and 'params' are what we initially asked for. in case we forgot. 

this is also a really good resource for navigating the data in the Etsy API:
    https://www.etsy.com/developers/documentation/getting_started/resources
 
##How does the API handle authentication?
####Do I need to authenticate? with user credentials?
It seems you only need an API key to get access to projects, but you'll need an 'OAuth access token' to write to etsy (ie: set up a new project to sell?) and view private user data.
####What can I do with an unauthenticated request?
It seems like you can view projects and their details and images. 
###How can I authenticate my request? (what methods)
you can sign up for a provisional API key at the website (here: https://www.etsy.com/developers/documentation/getting_started/register ), but there is a longer more involved process for getting yourself an OAuth access token.
##What Resource in the API represents...
####an individual product?
in the Etsy API an indivigual product is called a 'Listing' and it has users, stores, collections etc associated with it. you can get sorted and curated listings with special api methods denoted on these two pages:

    https://www.etsy.com/developers/documentation/reference/listing
    https://www.etsy.com/developers/documentation/getting_started/merchandising

Also, again, this is the url to call in order to get the listing:

    https://openapi.etsy.com/v2/listings

####a group or collection of products?
Collections of products are called treasuries. 
####images associated with a product?
my anwser here
####sizes and colors for a product?
my anwser here
#####What actions and endpoints exist for each of these Resources?
my anwser here
#####What parameters do each endpoint require or accept?
my anwser here
##What fields are returned for each Resource, specifically:
####an individual product?
my anwser here
####a group or collection of products?
my anwser here
####What additional fields can be requested for each?
my anwser here
