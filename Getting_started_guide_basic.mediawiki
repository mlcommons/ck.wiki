''[[Home|Home]]''

''We strongly recommend you to read this [[Motivation| motivation]] section
to understand the target audience, problems we are trying to solve
and basic CK concepts before proceeding with this tutorial!''

== Getting started guide (via tutorial to reproduce shared autotuning workflow) ==

The purpose of this tutorial is to give you a high-level overview of the CK capabilities.
If you find CK useful, you can find more details about CK internals in the following 
sections or or by contacting the authors ([[Contacts|email, IRC or public mailing list]]).

=== Installing Collective Knowledge Framework ===

You can check if CK is already installed on your machine via the command line interface (CMD):
<pre>
 $ ck version
</pre>
If CK is not found, you can easily download and install it yourself. 

First, make sure that you have Python with version &gt; 2.6 installed (3.x is natively supported):
<pre>
 $ python --version
</pre>

If you do not have Python, we suggest you to install either any minimal version if you just need it to organize and share files, or to install some scientific distribution such as [http://continuum.io/downloads Anaconda python] if you wish to apply statistical analysis and predictive analytics to experimental results, or enable interactive graphs and articles.

You should also have git command line client installed (since we use it to share research objects). You can check if it is installed simply via
<pre>
 $ git --version
</pre>

Now, you are ready to download the latest CK version from GitHub:
<pre>
 $ git clone https://github.com/ctuning/ck.git ck-master
</pre>

To finalize installation of CK, just add the full path to <tt>ck-master/bin</tt> to your PATH environment variable:
* On Linux/MacOS: export PATH=$PWD/ck-master/bin:$PATH
* On Windows: set PATH=[FULL PATH]/ck-master/bin:%PATH%

Now you should be able to check that CK command line front-end is working via:
<pre>
 $ ck version
</pre>

Note, that you can also use CK as a standard CK package, i.e. using it in ipython notebook or invoking it from other Python modules as following:
<pre>
 import ck.kernel as ck
 ck.test()
 ck.access('load kernel default')
</pre>

In such case, you should install CK as following (may require sudo on Linux):
<pre>
 $ cd ck-master
 $ (sudo) python setup.py install
</pre>

Finally, you can check other types of CK installation (via PIP, Debian, Conda) 
[[Installation.mediawiki|here]].
