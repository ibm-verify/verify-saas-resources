# IBM Security Verify API collections

Postman and Bruno collections for the IBM Security Verify (SaaS) REST API, with a merged OpenAPI specification. Use them to explore the API, try requests against your own tenant, and start your own integration.

Version 1.0.0.

## What is in this repository

| Path | What it is |
|---|---|
| `postman/IBM Security Verify — Complete.postman_collection.json` | Postman collection: 797 requests in 20 folders |
| `postman/IBM Security Verify — Environment.postman_environment.json` | Postman environment |
| `bruno/` | Bruno collection with the same 797 requests, and `.env.example` |
| `openapi/ibm-verify-openapi-merged.json` | OpenAPI specification (782 operations) |

## Release 1.0.0

The first release of the collections in this repository.

- **Postman and Bruno collections** with the same 797 requests in 20 folders, in the order of the IBM Verify API reference.
- **An OpenAPI specification** of 782 operations.

## What you get

- **The same structure as the API reference.** Folders follow the sidebar of the [IBM Verify API reference](https://docs.verify.ibm.com/verify/reference): a numbered folder for each heading, a subfolder for each section, then the operations. `00 Authentication` holds the token requests. `01 Users & Groups` to `19 AI Agents` follow the reference in order.
- **A saved example response and a documentation link on every request.** Requests also list the entitlements that your API client needs.
- **Request chaining.** Requests that create or list a resource store its ID in a variable, such as `user_id`, `group_id` or `policy_id`, so the next request can use it.
- **Tests on every request.** Each request checks the status code, the response format, the error format and the response time. 1,506 tests in total.
- **Automatic tokens.** Send the token request once. The token is stored and refreshed for you.
- **A safety switch for deletes.** DELETE requests are skipped unless you turn them on. See [Before you send write requests](#before-you-send-write-requests).
- **Nothing in the cloud.** Both collections are local files.

## Get started with Postman

1. Import both files from the `postman/` folder.
2. Select the **IBM Security Verify — Environment** environment.
3. Set these values:
   - `hostname`: your tenant host, for example `hostname.verify.ibm.com`. Do not include `https://`.
   - `client_id` and `client_secret`: from an API client in your tenant (**Security > API access** in the admin console). Give the client the entitlements for the requests that you want to send.
4. Send **00 Authentication > Get Access Token (Client Credentials)**.
5. Send any other request.

## Get started with Bruno

1. In Bruno, select **Open Collection** and choose the `bruno/` folder. Do not use **Import**.
2. Copy `bruno/.env.example` to `bruno/.env`. The `.env` file is not tracked by git.
3. In `.env`, set `VERIFY_HOSTNAME` (host only, no `https://`), `VERIFY_CLIENT_ID` and `VERIFY_CLIENT_SECRET`. Put each value on one line, without quotes. `.env` holds only the connection settings.
4. Select the **IBM Security Verify — Environment** environment.
5. Send any request. Bruno fetches and refreshes the token for you.

A few requests need a secret value that you supply, such as a password, a JWT assertion or a push certificate. Enter it under **Secrets** in the environment. Bruno keeps it in its own encrypted store, not in the collection and not in `.env`.

To run a set of requests from the command line, go to the `bruno/` folder and run:

```bash
bru run -r --tags=smoke --env "IBM Security Verify — Environment"
```

Bruno tags each request. `read-only` is every GET request, `destructive` is every DELETE request, and `smoke` is a short set of safe requests that is a good first test of your setup.

## Before you send write requests

Use a non-production tenant for anything that creates, changes or deletes data.

- **DELETE requests are skipped by default.** To allow them in Postman, set the collection variable `allow_destructive` to `true`. In Bruno, set `VERIFY_ALLOW_DESTRUCTIVE=true` in `.env`.
- **PUT and PATCH requests are not guarded.** Several of them replace tenant-wide settings with sample values, for example `Update Tenant Configuration`, `Update Password Policy`, the factor configurations, the first factor policy and the password vault configuration. Read the request body before you send one.
- **Replace the sample values.** Request bodies, query parameters and path values hold sample data that shows the shape of the call, for example the user name in `Create User`. Replace them with your own data before you send the request.

## Good to know

- **Some requests need an ID that no request returns.** Set it as a collection variable before you send the request. A request whose ID variable is empty sends the literal `:id` in the path.
- **Reports.** Each documented report has one request, with the report name in the path (`POST /v1.0/reports/{name}`). The reports are authentication activity, application usage, admin activity, user activity, MFA activity and adaptive access. Each report also has a `(search after)` request that returns the next batch. Set `SEARCH_AFTER` to the `sort` value of the last hit of the previous batch. A report returns 403 if your tenant or API client does not have access to it.
- **FIDO2 WebAuthn values.** The browser or a device creates them, so neither tool can generate them.
- **Application creation.** `Create Application` and `Update Application` send a `templateId` that the API reference does not list. Use a template id that your tenant offers.

## Feedback

The API changes over time, so check the [API reference](https://docs.verify.ibm.com/verify/reference) when accuracy matters. To report a problem or suggest a change, open an issue in this repository.
