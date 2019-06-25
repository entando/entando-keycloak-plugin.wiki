To create a SSO widget on Entando Instance to enable a button to login (redirecting to Keycloak login page) and keeping sessions across multiple instances. You have to follow the instructions bellow.

## Create a new Keycloak Client
Since the entando-app client is confidential and cannot be used publicly, you will need a new client on the Keycloak realm. Your client should look like this.

![Keycloak UI](https://github.com/entando/entando-keycloak-plugin/raw/master/docs/images/keycloak-public-client.png)

## Configure the systemParams.properties
Add the following line to you `systemParams.properties`

```properties
keycloak.publicClientId=${KEYCLOAK_PUBLIC_CLIENT_ID:entando-web}
```


## Adding custom resolver to config

First of all you have to add the resolver to retrieve variables from Keycloak to the Widgets. On your `web.xml` in the `contextConfigLocation` just add the following line to the `<param-value>` tag

```
classpath*:spring/aps/managers/keycloakBaseManagersConfig.xml
```

## Creating the Widget Button

Now you can copy this FreeMarker template and adjust to your needs.


```ftl
<#assign wp=JspTaglibs["/aps-core"]>
<#if (Session.currentUser.username != "guest") >
    <div style="display: flex; color: white; padding: 10px; height: 100%;">
      <span class="btn" style="color: white"><@wp.i18n key="WELCOME" />, <em>${Session.currentUser}</em>!</span>
      <@wp.ifauthorized permission="enterBackend">
      <a href="<@wp.info key="systemParam" paramName="applicationBaseURL" />do/main.action?request_locale=<@wp.info key="currentLang" />" class="btn"><@wp.i18n key="ADMINISTRATION" /></a>
      </@wp.ifauthorized>
      <a href="<@wp.info key="systemParam" paramName="applicationBaseURL" />do/logout.action" class="btn"><@wp.i18n key="LOGOUT" /></a>
      <@wp.pageWithWidget widgetTypeCode="userprofile_editCurrentUser" var="userprofileEditingPageVar" listResult=false />
      <#if (userprofileEditingPageVar??) >
      <a href="<@wp.url page="${userprofileEditingPageVar.code}" />" ><@wp.i18n key="userprofile_CONFIGURATION" /></a>
      </#if>
    </div>
<#else>
    <script src="<@wp.info key="systemParam" paramName="keycloakAuthUrl" />/js/keycloak.js"></script>
    <script>
        var keycloak = Keycloak({
          realm: '<@wp.info key="systemParam" paramName="keycloakRealm" />',
          url: '<@wp.info key="systemParam" paramName="keycloakAuthUrl" />',
          clientId: '<@wp.info key="systemParam" paramName="keycloakPublicClientId" />'
        });
        keycloak.init({ onLoad: 'check-sso' }).success(function (authenticated) {
          if (authenticated) {
            location.href = '<@wp.info key="systemParam" paramName="applicationBaseURL" />do/login?redirectTo=<@wp.url/>';
          }
        });
    </script>
    <form action="<@wp.info key="systemParam" paramName="applicationBaseURL" />do/login" method="get" class="form-horizontal margin-medium-top">
        <input type="hidden" name="redirectTo" value="<@wp.url/>" />
        <input type="submit" value="Sign In" class="btn btn-primary" style="padding: 4px 24px" />
    </form>
</#if>
```