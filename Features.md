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
| Can implement high-level workflows for collaborative experiments such as ML benchmarking and SW/HW co-design in | Python by chaining together [CK modules](http://cKnowledge.org/shared-modules.html) via [unified CK API](http://cknowledge.org/ck-kernel-functions.html), or in C, C++, Fortran, Java and other languages via "OpenME" C connector. |
| Can implement low-level experiments such as profiling via | third-party tools automatically plugged in to high-level workflows (for example profiling CUDA or OpenCL applications). |
| Can run workflows (experiments) on | Linux, MacOS, Windows, Android, RPC, cloud, farm of machines, etc. Can be extended to any platform via CK [machine module](http://cknowledge.org/shared-modules.html#machine) and [os module](https://github.com/ctuning/ck-env/tree/master/os). |
| Can be executed from a Docker container | yes. See this [example of the CK workflow for image classification using Intel Caffe in AWS from the ACM ReQuEST tournament](https://github.com/ctuning/ck-request-asplos18-caffe-intel#install-intel-caffe-from-the-acm-digital-library-docker-image) and the related [Amazon presentation](https://conferences.oreilly.com/artificial-intelligence/ai-eu/public/schedule/detail/71549) at O'Reilly AI conference. |
| Can be executed from a command line | yes, via "ck" front-end. |
| Can be accessed as a web service | yes, via remote JSON API. Public [CK repository](http://cKnowledge.org) for experiment crowdsourcing is implemented as a web-service |
| Can be accessed from Jupyter notebooks | yes. See this [example of exploring accuracy of different AI models via CK](https://github.com/dividiti/ck-caffe/blob/master/script/explore-accuracy/explore_accuracy.20160808.ipynb).  |
| Can be executed from a GUI | yes. See example of this [desktop GUI to benchmark ML models across different frameworks and platforms from General Motors](https://github.com/dividiti/ck-crowdsource-dnn-optimization) and [Android app to crowd-benchmark ML models across diverse mobile devices provided by volunteers](http://cknowledge.org/android-apps.html). Usually, our partners connect their own in-house GUI and web services with CK with unified APIs. |
| Support dashboards/scoreboards | yes. See [CK scoreboards](http://cKnowledge.org/repo) for  [ACM ReQuEST tournaments on collaborative co-design of efficient SW/HW for deep learning](http://cKnowledge.org/request) and for [Quantum computing hackathons](http://cKnowledge.org/quantum). |
| Can collect information about host/target platforms in a unified way via | CK modules [platform](http://cknowledge.org/shared-modules.html#os), [platform.cpu](http://cknowledge.org/shared-modules.html#platform.cpu), [platform.gpu](http://cknowledge.org/shared-modules.html#platform.gpu), [platform.npu](http://cknowledge.org/shared-modules.html#platform.npu), [platform.dsp](http://cknowledge.org/shared-modules.html#platform.dsp). |
| Can automatically detect or rebuild specific environment necessary for a given workflow by | describing all software dependencies (code, data, models) in CK workflows (see [example](https://github.com/ctuning/ck-tensorflow/blob/master/program/image-classification-tf-py/.cm/meta.json#L29)), detecting all required software, data and models using ["soft" modules](http://cKnowledge.org/shared-soft-detection-plugins.html), and registering all detected software as a virtual environment where multiple version of the same software can co-exist. |
| Can automatically install missing software (code, data, models) via | [CK packages](http://cKnowledge.org/shared-packages.html). To ensure reproducibility, we treat all software, data and models as packages with an automatically generated UID, version, semantic tags and supported platforms! See notes on portable CK workflows [here](https://github.com/ctuning/ck/wiki/Portable-workflows). |
| Can mix public and private software (code, data, models) | yes, via [public or private CK repositories](http://cKnowledge.org/shared-repos.html) - the distributed nature of CK makes it very straightforward. |
| Can abstract the whole ML/SW/HW stack via | CK modules with a unified Python API and CK entries with unified JSON meta descriptions. Each CK module and data has an automatically generated unique ID, a user-friendly alias, version and semantic tags. |
| Can crowdsource experiments such as AI/ML/SW/HW co-design via diverse platforms, frameworks, models and data sets | yes. See this [Android app](http://cknowledge.org/android-apps.html) connected with the [public CK repository](http://cKnowledge.org/repo-beta) to crowd-benchmark ML models across diverse mobile devices provided by volunteers, and even [collecting mispredictions](http://cknowledge.org/repo/web.php?wcid=42b9a1221eb50259:collective_training_set). |
