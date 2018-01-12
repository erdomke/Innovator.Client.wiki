A typical SOAP request looks like the following:

<pre>
POST http://<strong>Aras.Address</strong>/Server/InnovatorServer.aspx HTTP/1.1
AUTHUSER: <strong>User.Name</strong>
AUTHPASSWORD: <strong>MD5 hash of password</strong>
DATABASE: <strong>Database Name</strong>
LOCALE: <strong>Locale, e.g. 'en-US'</strong>
TIMEZONE_NAME: <strong>Time zone, e.g. 'Eastern Standard Time'</strong>
SOAPACTION: <a href="/erdomke/Innovator.Client/wiki/SOAP-Actions">Soap Actions</a>
Content-Type: text/xml; charset=utf-8

&lt;Item type="<strong>ItemType Name</strong>" action="<a href="/erdomke/Innovator.Client/wiki/AML-Actions">AML Actions</a>" &hellip; [<a href="/erdomke/Innovator.Client/wiki/Item-Attributes">Other Item Attributes</a>]&gt;
&lt;/Item&gt;
</pre>