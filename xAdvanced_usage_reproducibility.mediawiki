''[[|Home]]''

TBD!!!

ASSORTED NOTES:

It is possible to add external repository shared via GIT to CK as following:
 ck add repo:[repo_name] --share --quiet
This command will pull repository from https://github.com/ctuning/repo_name.git

For example, it is possible to get CK web front-end from shared repository as following:
 ck add repo:ck-web --share --quiet

A user can add repository from any other URL using the following command:
 ck add repo:[repo_name] --share --quiet --URL=[full URL to the GIT repository]

In order to make some local repository shared, user can first prepare a dummy GIT repository (for example, on GITHUB) and then add it to the CK using above command, together with option ''--sync''. This option tells CK to add or remove all entries via GIT (experimental, was not properly tested). At any time, a user can push all changes back to repository using:
 ck push repo:[repo_name]

A user can pull repository changes (when developing or experimenting in workgroups) using 
 ck pull repo:[repo_name]

It is also possible to update all shared repositories simply as following:
 ck pull repo
