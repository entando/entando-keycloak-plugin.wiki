

## Starting External Dependencies

First of all we have to start the external dependencies, which are Keycloak and Database (used by keycloak).

Run docker-compose provided by the repository in `keycloak` folder

```
$ docker-compose up
```

The keycloak will start on the http://localhost:8081. Use the following credentials

```
username: admin
password: qwe123
```

## Configuring Keycloak

### Importing a realm

1. Now you need to create a new Keycloak Realm. 
2. Just navigate to http://localhost:8081/auth/admin/master/console/#/create/realm
3. Select the `realm-export.json` located inside `keycloak` folder. It will create the realm and the `entando-core` client inside

### Configuring client Roles

In order to the entando-core client to work properly, we have to add a `Service Account Role` to it. 

1. Open the following page http://localhost:8081/auth/admin/master/console/#/realms/entando-development/clients/c7dea766-b622-41c8-b82e-c2860a745d35/service-account-roles
2. Inside `Client Roles` select `realm-management` and then select the `realm-admin` and click `Add Selected` button. This role is required to enable `User Management` and `Group Management` on keycloak.


### Creating the first user
Before executing requests, you have to create an user to authenticate. 

1. Navigate to `Users`, then click `Add User` (or click here http://localhost:8081/auth/admin/master/console/#/create/user/entando-development)
2. Fill the `Username` field then click `Save`, you can fill the rest of the fields if you want, but make sure to keep the user enabled. 
3. You will be redirected to the user details page, now click the `Credentials` tab and define the user's password.
4. Now you have to associate the roles so the user can perform actions on the entando instance. Click on `Role Mappings` tab.
5. In `Client Roles` select `entando-core` and then select all available role and click `Add selected`

### Success
You have successfully setup the Entando and Keycloak, all you have to do is use a REST Client to perform requests. I recommend using Insomnia (https://insomnia.rest)