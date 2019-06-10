If we don't configure Keycloak properly we will face some errors in the application. In this guide there will be some common and known issues.

## Invalid Client Credentials


## Entando App client is public
In order to validade the token and to make some user operations, the client for Entando App (Backend) must be `confidential` and must have `Service Account Roles` enabled with the proper roles attached.

## Entando Public client is Confidential



## Realm doesn't exist
If you navigate to the login and see a Keycloak `NOT FOUND` page, probably you configured the realm name incorrectly. Please check the `systemParams.properties` if the realm match.

## Entando App Client doesn't exist


## Entando App Client doesn't have roles to manage users
In order to validade the token and to make some user operations, the client for Entando App (Backend) must be `confidential` and must have `Service Account Roles` enabled with the proper roles attached. At least the roles below must be attached to the client:

* `realm-management`/`manage-users`
* `realm-management`/`query-users`
* `realm-management`/`view-users`