# Git tips

## Changing Git protocol from HTTPS to SSH

The default protocol for pulling CK repositories is HTTPS. For example, the ["Getting Started Guide"](https://github.com/ctuning/ck/wiki/Getting_started_guide) pulls the <code>ctuning-programs</code> repository as follows:

<pre>
 $ ck pull repo:ctuning-programs
</pre>

If you find setting up remote access [via HTTPS](https://help.github.com/articles/which-remote-url-should-i-use/#cloning-with-https-recommended) difficult, you can set it up [via SSH](https://help.github.com/articles/which-remote-url-should-i-use/#cloning-with-ssh) and pull as follows:

<pre>
 $ ck pull repo:ctuning-programs --url=git@github.com:ctuning/ctuning-programs
</pre>

## Updating Git protocol from HTTPS to SSH

If you have already pulled via HTTPS, you can still [update to SSH](https://help.github.com/articles/changing-a-remote-s-url/):

<pre>
 $ cd `ck where repo:ctuning-programs`
 $ git remote -v
<span style="color: green;"> origin  https://github.com/ctuning/ctuning-programs (fetch)
 origin  https://github.com/ctuning/ctuning-programs (push)</span>
 $ git remote set-url origin git@github.com:ctuning/ctuning-programs
 $ git remote -v
 origin  git@github.com:ctuning/ctuning-programs (fetch)
 origin  git@github.com:ctuning/ctuning-programs (push)
</pre>