''[[|Home]]''

Researchers spend considerable amount of time connecting various
existing software together and then dealing with ever changing
versions, interfaces, API and environment. 

CK can serve as a proxy to existing or new software while 
automatically setting up environment for different versions,
checking dependencies, providing a unified interface to call them, 
and exchange information. 

We provided this functionality as a separate CK repository,
available at http://github.com/ctuning/ck-env

It can be easily installed in CK using:
* ck add repo:ck-env --shared --quiet

It can also be updated at any time using:
* ck pull repo:ek-env
