Web.config is the main settings and configuration file for an ASP.NET web application. Boilerplate comes with a web.config file that has a lot of best practices.

Digging into the web.config file, we can see several things one can configure:

**1. Custom Errors Page**

```xml
	 <customErrors mode="RemoteOnly" defaultRedirect="GenericErrorPage.htm">
		<error statusCode="403" redirect="NoAccess.htm" />
		<error statusCode="404" redirect="FileNotFound.htm" />
	</customErrors>
```

One can comment this portion to enable configuration of what to do if/when an unhandled error occurs during the execution of a request. Specifically, it enables developers to configure html error pages to be displayed in place of a error stack trace.


**2. Serve Cross-domain Ajax Requests**

```xml
<add name="Access-Control-Allow-Origin" value="*" />
```

For security reasons, cross-domain Ajax requests are denied default , to enable it, uncomment the code above. 


**3. Remove the WWW from the URL**

```xml
<rewrite>
	<rules>
		<rule name="Remove WWW" stopProcessing="true">
		        <match url="^(.*)$" />
			<conditions>
				<add input="{HTTP_HOST}" pattern="^(www\.)(.*)$" />
			</conditions>
			<action type="Redirect" url="http://nayyeri.net{PATH_INFO}" redirectType="Permanent" />
		</rule>
	</rules>
</rewrite>
```


**4. Allow Cookies to be Set from iFrames**

```xml
<add name="P3P" value="policyref=&quot;/w3c/p3p.xml&quot;, CP=&quot;IDC DSP COR ADM DEVi TAIi PSA PSD IVAi IVDi CONi HIS OUR IND CNT&quot;" />
```

To allow cookies to be set from iframes (for IE only), uncomment and specify a path or regex in the Location directive.
