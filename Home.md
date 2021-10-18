_Note on 10/17/2021: Performance improvement has not yet begun_


This project was set up to demonstrate the difference between two methods of storing collections in a Redis cache.
In this example, we are imagining that we have a list of television Episodes which we would like to group by creator.

1. Storing a hash of keys, which are keys to the object's properties.
    * These properties are stored in another hash
2. Storing a hash of serialized objects in a key

TDLR: The first strategy is slow, but there could be a bottleneck regarding serialization

To set up the tests, you will need an appSettings.json file in the folder C:\RedisPlay.  For security purposes, I have put */appSettings.json" in the gitignore, opting for an external file.

To get you connected, we need to know a few things:
1. The connection string to your redis database
2. The Username and Password to the selected database
3. The port hosting your redis database

The appSttings.json file must have the following structure:
`{
  "AppSettings": {
    "RedisPort": "",
    "TimerOutputFile": ""
  },
  "ConnectionStrings": {
    "redis": ""
  },
  "Credentials": {
    "Redis": {
      "User": "",
      "Password": ""
    }
  }
}`

Once the test are ran, the results will be appended to a csv file specified in the appSettings.json file under AppSettings:TimerOutputFile

Please make sure that your computer has access to this file.

Coming soon:
1. Performance enhancements and profiling
2. Refactoring
3. Moving the test helper classes into a nuget package

Thanks for checking out my little experiment!