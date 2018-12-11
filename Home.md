# Simple demonstration creating a file using Azure File Services via REST Call.
this Version is based on the demo in https://github.com/Azure-Samples/storage-dotnet-rest-api-with-auth.git and uses the Shared Key authorization.

Create is implemented on Version 2018-03-28

It deals with Issues when using the demo to Create a file on a File Service. The PUT call is optimized and working.
Unit Tests are integrated using a Repository for the HttpClient to fake calls as you like.

Sources used and Links to documentation are to be found in the comments of the code.