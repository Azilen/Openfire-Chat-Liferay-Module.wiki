This app will only work in Tomcat container.

1. Configure LDAP in Liferay
2. Configure portal-ext properties in Liferay

**1. Configure LDAP in Liferay**  
First of all use below setting for LDAP configuration in your tomcat

**Configuration for LDAP server:**  
![LDAP Configuration](https://github.com/Azilen/Openfire-Chat-Liferay-Module/blob/master/images/LDAP%20Configuration.png?raw=true)
Base Provider URL:ldap://27.109.15.4:10389   
Base DN:dc=example,dc=com  
Principal:uid=admin,ou=system  
Credentials:secret  

_Users section_  

Authentication Search Filter:(mail=@email_address@)  
Import Search Filter:(objectClass=inetOrgPerson)  
Screen Name:cn  
Email Address:mail  
password:userPassword  
First Name:givenName  
Last Name:sn  

_Groups Section_ 

Import Search Filter:(objectClass=groupOfUniqueNames)  
Group Mapping:cn  
Description:description  
user:uniqueMember  

_Export Section_  

Users DN:ou=xmpp,dc=example,dc=com  
User Default Object Classes:top,person,inetOrgPerson,organizationalPerson  
Groups DN:ou=groups,dc=example,dc=com  
Group Default Object Classes:top,groupOfUniqueNames  

**2. Configure portal-ext properties in Liferay**  
Use below properties(portal-ext.properties) for open fire and restart tomcat server:  

xmpp.openfire.rest.url=http://27.109.15.4  
xmpp.openfire.rest.port=9090  
xmpp.openfire.rest.auth.token=kIgPPNaW1RzpRXX1  
xmpp.hostname=27.109.15.4  
xmpp.domain.name=27.109.15.4  
xmpp.http.bind.port=7070

Place the app on page and then logout the application and login again with one of the user.  

Login credentials for Liferay to use for this app:  
Email Address:test@liferay.com 
Password:test  

Other user to test this app  
Email Address:hitesh@azilen.com  
password:test  