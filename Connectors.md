## About
The connectors tab is used to connect PlatySync to various data sources.
Each connector is iterable and can have actions performed on each row/item it exposes.
For example, you may want to perform a specific action for each row in a CSV document, or for each user in an LDAP directory.
To automate the creation of active directory user accounts from a CSV document, you would use both the LDAP and CSV connectors.

After you have added one or more connectors, you can start configuring the schema [rules](https://github.com/mattkrins/platysync/wiki/Rules).
## LDAP
This connector supports any ldap source, such as Active Directory or OpenLDAP.
#### Target URL
URL of the LDAP server, including protocol and optionally port. Examples:
* ldap://ldap.forumsys.com:389
* ldaps://domain.com:646
* ldap://54.80.223.88
#### Username & Password
Path or ID to bind session to. This will vary depending on the target server implementation. Examples:
* cn=read-only-admin,dc=example,dc=com
* admin@domain.com
* example/admin
#### Attributes
Add the attributes you want to retrieve and have access to for each object. For example: uid, mail, pager, etc.
#### Root DSE
cdap will attempt to auto-resolve root DSE paths, however availability will vary depending on the target server implementation.\
Use this setting to manually set the path. Examples:
* dc=example,dc=com
* dc=sub,dc=domain,dc=org
#### Base Organizational Unit
If you only need access to objects within a specific OU, you can append all paths with this setting.\
Setting this can significantly reduce rule processing time & reduce the scope of access (and is thus safer). Examples:
* ou=people
* ou=developers,ou=staff,ou=user

## CSV
This connector supports any CSV-style document iterable by [Papa Parse](https://www.papaparse.com/).
#### File Path
Location of the document on the local file system. Examples:
* D:/users/all-users.csv
* C:/data.txt

This field is compatible with a [file path](https://github.com/mattkrins/platysync/wiki/Templates#files) template.

## FOLDER
This connector allows you iterate over files in a system folder and could be used for example, to print all PDFs in a specific folder.\
Each entry exposes the file name, size and various datestamps.

## PROXY
Some connectors or rule actions may require access to internet resources.\
This connector enables connectors to run behind a corporate proxy when accessing the internet. Does not yet support https, certificates or any other advanced authentication settings.
**The [STMC connector](https://github.com/mattkrins/platysync/wiki/Connectors#stmc) is the only internet resource currently available which may use this.**
#### Target URL
The proxy server URL. Examples:
* http://proxy.server:8080
* http://10.10.20.2:9000
#### Username & Password
If the proxy server requires authentication then you may provide it here. Connections are unauthenticated by default.

## STMC
This connector is only available to [TSSP](https://www2.education.vic.gov.au/pal/ict-support-schools/policy) technicians.\
[Contact](mailto:matthew.krins@education.vic.gov.au) the repository author for support using this connector.

***

Next up, learn how to add [rules](https://github.com/mattkrins/platysync/wiki/Rules).