To create a SSO widget on Entando Instance to enable a button to login (redirecting to Keycloak login page) and keeping sessions across multiple instances, all you'll have to do is copy this FreeMarker template and adjust to your needs.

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
    <script src="https://cdn.jsdelivr.net/npm/keycloak-js@6.0.1/dist/keycloak.js"></script>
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