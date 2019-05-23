In order to enable the Keycloak Login page you have to make the following changes:

## Entando

In `web.xml` add the following tag

```xml
<filter>
    <filter-name>keycloakFilter</filter-name>
    <filter-class>org.springframework.web.filter.DelegatingFilterProxy</filter-class>
</filter>
```

Then, on struts2 filter config, add `struts.action.excludePattern` param

```xml
 <filter>
     <filter-name>struts2</filter-name>
     <filter-class>com.agiletec.apsadmin.system.dispatcher.StrutsPrepareAndExecuteFilter</filter-class>
+     <init-param>
+         <param-name>struts.action.excludePattern</param-name>
+         <param-value>/do/(login|logout)(\.action)?</param-value>
+     </init-param>
 </filter>
```

Then add keycloak `filter-mapping`

```xml
<filter-mapping>
    <filter-name>keycloakFilter</filter-name>
    <url-pattern>/do/login</url-pattern>
    <url-pattern>/do/login.action</url-pattern>
    <url-pattern>/do/logout.action</url-pattern>
</filter-mapping>
```

On `<context-param>` with name `contextConfigLocation`, add this value at the bottom of `<param-value>`
```
classpath:spring/web/servlet-context-keycloak.xml
```

It should look something like this

```xml
<context-param>
    <param-name>contextConfigLocation</param-name>
    <param-value>
        classpath:spring/propertyPlaceholder.xml
        classpath:spring/restServerConfig.xml
        classpath:spring/baseSystemConfig.xml
        classpath*:spring/aps/**/**.xml
        classpath*:spring/apsadmin/**/**.xml
        classpath*:spring/plugins/**/aps/**/**.xml
        classpath*:spring/plugins/**/apsadmin/**/**.xml
        classpath:spring/web/servlet-context-keycloak.xml
    </param-value>
</context-param>
```

## Keycloak
On Keycloak UI, navigate to the Client and Enable `Standard Flow Enabled`.

Also, you'll need to configure a Valid Redirect URI. For example: `http://localhost:8080/*` on local env. This will allow the redirect from Keycloak back to the Entando Instance.

Also, to avoid CORS problem, make sure to configure Web Origins. For example: `http://localhost:8080` on local env.

### Enabling Entando Login Page
You can set a custom login page per Client or for the entire Realm. 

### Per client
If you want to configure a different Login Theme per client, just navigate to the Client settings and select the `Login Theme`

### For the Entire Realm
Navigate to the Realm settings, then click on the `Themes` tab and select the `Login Theme`