If we don't configure Keycloak properly we will face some errors in the application. In this guide there will be some common and known issues.

## Invalid Client Credentials
You must make sure the credentials provided by the Keycloak's UI is matching with the `systemParams.properties` or environment variable.

`keycloak.clientSecret` property or `KEYCLOAK_CLIENT_SECRET` env variable

## Entando App client is public
In order to validade the token and to make some user operations, the client for Entando App (Backend) must be `confidential` and must have `Service Account Roles` enabled with the proper roles attached.

## Standard Flow disabled
To Entando App be able to authenticate the user by redirecting him to the Keycloak UI (then get redirected back), you must enable the `Standard Flow` in the **confidential** client details page `Standard Flow Enabled`

## Realm doesn't exist
If you navigate to the login and see a Keycloak `NOT FOUND` page, probably you configured the realm name incorrectly. Please check the `systemParams.properties` if the realm match.

## Entando App Client doesn't exist
If you try to login and are redirected to the Keycloak page with this message `Client not found`, that means you probably inserted the wrong client_id in the `systemParams.properties` or env variable.

`keycloak.clientId` property or `KEYCLOAK_CLIENT_ID` env variable


## Entando App Client doesn't have roles to manage users
In order to validade the token and to make some user operations, the client for Entando App (Backend) must be `confidential` and must have `Service Account Roles` enabled with the proper roles attached. At least the roles below must be attached to the client:

* `realm-management`/`manage-users`
* `realm-management`/`query-users`
* `realm-management`/`view-users`