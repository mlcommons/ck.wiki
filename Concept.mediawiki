''[[|Home]]''

'''Collective Knowledge - light-weight knowledge manager'''

=== Introduction ===

During past 20 years of our various research and development in computer engineering, we had to spend more and more time on ad-hoc management of vast amounts of continuously growing knowledge including numerous and ever changing tools, scripts, benchmarks, datasets, platforms, predictive models, experimental results and publications, rather than on innovation. At the same time, working with continuously changing, competitive and often incompatible hardware and software (Windows, Linux, Android, Mac, cloud), we were struggling finding convenient ways to preserve, share, analyze, reuse and reproduce knowledge from the community. Furthermore, we wanted to have a possibility to keep, change and systematize our knowledge locally or in workgroups rather than being forced to use numerous online services or fixed-schema SQL databases. At the end, we decided to develop our own light-weight and technology neutral knowledge manager that could evolve together with the changing hardware and software while taking advantage of recent techniques and tools including GIT(HUB), schema-free repositories, ElasticSearch, web services, and agile R&D methodology.

=== Organizing and cross-linking own code and data ===

The first step in our approach is gradual organization and systematization of existing code and data on local machines. Users can gradually classify their files by assigning a new or existing CK module written in Python. Such modules are used as wrappers (containers) to abstract, describe and manage related data. Modules have common actions (such as ''add, delete, load, update, find, etc'') and internal actions specific to a given class. 

Modules and related data entries are always assigned a unique identifier (UID) and may also have a user-friendly alias (referenced by UOA - UID Or Alias) and a brief description. Any data entry in the system can be found and cross-linked using ''CID=module_uoa:data_uoa''. 

All data entries are kept on a native file system thus ensuring platform portability. Users can add or gradually update meta-description of any data entry in a popular and human readable JSON format that can be modified using any available editor. This meta-description can be transparently indexed by third-party ElasticSearch tool enabling fast and powerful search capabilities. Furthermore, data entries in our format can be now easily archived, shared via GIT and moved between different local repositories and user machines.

CK uses the following directory structure:
* ''.cmr'' - CK repository root directory
* ''module_uoa'' - directory with module UOA
* ''data_uoa'' - directory with data UOA containing any files and sub-directories
* ''.cm/meta.json'' - meta description of a given data entry including cross-links to other data entries (can be directly edited)
* ''.cm/info.json'' - CK information about entry (author, date of creation, etc)

Note, that CK modules are also kept inside a repository under ''module_uoa=module'' thus allowing to preserve and share data entries together with their wrappers. Furthermore, multiple repositories can also be added to the system under ''module_uoa=repo'' thus allowing users to manage their knowledge across different local repositories. Therefore, CK can find any data entry referenced by ''CID=module_uoa:data_uoa'' by quickly searching through existing repositories. Alternatively, it is possible to directly reference a given entry as ''CID=repo_uoa:module_uoa:data_uoa'', but it may also break compatibility if users later move their data to different repository. 

Such relatively simple approach already allowed us to gradually abstract, organize and share all our past knowledge (not only results and data but also code) along with publications, protect it from continuous changes in the system, make it searchable, and connect it together to implement various research scenarios as conceptually shown in the figures below:

[[https://github.com/ctuning/ck-guide-images/blob/master/image-mess.png]]

At the end, CK is just a small kernel and API written in python that glues together CK modules, code and data in various repositories.

=== Proxying multiple tools ===

Another major issue that users commonly face are changing APIs of own or third-party scripts and tools as well as data formats. CK can help solve this problem by using CK modules as a proxy to call existing tools while abstracting their API (exposing only functions required by a user), unifying input and output information flow as a Python dictionary, and setting up appropriate environment for a given version (thus allowing easy co-existence of multiple versions of the same tool) as conceptually shown in the following figure:

[[https://github.com/ctuning/ck-guide-images/blob/master/image-wrappers.png]]

Eventually, any CK module can be invoked in a simple and unified way using:
* a unified CK command line front-end as following
 ck action module_UOA @input.json
* from another CK module as following
 r=ck.access({'action':'...', 'module_uoa':'...', ...})
 if r['return']>0: return r
* as a web service when running internal CK web server (also implemented as CK module and invoked as ck start web) as following
 wget http://localhost:3344/json?action=load&module_uoa=test&data_uoa=unicode -O output.json

A few examples:
* load meta-description of a test entry
 ck load test:unicode
* add another test entry with alias xyz:
 ck add test:xyz
* delete this entry
 ck delete test:xyz
* list existing modules
 ck list module
* add new module my_test
 ck add module:my_test
* add new entry under module my_test
 ck add my_test:abc
* find path to the new entry:
 ck find my_test:abc

=== Assembling research and experimental workflows ===

Above organization allows users to gradually convert any ad-hoc and hardwired analysis and experimental setups into unified pipelines (or workflows) assembled as LEGO (R) from interconnected CK modules and data entries. Furthermore, simple CK API with unified input and output allows to expose information flow to existing and powerful statistical analysis, classification and predictive modeling tools including R and SciPy. For example, CK helped us to convert and share all hardwired and script-based experimental setups from our past and current R&D on program auto-tuning and machine learning into the shareable CK pipelines conceptually presented in the following figure:

[[https://github.com/ctuning/ck-guide-images/blob/master/image-pipelines.png]]

Furthermore, such pipelines can be replayed anytime later provided a given ''JSON input'', ''module_uoa'' and ''action'' thus supporting our initiative on collaborative and reproducible R&D. At the same time, whenever any unexpected behavior is detected, community can help improve modules and provide missing descriptions or add more tools, modules and data to the pipelines to gradually and collaboratively explain unexpected behavior, ensure reproducibility and improve collective knowledge. See http://cTuning.org and http://cknowledge.org/reproducibility for more details.

=== Implementing high-level knowledge management and exchange ===

We are implementing CK as a very simple and low-level knowledge management framework conceptually similar to other low-level tools such as MySQL, SVN, GIT, etc. It can be easily integrated with existing tools such as iPython, web services, GUI frameworks, MediaWiki, Drupal, etc. It can also be extended through higher-level and user-friendly tools similar to TortoiseGIT, iPython, phpmyadmin, etc. We hope that cTuning foundation and the community will continue improving CK and and develop extensions for various practical research and experimentation scenarios.

=== Publications ===
You may consult the following publications for more details about above concepts:

* Grigori Fursin, Renato Miceli, Anton Lokhmotov, Michael Gerndt, Marc Baboulin, Allen D. Malony, Zbigniew Chamski, Diego Novillo, Davide Del Vento, "Collective mind: Towards practical and collaborative auto-tuning", Journal of Scientific Programming 22 (4), 2014<br>''PDF/BIBTEX: [http://hal.inria.fr/hal-01054763]''

* Grigori Fursin, "Collective Tuning Initiative: automating and accelerating development and optimization of computing systems", Proceedings of the GCC Summit, Montreal, Canada, 2009<BR>''PDF/BIBTEX: [https://hal.inria.fr/inria-00436029]''


If you found CK interesting and maybe useful, you are welcome to reference above publications in your reports.
