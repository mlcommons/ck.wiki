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
| Can be installed on | Linux, MacOS, Windows. Can be extended to any OS via CK [os module](http://cknowledge.org/shared-modules.html#os) and [os data](https://github.com/ctuning/ck-env/tree/master/os). |
| Can implement high-level workflows for collaborative experiments such as ML benchmarking and SW/HW co-design in | Python with a [unified CK API](http://cknowledge.org/ck-kernel-functions.html) and with connection from C, C++, Fortran, Java and other languages via low-level "OpenME" C library. |
| Can implement low-level experiments such as profiling via | third-party tools for a given platform automatically plugged in to high-level workflows (for example profiling CUDA or OpenCL applications). |
| Can run workflows (experiments) on | Linux, MacOS, Windows, Android, RPC, cloud, farm of machines, etc. Can be extended to any platform via CK [machine module](http://cknowledge.org/shared-modules.html#machine) and [os module](https://github.com/ctuning/ck-env/tree/master/os). |
| Can be executed from a Docker container | yes, see this [example of the CK workflow for image classification using Intel Caffe in AWS from the ACM ReQuEST tournament](https://github.com/ctuning/ck-request-asplos18-caffe-intel#install-intel-caffe-from-the-acm-digital-library-docker-image) |
| Can collect information about host/target platforms in a unified way via | CK modules [platform](http://cknowledge.org/shared-modules.html#os), [platform.cpu](http://cknowledge.org/shared-modules.html#platform.cpu), [platform.gpu](http://cknowledge.org/shared-modules.html#platform.gpu), [platform.npu](http://cknowledge.org/shared-modules.html#platform.npu), [platform.dsp](http://cknowledge.org/shared-modules.html#platform.dsp). |
| Can automatically detect or rebuild specific environment necessary for a given workflow by | describing all software dependencies (code, data, models) in CK workflows (see [example](https://github.com/ctuning/ck-tensorflow/blob/master/program/image-classification-tf-py/.cm/meta.json#L29)), detecting all required software, data and models using ["soft" modules](http://cKnowledge.org/shared-soft-detection-plugins.html), and registering all detected software as a virtual environment where multiple version of the same software can co-exist. |
| Can automatically install missing software (code, data, models) via | [CK packages](http://cKnowledge.org/shared-packages.html). See notes on portable CK workflows [here](https://github.com/ctuning/ck/wiki/Portable-workflows). |
| Can abstract the whole ML/SW/HW stack via | CK modules with a unified Python API and CK entries with unified JSON meta descriptions. Each CK module and data has an automatically generated unique ID, a user-friendly alias, version and semantic tags |
