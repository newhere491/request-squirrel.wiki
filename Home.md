# Welcome to the request-squirrel wiki!

**SqRequest** is a VC:MP plugin that enables asynchronous HTTP requests from Squirrel scripts. You can use it to fetch APIs, send JSON data, or communicate with web services, all without blocking your server.

---

## Event: `Request_OnResponse`

This global function will be triggered automatically when a request is completed.

### Signature

```squirrel
function Request_OnResponse(tag, url, statusCode, response)
```

### Parameters

| Name         | Type    | Description                              |
| ------------ | ------- | ---------------------------------------- |
| `tag`        | string  | Custom identifier for this request       |
| `url`        | string  | The URL that was requested               |
| `statusCode` | integer | HTTP status code (e.g., 200, 404, 500)   |
| `response`   | string  | Raw response body returned by the server |

---

## Available Request Types

| Request Type | Function             |
| ------------ | -------------------- |
| GET          | `SqRequest.GET()`    |
| POST         | `SqRequest.POST()`   |
| PUT          | `SqRequest.PUT()`    |
| DELETE       | `SqRequest.DELETE()` |

Each of these returns a `Request` object that supports chaining.

---

## Request Object Functions

| Function                              | Description                                  |
| ------------------------------------- | -------------------------------------------- |
| `setURL(string url)`                  | Sets the target URL                          |
| `setHeader(string key, string value)` | Adds a custom HTTP header                    |
| `setBody(string content)`             | Sets the body (for POST/PUT)                 |
| `setTag(string tag)`                  | Attaches an identifier to track this request |
| `send()`                              | Sends the request asynchronously             |

---

## Sample Code

```squirrel
function onScriptLoad()
{
    // Creating a GET Request
    SqRequest.POST()
        .setURL("https://example.com")
        .setTag("get-request")
        .send();

    // Creating a POST Request
    SqRequest.POST()
        .setURL("https://httpbin.org/post")
        .setHeader("Content-Type", "application/json")
        .setBody("{\"username\": \"umar\"}")
        .setTag("post-request")
        .send();
}

function Request_OnResponse(tag, url, statusCode, response)
{
    print("Request Finished!");
    print("Tag: " + tag);
    print("URL: " + url);
    print("Status: " + statusCode);
    print("Response: " + response);
}
```

## Notes

- You must define `Request_OnResponse` to receive responses.
- All requests run in background threads, so they won't lag your server.
- Use `.setTag()` to identify which request a response belongs to.

---
