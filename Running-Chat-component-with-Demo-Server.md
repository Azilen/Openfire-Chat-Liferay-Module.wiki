Once Chat Module is installed via Liferay Marketplace, you can use following steps to connect to Demo Server.

The process contains mainly two tasks.
* Connect with LDAP service from Liferay.
* Setup Openfire configurations into Liferay.

For this tutorial, it is assumed that Liferay is hosted in Tomcat Container.

# 1. Connect with LDAP service from Liferay

Use following LDAP settings in your Liferay LDAP Settings (Control Panel -> Instance setting -> Authentication -> LDAP ->  Click on Add LDAP Server)

**Configuration for LDAP server**

* Base Provider URL:ldap://lrchatdemo.azilen.com:10389
* Base DN:dc=example,dc=com
* Principal:uid=admin,ou=system
* Credentials:secret

**_Users section_**

* Authentication Search Filter:(mail=@email_address@)
* Import Search Filter:(objectClass=inetOrgPerson)
* Screen Name:cn
* Email Address:mail
* password:userPassword
* First Name:givenName
* Last Name:sn

**_Groups Section_**

* Import Search Filter:(objectClass=groupOfUniqueNames)
* Group Mapping:cn
* Description:description
* user:uniqueMember

**_Export Section_**

* Users DN:ou=xmpp,dc=example,dc=com
* User Default Object Classes:top,person,inetOrgPerson,organizationalPerson
* Groups DN:ou=groups,dc=example,dc=com
* Group Default Object Classes:top,groupOfUniqueNames


**LDAP Users**
Please find below demo LDAP users that we can use at demo server.
**User 1**
* User Name: demouser1@azilen.com
* Password: demouser1

**User 2**
* User Name: demouser2@azilen.com
* Password: demouser2

# 2. Setup Openfire configurations into Liferay

In Liferay, by configuring portal-ext.properties file, it is possible to connect with Openfire system.
Use below properties(portal-ext.properties) for Openfire and restart tomcat server.  

* xmpp.openfire.rest.url=http://lrchatdemo.azilen.com
* xmpp.openfire.rest.port=9090
* xmpp.openfire.rest.auth.token=kIgPPNaW1RzpRXX1
* xmpp.hostname=lrchatdemo.azilen.com
* xmpp.domain.name=lrchatdemo.azilen.com
* xmpp.http.bind.port=7070

Once chat module is deployed on one of the Liferay page, use any of the LDAP users credentials to connect with LDAP server.