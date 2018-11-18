&#91; [[Home|Home]] &#93;

**We strongly believe in the power of collaborative, systematic
and reproducible R&D to solve the world's most challenging problems
(see [our slides with long-term vision](https://www.slideshare.net/GrigoriFursin/accelerating-open-science-and-ai-with-automated-portable-customizable-and-reusable-research-components-and-workflows).**

Unfortunately, interdisciplinary researchers often struggle to apply novel 
techniques and reuse research artifacts developed for one domain to another 
due to a lack of common tools, interfaces and meta-information. 
Worse, they waste increasing amounts of time trying to adapt 
to continuously evolving software and hardware, and rapidly growing amounts of data.

This motivated us to develop Collective Knowledge (CK) - 
an open-source and Python-based workflow framework with 
distributed, reusable, customizable, portable and non-virtualized components 
(with unified Python API and JSON meta-description)
shared via Git or permanent repositories such as Zenodo, FigShare and ACM Digital Library.

The community can then assemble [collaborative research scenarios](http://cKnowledge.org/shared-repos.html)
from shared components and crowdsource complex experiments across
diverse models, data sets, environments and platforms with Linux, MacOS,
Windows and Android.

Having a common experimental infrastructure also simplifies
validation of research techniques from numerous papers 
and facilitates technology transfer to industry.

For example, see a few real-world CK use cases from [our partners](http://cKnowledge.org/partners.html):
* IBM (["Reproducing Quantum results from Nature - how hard could it be?"](https://www.linkedin.com/pulse/reproducing-quantum-results-from-nature-how-hard-could-lickorish/));
* General Motors (["Collaboratively Benchmarking and Optimizing Deep Learning Implementations"](https://www.youtube.com/watch?v=1ldgVZ64hEI));
* Amazon (["Scaling deep learning on AWS using C5 instances with MXNet, TensorFlow, and BigDL: From the edge to the cloud"](https://conferences.oreilly.com/artificial-intelligence/ai-eu/public/schedule/detail/71549));
* Arm ([ARM Demonstration of Collaboratively Optimizing Deep Learning Applications](https://www.youtube.com/watch?v=f4CfMrGPJPY));
* Raspberry Pi foundation ([interactive and reproducible article about "a Collective Knowledge workflow for collaborative research into multi-objective autotuning and machine learning techniques"](http://cKnowledge.org/rpi-crowd-tuning));
* ACM and dividiti ([ReQuEST tournaments to co-design efficient SW/HW stacks for deep learning across diverse models, data sets and platforms from cloud to edge](http://cKnowledge.org/request) , [organizers' report](https://portalparts.acm.org/3230000/3229762/fm/frontmatter.pdf));
* dividiti ([CK-based public benchmarking of Quantum systems and algorithms](http://cKnowledge.org/quantum)).

Unified and simple Python APIs and JSON meta-descriptions help 
companies to quickly integrate shared workflows with their own local 
and cloud-based projects, Continuous Integration services, and develop more user-friendly 
front-ends similar to [Overleaf web front-end](https://www.overleaf.com/)
for [LaTeX](https://www.latex-project.org/). 
For example, see [this web front-end](http://cKnowledge.org/repo) for the public CK repository,
[Android application](http://cKnowledge.org/android-apps.html) to crowdsource optimization 
of AI models and frameworks across devices provided by volunteers,
and this [desktop GUI](https://github.com/dividiti/ck-crowdsource-dnn-optimization)
for the CK-based crowd-benchmarking of deep learning.

CK also helps to automate [artifact evaluation at ACM, IEEE and NIPS conferences](http://cTuning.org/ae).
sharing of diverse artifacts in a common CK format, and generation of reproducible and interactive articles.
See how [ACM evaluates possible integration of CK with ACM Digital Library](https://dl.acm.org/reproducibility.cfm),
how [Raspberry Pi foundation uses CK workflows for autotuning](http://cKnowledge.org/rpi-crowd-tuning),
and follow our related [RESCUE-HPC workshops](http://rescue-hpc.org) at Supercomputing!

[The community](http://cKnowledge.org/partners.html) uses CK to:

* decompose complex software projects with ad-hoc scripts into portable, customizable and reusable components 
  and workflows (<a href="http://cKnowledge.org/shared-packages.html">packages</a>, 
  <a href="http://cKnowledge.org/shared-soft-detection-plugins.html">software detection plugins</a>, 
  <a href="http://cKnowledge.org/shared-modules.html">modules</a> and 
  <a href="http://cKnowledge.org/shared-programs.html">workflows</a>) 
  with a unified Python JSON API and an <a href="https://github.com/ctuning/ck/wiki/Portable-workflows">integrated package manager</a>
  supporting Linux, MacOS, Windows and Android;

* exchange CK components via GitHub, GitLab, BitBucket, BitTorrent, 
  [ACM DL](https://dl.acm.org/docs/reproducibility.cfm), 
  Zenodo, FigShare and other [public or private CK repositories](http://cKnowledge.org/shared-repos.html)
  to encourage artifact reuse (code, data, models);

* cross-link code and data using semantic tags and UIDs;

* collaboratively improve all shared components and their JSON descriptions 
  similar to Wikipedia while always keeping APIs backward compatible 
  (conceptually similar to Java);

* assemble complex research workflows from shared components 
  such as customizable, multi-objective, machine-learning based and input-aware autotuning
  (See our [educational project with Raspberry Pi foundation](http://cKnowledge.org/rpi-crowd-tuning));

* enable <a href="https://github.com/ctuning/ck/wiki/Portable-workflows">universal virtual environments</a> 
  for all shared components and packages to let multiple versions of different tools, models and data sets
  easily co-exist in a native user environment;

* crowdsource different experiments across diverse data sets,
   models and platforms provided by volunteers (such
   as [crowd-benchmarking deep learning](http://cKnowledge.org/dnn-crowd-benchmarking-results));

* convert existing benchmarks into portable and customizable
  CK workflows adaptable to any platform with Linux, Windows,
  MacOS and Android using (see [ACM ReQuEST tournaments](https://portalparts.acm.org/3230000/3229762/fm/frontmatter.pdf));

* [autotune and adapt](http://cKnowledge.org/rpi-crowd-tuning)
  the whole AI/SW/HW stacks supporting recent initiatives such as 
  [Software 2.0](https://medium.com/@karpathy/software-2-0-a64152b37c35);

* [unify access to predictive analytics](http://cKnowledge.org/ai) (TensorFlow, TFLite, MXNet, Caffe, Caffe2, CNTK, scikit-learn, R, DNN, etc) via unified CK JSON API and CK web services;

* enable reproducible, interactive and "live" scoreboards and articles as shown in this [interactive CK report with Raspberry Pi foundation](http://cKnowledge.org/rpi-crowd-tuning); 

* automate and unify [Artifact Evaluation](http://cTuning.org/ae) at ACM, IEEE and NIPS conferences;

* support open and reproducible competitions to co-design efficient SW/HW stacks for emerging workloads
  such as deep learning (see [ACM ReQuEST tournaments](http://cKnowledge.org/request)).

We are only at the beginning of a long journey to reboot open science - 
feel free to join the [CK consortium](http://cknowledge.org/contacts.html), 
help the community to improve and standardize CK workflows and components,
influence CK long-term developments, 
design more efficient software/hardware stacks for emerging workloads,
and participate in collaborative and reproducible research!

Also, note that this is a continuously evolving project based on agile, DevOps, [FAIR](https://www.nature.com/articles/sdata201618) 
and Wikipedia principles to enable collaborative and reproducible R&D!
Therefore, do not hesitate to contribute code and data or share your thoughts about how to improve the functionality and usability of our framework 
via our [public discussion group](https://groups.google.com/forum/#!forum/collective-knowledge)!
