&#91; [[Home|Home]] &#93;

CK is designed as an extensible platform for collaborative R&D 
while connecting academia and industry via [reusable CK modules (plugins) with a unified Python API and JSON meta descriptions](http://cKnowledge.org/shared-modules.html)
and [distributed CK repositories](http://cKnowledge.org/shared-repos.html).
Most of CK features are requested or implemented by [our partners](http://cKnowledge.org/partners.html) 
based on real-world use cases. 
Feel free to contribute your own features or get in touch with 
[the CK community](https://groups.google.com/forum/#!forum/collective-knowledge) 
if you have any feedback and suggestions!

| **CK Feature** | **CK support** |
| :--- | :--- |
| Can be installed on | Linux, MacOS, Windows; can be extended to any OS via CK [os module](http://cknowledge.org/shared-modules.html#os) and [os data](https://github.com/ctuning/ck-env/tree/master/os) |
| Can implement high-level workflows for collaborative experiments (such as ML benchmarking) in | Python with a [unified CK API](http://cknowledge.org/ck-kernel-functions.html) and with connection from C, C++, Fortran, Java and other languages via low-level "OpenMe" C library |
| Can implement low-level experiments such as profiling via | third-party tools for a given platform automatically plugged in to high-level workflows |
| Can rebuild environment necessary for a given workflow by | describing all software dependencies (code, data, models) in CK workflows (see [example](https://github.com/ctuning/ck-tensorflow/blob/master/program/image-classification-tf-py/.cm/meta.json#L29), detecting all required software using ["soft" modules](http://cKnowledge.org/shared-soft-detection-plugins.html), and installing missing software using ["package" modules](http://cKnowledge.org/shared-packages.html); see notes on portable CK workflows [here](https://github.com/ctuning/ck/wiki/Portable-workflows) |
| Can run workflows (experiments) on | Linux, MacOS, Windows; can be extended to any OS via CK [os module](http://cknowledge.org/shared-modules.html#os) and [os data](https://github.com/ctuning/ck-env/tree/master/os) |
| Can collect information about host/target platforms in a unified way via | CK modules [platform](http://cknowledge.org/shared-modules.html#os), [platform.cpu](http://cknowledge.org/shared-modules.html#platform.cpu), [platform.gpu](http://cknowledge.org/shared-modules.html#platform.gpu), [platform.npu](http://cknowledge.org/shared-modules.html#platform.npu), [platform.dsp](http://cknowledge.org/shared-modules.html#platform.dsp) |
