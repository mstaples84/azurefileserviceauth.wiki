# Set up

To set up the test to run,

1) copy your account name, access key and uri path to the constants located in the unit test
SimpleAzureFileServiceDemoTests.FileServiceTests.cs

`       const string accountName = "YOURACCOUNTNAME";
        const string accessKey = "YOURACCESSKEY";
        const string uripath = "https://ACCOUNTNAME.file.core.windows.net/CONTAINER/FILE";`

2) If you want to test live, you need to use the HttpClientRepo of SimpleAzureFileServiceDemo.Repositories

Fake:

`var repo = new FakeHttpClientRepo(respAction);`

Live:

`var repo = new HttpClientRepo();`

You're done, It should now create an empty, 0 Byte file on Azure.

For more details see my blog: [http://staplessoftware.com/authorizing-azure-file-service-create-file-example](http://staplessoftware.com/authorizing-azure-file-service-create-file-example)