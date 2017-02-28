# Application properties

In this page we will list all of the properties which is needed to run the application with Ejabberd XMPP server.

Properties file can be found in the smart-campus-webservice-impl module, then the file in \src\main\resources\smartcampus.properties

**smartcampus.ejabberd.api.host** - host where the Ejabberd REST API can be found, it can be configured in ejabberd.yml under listeners part

**smartcampus.ejabberd.api.port** - port where the Ejabberd REST API can be found, it can be configured in ejabberd.yml under listeners part

**smartcampus.ejabberd.api.endpoint** - endpoint url, for example /api, it can be configured in ejabberd.yml under listeners part

**smartcampus.xmpp.host** - host where the Ejabberd XMPP server runs

**smartcampus.xmpp.domain** - domain which can be configured in the ejabberd.yml file

**smartcampus.xmpp.mucservice** - Multi User Chat service host, default it is conference.@HOST@ where host is the 
'smartcampus.xmpp.host' 

**smartcampus.xmpp.nodes** - node which is ejabberd@localhost by default.

Example configuration:

`smartcampus.ejabberd.api.host=http\://smartcampus`

`smartcampus.ejabberd.api.port=5280`

`smartcampus.ejabberd.api.endpoint=api`

`smartcampus.xmpp.host=smartcampus`

`smartcampus.xmpp.domain=smartcampus`

`smartcampus.xmpp.mucservice=conference.smartcampus`

`smartcampus.xmpp.nodes=ejabberd@localhost`
