&#91; [[Home|Home]] &#93;

### Demonstrating customizable and reusable Collective Knowledge pipelines to automate and reproduce machine learning and systems experiments

*[The Conference on Systems and Machine Learning (SysML'19)](http://sysml.cc), March 31 - April 2, 2019, Stanford, CA*

**Shortcut:** [bit.ly/sysml19](https://bit.ly/sysml19)

**Full description:** [arxiv.org/abs/1904.00324](https://arxiv.org/abs/1904.00324)

**CK website:** [cKnowledge.org](http://cKnowledge.org)

[[http://cKnowledge.org/_resources/logo-help2.png]]

Reproducing, comparing and reusing results from machine learning 
and systems papers is a very tedious, ad hoc and time-consuming process.

This demo shows how to automate this process using open-source,
portable, customizable and CLI-based [Collective Knowledge (CK)](http://cKnowledge.org)
workflows and pipelines developed by the community.

You can run several real-world non-virtualized CK workflows from
the [SysML'19 conference](https://reproindex.com/papers/&a=papers-sysml-2019), 
companies ([General Motors, Arm](http://cKnowledge.org/partners.html)) 
and [the MLPerf benchmark](https://github.com/ctuning/ck-mlperf) 
to automate benchmarking and co-design of efficient software/hardware 
stacks for machine learning workloads.

We hope that such approach will help authors reduce their effort 
when sharing reusable and extensible research artifacts 
while enabling artifact evaluators and end-users 
to automatically validate experimental results 
from published papers in a standard and portable way.

See full demo description [here](https://arxiv.org/abs/1904.00324).

*Join us for an open discussion about the [SysML'19 reproducibility initiative](http://cTuning.org/ae/sysml2019.html) on April 2nd, 1:15-1:45pm, Fisher Conference Center*

## Prerequisites

The participants will need the following software for this demo:

* Linux or MacOS with bash (CK also supports Windows but several third-party tools used in my demo work only on Unix)
* Python 2.7 or 3.3+ 
* Git client
* [CK CLI](https://github.com/ctuning/ck#installation)
* Any GCC, LLVM or ICC
* Internet access
* Optional: [Android NDK](https://developer.android.com/ndk/downloads) and [Android SDK](https://developer.android.com/studio) to test ML pipelines on Android devices

## Collective Knowledge framework

Please check out this [FOSDEM'19 CK presentation](https://fosdem.org/2019/schedule/event/collective_knowledge),
the article from IBM about ["Reproducing Quantum results from Nature – how hard could it be?"](https://www.linkedin.com/pulse/reproducing-quantum-results-from-nature-how-hard-could-lickorish),
and the presentaiton from General Motors about ["Collaboratively Benchmarking and Optimizing Deep Learning Implementations"](https://www.youtube.com/watch?v=1ldgVZ64hEI)
to better understand our long-term vision. 
You can then follow this [guide to install CK](https://github.com/ctuning/ck#installation) 
and [["getting started" notes|Getting-started-guide]] to understand the basics of CK.

## Demonstrations

### Simple image classification workflow via TensorFlow (CPU version)

Pull public [ck-tensorflow](https://github.com/ctuning/ck-tensorflow) repository with all dependencies via CK:

```
$ ck pull repo:ck-tensorflow
```

Configure CK to install package to virtual environment:
```
$ ck set kernel var.install_to_env=yes
```

Now install CPU-version of TensorFlow via CK:
```
$ ck install package --tags=lib,tensorflow,vcpu,vprebuilt
```

CK will attempt to detect and install extra dependencies including TensorFlow itself:
```
$ ck show env
```

Now you can run CK classification workflow (pipeline) example using installed TF:

```
$ ck run program:tensorflow --cmd_key=classify
```

CK will attempt to automatically detect or install models compatible with TensorFlow and image classification

If needed, you can find a path to CK virtual environment entries as follows:

```
$ ck show env --tags=lib,tensorflow
$ ck find env:{env UID from above list}
```

You can also run CK virtual environment and test TF even without CK workflows 
(for example, if you installed multiple versions of TF):
```
$ ck virtual env --tags=lib,tensorflow
$ ipython
> import tensorflow as tf
```

Check other available CK program workflows (pipelines):
```
$ ck search program | sort
```

### Simple image classification workflow via TensorFlow (CUDA version)

We expect that you have CUDA and cuDNN installed on your system.

You can first test that CK can detect your CUDA-enabled device as follows:
```
$ ck detect platform.gpgpu --cuda
```

You can then install and run CUDA-version of TensorFlow via CK as follows:
```
$ ck install package --tags=lib,tensorflow,vcuda,vprebuilt
$ ck run program:tensorflow --cmd_key=classify
```

### Simple image classification workflow via MXNet (CPU and GPU version)

Please follow [this guide](https://github.com/ctuning/ck-mxnet#ck-workflow-installation-for-mxnet)!

### ML workflows for MLPerf benchmark

We collaborative with [MLPerf](https://mlperf.org) to provide automated ML workflows (pipelines) for some benchmarks.
You can find current workflows and guidelines how to run them in the [ck-mlperf](https://github.com/ctuning/ck-mlperf) repository
and in the [MLPerf inference GitHub](https://github.com/mlperf/inference/tree/master/edge/object_classification/mobilenets/tflite).

You can also share your result with the community as follows (just substitute {your-name} with some ID):
```
$ ck install package:lib-tflite-1.13.1-src-static [--target_os=android23-arm64]
$ ck install package --tags=tensorflowmodel,mobilenet,tflite
$ ck compile program:image-classification-tflite [--target_os=android23-arm64]
$ ck run program:image-classification-tflite [--target_os=android23-arm64]

# Benchmark the performance

$ ck benchmark program:image-classification-tflite \
--repetitions=10 --env.CK_BATCH_SIZE=1 --env.CK_BATCH_COUNT=2 \
--record --record_repo=remote-ck --record_experiment_repo=ck-mlperf-sysml-demo-20190402 \
--record_uoa={your-name}-mlperf-mobilenet-tflite-performance \
--tags=image-classification,mlperf,mobilenet,tflite,performance \
--skip_print_timers --skip_stat_analysis --process_multi_keys

# Benchmark the accuracy

$ ck benchmark program:image-classification-tflite \
--repetitions=1  --env.CK_BATCH_SIZE=1 --env.CK_BATCH_COUNT=500 \
--record --record_repo=remote-ck --record_experiment_repo=ck-mlperf-sysml-demo-20190402 \
--record_uoa={your-name}-mlperf-mobilenet-tflite-accuracy \
--tags=image-classification,mlperf,mobilenet,tflite,accuracy \
--skip_print_timers --skip_stat_analysis --process_multi_keys
```

You can then see you results at the public dashboard: http://cKnowledge.org/dashboard 
(select "MLPerf inference demo at SysML'19")

### Workflows for Quantum Machine Learning hackathons

We use CK to automate [Quantum Machine Learning hackathons](http://cknowledge.org/quantum.html) 
and share results in a [public scoreboard](http://cKnowledge.org/dashboard).

You can find the CK workflows with guidelines how to run them here: https://github.com/ctuning/ck-quantum .

### Workflows from published papers (SysML, ReQuEST, etc)

Such approach allows authors to automate their experiments and share portable and customizable workflows.

You can find examples of such workflows shared during [Artifact Evaluation at systems and machine learning conferences](http://cTuning.org/ae) 
at https://ReproIndex.com/components !

For example, you can run some experiments via CK from the [SysML'19](http://sysml.cc) article 
"AggregaThor: Byzantine Machine Learning via Robust Gradient Aggregation" using the following 
[CK ReadMe](https://github.com/ctuning/reproduce-sysml19-paper-aggregathor).

You can also rebuild and run experiments via CK from the [ACM ReQuEST tournament at ASPLOS'18](http://cKnowledge.org/request):

1. Image classification using ArmCL and TensorFlow with OpenCL on HiKey 960 ([CK GitHub workflow](https://github.com/dividiti/ck-request-asplos18-mobilenets-armcl-opencl), [paper DOI](https://doi.org/10.1145/3229762.3229767), [CK workflow snapshot DOI](https://doi.org/10.1145/3229773))
2. Image classification using Intel Caffe on Intel-based servers (AWS) ([CK GitHub workflow](https://github.com/ctuning/ck-request-asplos18-caffe-intel), [paper DOI](https://dl.acm.org/citation.cfm?doid=3229762.3229763), [CK workflow snapshot DOI](https://doi.org/10.1145/3229769))

You can see the [live ReQuEST scoreboard](http://cknowledge.org/dashboard/request.asplos18) 
([old dashboard](http://cKnowledge.org/request-results))
as well as [ReQuEST report](https://portalparts.acm.org/3230000/3229762/fm/frontmatter.pdf)
and the [ACM proceedings](https://doi.org/10.1145/3229762).

### Crowdsourcing SW/HW co-design for ML using mobile devices

The modular CK approach allows to crowdsource benchmarking and co-design of efficient SW and HW for ML using mobile devices provided by volunteers.
You can download beta Android app here connected with the public CK repository [here](http://cknowledge.org/android-apps.html).
You can see shared results [here](http://cKnowledge.org/repo-beta).

### Using user-friendly GUI to benchmark different AI frameworks, models and data sets

Please, check out [this repository](https://github.com/dividiti/ck-crowdsource-dnn-optimization) 
to see an example of a GUI to benchmark different AI frameworks, models and data sets via CK. 

[[http://cknowledge.org/_resources/partners/ck-dnn-driving.jpg]]
[[http://cknowledge.org/_resources/partners/ck-dnn-live-crowd-optimization-dashboard-2.jpg]]

## Feedback

Feel free to get in touch with the [[CK community|Contacts]] if you have questions or comments!
