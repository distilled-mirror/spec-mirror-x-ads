# Making Authenticated Requests

> How to make authenticated X Ads API requests over HTTPS using OAuth 1.0a, including Twurl setup, HTTP verbs, in-line parameters, and URL encoding rules.

Accessing the X Ads API endpoints requires your application to send authenticated web requests securely using TLS to [https://ads-api.x.com](https://ads-api.x.com).

> [!WARNING]
>
> **OAuth 1.0a is disabled for newly created apps** and is scheduled to be retired on **March 31, 2027**. Newly created apps must authenticate Ads API requests with [OAuth 2.0](https://docs.x.com/fundamentals/authentication/oauth-2-0/authorization-code.md) (`Authorization: Bearer <access_token>`) using the `ads.read` and `ads.write` scopes. Existing apps with OAuth 1.0a enabled can continue using it until March 31, 2027 — see [Migrate from OAuth 1.0a to OAuth 2.0](https://docs.x.com/fundamentals/authentication/oauth-2-0/oauth-1-0a-token-exchange.md#ads-api) to move existing users without requiring re-authorization.

The following sections will provide an overview of making authenticated API requests, setting up [Twurl](https://github.com/twitter/twurl#getting-started) to interact with the API, and extending your application to support OAuth 1.0a and make requests against your Ads account.

## Requirements

Before making authenticated requests to the X Ads API, you will need:

* an [approved developer account](https://docs.x.com/resources/fundamentals/developer-portal.md)
* an application that has been [approved for Ads API](https://docs.x.com/x-ads-api/introduction.md) access
* API key and secret obtained through the [app management UI](https://docs.x.com/resources/fundamentals/developer-apps.md) and
* [access tokens](https://docs.x.com/resources/fundamentals/authentication#obtaining-access-tokens-using-3-legged-oauth-flow) for a user with access to a X Ads account

## Using the API

The Advertising API is accessed on [https://ads-api.x.com](https://ads-api.x.com). The [standard REST API](https://developer.x.com/en/docs/x-api/v1/tweets/post-and-engage/overview), and the Advertising API can be used together with the same client app. The Advertising API enforces HTTPS, therefore attempts to access an endpoint with HTTP will result in an error message.

The Ads API outputs JSON. All identifiers are strings and all strings are UTF-8. The Advertising API is [versioned](https://docs.x.com/x-ads-api/fundamentals/versioning.md) and the version is specified as the first path element of any resource URL.

`https://ads-api.x.com/<version>/accounts`

## HTTP verbs & typical response codes

There are four HTTP verbs used in the Ads API:

* **GET** retrieves data 
* **POST** creates new data, such as campaigns
* **PUT** updates existing data, like line items
* **DELETE** removes data.

While deletions are permanent, deleted data can still be viewed from most GET-based methods by including an explicit `with_deleted=true` parameter when asking for the resource. Otherwise, deleted records will return an HTTP 404.

A successful request will return an HTTP 200-series response along with the JSON response representing the object when creating, deleting, or updating a resource.

When updating data with HTTP PUT, only the specified fields will be updated. You can un-set an optional value by specifying the parameter with an empty string. As an example, this group of parameters would unset any already specified `end_time`: `&end_time=&paused=false`.

See [Error Codes & Responses](https://docs.x.com/x-ads-api/fundamentals/error-codes-and-responses.md) for more details on error responses.

## In-line parameters

Most resource URLs feature one or more in-line parameter. Many URLs also take explicitly declared parameters on the query string or, for POST or PUT requests, in the body.

In-line parameters are denoted with a pre-pended colon (”:”) in the **Resource Path** section of each resource. For example, if the account you were working on were identified as `"abc1"` and you were [retrieving the campaigns associated with an account](https://docs.x.com/x-ads-api/campaign-management/reference.md#campaigns), you would access that list by using the URL `https://ads-api.x.com/6/accounts/abc1/campaigns`. By specifying the in-line `account_id` parameter described in the resource URL (`https://ads-api.x.com/6/accounts/:account_id/campaigns`), you’ve scoped the request to objects associated only with that account.

## Using access tokens

The X Ads API uses signed HTTPS requests to validate an application’s identity and also obtain the permissions granted to the end-user that the application is making API request on behalf of, represented by the user's access token. All HTTP calls to the Ads API must include an Authorization request header (using OAuth 1.0a) over the HTTPS protocol.

You will need to add support to generate OAuth 1.0a Authorization request headers to your application to integrate with the X Ads API. However, due to the complexity of generating signed requests, we strongly recommended that partners use an existing library that either supports the X API or implements OAuth 1.0a request handling - here is a list of [recommended OAuth libraries](https://docs.x.com/resources/fundamentals/authentication#oauth-1-0a-2) and [authentication code samples](https://docs.x.com/resources/fundamentals/authentication#oauth-1-0a-2).

Note we can assist partners that encounter authentication errors when using a known library but cannot support custom OAuth implementations.

## HTTP & OAuth

Like X REST API v1.1, the Advertising API requires the use of both [OAuth 1.0A](https://docs.x.com/resources/fundamentals/authentication) and HTTPS. API keys can be obtained through the [app management console](https://docs.x.com/resources/fundamentals/developer-apps.md). Access tokens must also be used to represent the “current user.” The current user is a X account with advertising capabilities.

It is strongly recommended that partners use an OAuth library, rather than writing your own. We can support debugging when using a known library, but cannot if you roll your own OAuth implementation. See the [libraries](https://docs.x.com/resources/fundamentals/authentication#oauth-1-0a-2) that you can use.

The API is strict with HTTP 1.1 and OAuth. Ensure that you’re [encoding reserved characters](https://tools.ietf.org/html/rfc3986#section-2.2) appropriately within URLs and POST bodies before preparing OAuth signature base strings. The Advertising API in particular uses ”:” characters when specifying time and ”,” characters when providing a collection of options. Both characters are among this reserved set:

| Symbol | URL Encoded |
| :- | :- |
| ! | %21 |
| # | %23 |
| \$ | %24 |
| & | %26 |
| ' | %27 |
| ( | %28 |
| ) | %29 |
| \* | %2A |
| + | %2B |
| , | %2C |
| / | %2F |
| : | %3A |
| ; | %3B |
| = | %3D |
| ? | %3F |
| @ | %40 |
| \[ | %5B |
| ] | %5D |

## Making your first API request with Twurl

X helps maintain a command-line tool, [Twurl](https://developer.x.com/en/docs/tutorials/using-twurl), that supports OAuth 1.0a authorization headers as an alternative to [cURL](https://en.wikipedia.org/wiki/CURL). Twurl provides a simple way of making authenticated API requests and exploring the Ads API before adding authentication to your application.

After [installing and authorizing Twurl](https://github.com/twitter/twurl#getting-started), you can quickly generate access tokens and make authenticated requests to the Ads API.

```bash theme={null}
twurl -H "ads-api.x.com" "/5/accounts/"
```

Take some time to get familiar with Twurl and the API by following this [step-by-step](https://docs.x.com/x-ads-api/campaign-management/reference.md#creating-a-campaign-step-by-step) tutorial for creating a campaign through the API.

## Testing with Postman

For those who are not familiar with a command-line tool, we also provide a Postman collection for the X Ads API endpoints.

[Postman](https://www.getpostman.com/products) is one of the most popular API development tools that exist in the industry nowadays. It’s an HTTP client that has a great user interface that lets you make a complex API request easier and increases productivity.

To install Postman and start using the Ads API Postman collection, please see our [set up guide](https://github.com/xdevplatform/postman-twitter-ads-api#installation).

Run in Postman

### Extending your application to make authenticated requests

After getting familiar with making requests to the Ads API using Twurl, it is time to add support to create OAuth 1.0a authentication headers to your application.

[OAuth 1.0a](https://docs.x.com/resources/fundamentals/authentication) authentication headers include information that verifies both the application’s and user's identity as well as prevents tampering with the request. Your application will need to create a new Authorization header for each API request. Many languages have open source libraries that support creating this authorization header to make API requests to X.

Here are some examples using C#, PHP, Ruby, and Python - [code samples](https://docs.x.com/resources/fundamentals/authentication#oauth-1-0a-2).

## Custom implementation

There are some scenarios that require implementing OAuth 1.0a authentication without the support of an open-source library. [Authorizing a request](https://docs.x.com/resources/fundamentals/authentication#authorizing-a-request) provides detailed instructions for implementing support for creating the Authorization header. We strongly recommend using a community-supported library.

General outline:

1. Collect 7 key/value pairs for the header - starting with oauth\_
2. Generate an [OAuth 1.0a HMAC-SHA1 signature](https://docs.x.com/resources/fundamentals/authentication#creating-a-signature) using those key/value pairs
3. Build the [Authorization header](https://docs.x.com/resources/fundamentals/authentication#authorizing-a-request) using the above values
