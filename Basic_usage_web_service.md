''[[|Home]]''

In CK concept, we wanted to make access to remote CK repositories as simple and transparent as possible (to be able to have P2P communication and distributed crowdsourcing of research and experimentation, particularly using commodity mobile phones or cloud services). 

Therefore, it is possible to set up a CK web service simply as following:
 ck start web
It will start an http web server on ''localhost:3344''. 

It is now possible to add description of this CK web service on another user machine (for example, within a workgroup) as following:
 ck add repo:my_remote_repo --remote --url=http://ck_web_service_host:3344/ck? --quiet

It is now possible to access this remote repository as if it is a local repository using all available CK commands (actions). For example, load test:unicode entry:
 ck load my_remote_repo:test:unicode
