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