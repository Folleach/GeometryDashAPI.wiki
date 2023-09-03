# GameClient

The game interacts with the server via the **http protocol**.  
There are ready-made methods of popular queries for you in the library, they are implemented in the [`GameClient`](https://github.com/Folleach/GeometryDashAPI/blob/master/GeometryDashAPI/Server/GameClient.cs) class

## Create a client

The client is created through the constructor

| Parameter | Type | Description | Default |
| --------- | ---- | ----------- | ------- |
| identifierQuery | IdentifierQuery | Represents a `uuid` and `udid` parameters of the client | null (`IdentifierQuery.Default`) |
| onlineQuery | OnlineQuery | Represents a `gameVersion`, `binaryVersion`, `gdw` and `secret` parameters of the client | null (`OnlineQuery.Default`) |
| network | Network | The class that allows you to make http requests to the server<br />[Learn more](#network) | null (`new Network()`) |

### Default

To interact with the official game server

```cs
var client = new GameClient();
```

### Custom game server

```cs
var server = new GameServer(
    network: new Network(server: "http://game.gdpseditor.com/server")
);
```

## Response

Any method you call will return `ServerResponse<T>`.  
`T` is response for your request;  
`ServerResponse` is a container for any Geometry Dash responses  
The fields are contained inside
| Field | Type | Description |
| ----- | ---- | ----------- |
| HttpStatusCode | [HttpStatusCode](https://learn.microsoft.com/ru-ru/dotnet/api/system.net.httpstatuscode?view=net-6.0) | HTTP response code, 200 when everything is ok, 404 when something is not found... etc |
| GeometryDashStatusCode | int | GeometryDash response code, 0 when everything is ok and not 0 when there are errors.<br />Errors can be unique to each method that mean something. The most frequent `-1` |

There are also contains 2 methods
| Method | Return type | Description |
| ------ | ----------- | ----------- |
| Get**Result**OrDefault | `T` of `ServerResponse<T>` | Return a deserialized response or `null`, if there are error appears |
| Get**Raw**OrDefault | string | Return body from http response or `null`, if there are error appears |

### Check response to error

Thus, your code can check the response to an error in at least two ways
```cs
var client = new GameClient();
var response = client.SearchUserAsync("user name");

// first way: check an error code
if (response.GeometryDashStatusCode != 0)
    return $"There is an error. Code '{response.GeometryDashStatusCode}'");

// second way: check a response content
var content = response.GetResultOrDefault();
if (content == null)
    return "There is no content in response";
```

### Get content from response

If everything is fine, you can get a response using [`GetResultOrDefault`](#response)

```cs
var response = await client.SeachUserAsync("...");
var content = response.GetResultOrDefault();
```

### Pages

For some answers there is information about the pages

```cs
var page = content.Page;
```

There are fields exists

| Field | Type | Description |
| ----- | ---- | ----------- |
| RangeIn | int | The left border in the list (known as `skip`) |
| RangeOut | int | The right border in the list |
| CountOnPage | int | Number of received list items (known as `take`) |
| TotalCount | int | Total elements in the list |

![pages](https://github.com/Folleach/GeometryDashAPI/assets/32067915/a46ab3d0-2cc5-4569-98ab-446f6ec056c9)

Also has method `HasPage(int page)`  
To check if there are further pages or not  

### Console example

Here is an example of a console application using a `GameClient`

```cs
using GeometryDashAPI.Server;
using System;
using System.Threading;
using System.Threading.Tasks;
using GeometryDashAPI.Server.Responses;

namespace Examples;

internal static class Program
{
    internal static async Task Main(string[] args)
    {
        var cts = new CancellationTokenSource();
        Console.CancelKeyPress += (_, _) => cts.Cancel(); // for "Ctrl + C" in console

        try
        {
            var client = new GameClient();
            var page = 0;
            LevelPageResponse content = null;
            while (content == null || content.Page.HasPage(page))
            {
                if (cts.Token.IsCancellationRequested)
                    break;
                await Task.Delay(TimeSpan.FromSeconds(3), cts.Token); // to avoid DOS
                var response = await client.GetFeaturedLevelsAsync(page);
                if (response.GeometryDashStatusCode != 0)
                {
                    Console.WriteLine($"error in page: {page}, status code: {response.GeometryDashStatusCode}");
                    break;
                }

                content = response.GetResultOrDefault();
                Console.WriteLine($"{new string('=', 8)}page {page}{new string('=', 8)}");
                foreach (var level in content.Levels)
                    Console.WriteLine($"{level.Name}: {level.Likes}");
                page++;
            }
        }
        catch (OperationCanceledException)
        {
        }
        Console.WriteLine(cts.IsCancellationRequested ? "cancelled" : "done");
    }
}
```

## Methods

### Search user

```cs
var user = await client.SearchUserAsync("user name");
```

### Get user account

```cs
var account = await client.GetAccountAsync(accountId: 71);
```
You can get the `accountId` from the [user search](#search-user)

```cs
var user = await client.SearchUserAsync("user name");
if (user.GeometryDashStatusCode != 0)
    Console.WriteLine("error when searching for a user");
var account = await client.GetAccountAsync(user.GetResultOrDefault().User.AccountId);
```

### Get account comments

```cs
var response = await client.GetAccountCommentsAsync(accountId: 71, page: 0);
foreach (var comment in response.GetResultOrDefault().Comments)
    Console.WriteLine($"{comment.Date}: {comment.Comment}");
```

### Login

```cs
var response = await client.LoginAsync("user", "password");
var login = response.GetResultOrDefault();
```

### Get your levels

See [Login](#login) for get `login` field

```cs
var levelsPage = await client.GetMyLevelsAsync(new PasswordQuery(login.AccountId, "password"), login.UserId, 0);
```

### Download level

```cs
var levelResponse = await client.DownloadLevelAsync(id: 29441648);
```

So that you can edit the blocks and colors of the level, you need to create a `Level`

```cs
var level = new Level(levelResponse.GetResultOrDefault().Level.LevelString, compressed: true);
```

[Learn more](https://github.com/Folleach/GeometryDashAPI/wiki/Levels)

### Send message

```cs
var senderAccountId = 71;
var receiverAccountId = 100;
var message = new Message()
{
    Subject = "Hello",
    Body = "How are you? ^_^"
};

var result = await client.SendMessageAsync(
    new PasswordQuery(senderAccountId, "sender-password"),
    receiverAccountId,
    message
);

```

### Get messages

```cs
var messages = await client.GetMessagesAsync(new PasswordQuery(accountId: 71, "password"), page: 0);
```

### Read message content

```cs
var content = await client.ReadMessageAsync(new PasswordQuery(accountId: 71, "password"), messageId: 123);
```

You can get the `messageId` from `GetMessageAsync` method

# Network

The [`Network`](https://github.com/Folleach/GeometryDashAPI/blob/master/GeometryDashAPI/Server/Network.cs) class represents interaction over the http protocol

You can create `Network` like this
```cs
var network = new Network(server, httpClientFactory, responseFilter);
```

| Parameter | Type | Description | Default |
| --------- | ---- | ----------- | ------- |
| server    | string | The base url to the server to which requests will be sent | http://www.boomlings.com/database |
| httpClientFactory | IFactory\<HttpClient\> | A factory for creating http clients, with which you can configure timeouts, headers, and so on<br />[Learn more](#your-own-http-factory) to create your own http client factory | null ([DefaultHttpClientFactory](https://github.com/Folleach/GeometryDashAPI/blob/master/GeometryDashAPI/Factories/DefaultHttpClientFactory.cs)) |
| responseFilter | Func<string, bool> | Useless feature for manually filtering the response (For example, if suddenly cloudflare gives you html) | null |

## Your own http factory

```cs
using System;
using System.Net.Http;

public class YourHttpFactory : IFactory<HttpClient>
{
    public HttpClient Create()
    {
        return new HttpClient()
        {
            Timeout = TimeSpan.FromSeconds(20),
        };
    }
}
```