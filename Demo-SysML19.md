&#91; [[Home|Home]] &#93;

### Demonstrating customizable and reusable Collective Knowledge pipelines to automate and reproduce machine learning and systems experiments

*[The Conference on Systems and Machine Learning (SysML'19)](http://sysml.cc), March 31 - April 2, 2019, Stanford, CA*

**Shortcut:** [http://bit.ly/sysml19](https://bit.ly/sysml19)

[[http://cKnowledge.org/_resources/logo-help2.png]]

Reproducing, comparing and reusing results from machine learning 
and systems papers is a very tedious, ad hoc and time-consuming process.

This demo shows how to automate this process using open-source,
portable, customizable and CLI-based [Collective Knowledge (CK)](http://cKnowledge.org)
workflows and pipelines developed by the community.

You can run several real-world non-virtualized CK workflows from
the [SysML'19 conference](http://reproducible-research.com), 
companies ([General Motors, Arm](http://cKnowledge.org/partners.html)) 
and [the MLPerf benchmark](https://github.com/ctuning/ck-mlperf) 
to automate benchmarking and co-design of efficient software/hardware 
stacks for machine learning workloads.

We hope that such approach will help authors reduce their effort 
when sharing reusable and extensible research artifacts 
while enabling artifact evaluators and end-users 
to automatically validate experimental results 
from published papers in a standard and portable way.

See full demo description at the SysML'19 website: http://www.sysml.cc/doc/2019/demo_23.pdf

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

Please check out this [FOSDEM'19 CK presentation](https://fosdem.org/2019/schedule/event/collective_knowledge) 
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

### Workflows from published papers (SysML, ReQuEST, etc)

Such approach allows authors to automate their experiments and share portable and customizable workflows.

You can find examples of such workflows shared during [Artifact Evaluation at systems and machine learning conferences](http://cTuning.org/ae) 
at http://reproducible-research.com !

For example, you can run some experiments via CK from two [SysML'19](https://sysml.cc) articles:
* "AggregaThor: Byzantine Machine Learning via Robust Gradient Aggregation" [CK ReadMe](https://github.com/ctuning/reproduce-sysml19-paper-aggregathor)
* "Priority-based Parameter Propagation for Distributed DNN Training" [CK ReadMe](https://github.com/ctuning/reproduce-sysml19-paper-p3)

You can also rebuild and run experiments via CK from the [ACM ReQuEST tournament at ASPLOS'18](http://cKnowledge.org/request):

1. Image classification using Intel Caffe on Intel-based servers (AWS) ([CK GitHub workflow](https://github.com/ctuning/ck-request-asplos18-caffe-intel), [paper DOI](https://dl.acm.org/citation.cfm?doid=3229762.3229763), [CK workflow snapshot DOI](https://doi.org/10.1145/3229769))
2. Image classification using MXNet/TVM/NNVM on ARM GPU ([CK GitHub workflow](https://github.com/ctuning/ck-request-asplos18-mobilenets-tvm-arm), [paper DOI](https://doi.org/10.1145/3229762.3229764), [CK workflow snapshot DOI](https://doi.org/10.1145/3229770))
3. Image classification using TensorFlow and Apache Avro on IoT farms (5..11 Raspberry Pi 3 devices) vs NVIDIA Jetson TX2 ([CK GitHub workflow](https://github.com/ctuning/ck-request-asplos18-iot-farm), [paper DOI](https://doi.org/10.1145/3229762.3229765), [CK workflow snapshot DOI](https://doi.org/10.1145/3229771))
4. Image classification using TVM on FPGA ([CK GitHub workflow](https://github.com/ctuning/ck-request-asplos18-resnet-tvm-fpga), [paper DOI](https://doi.org/10.1145/3229762.3229766), [CK workflow snapshot DOI](https://doi.org/10.1145/3229772))
5. Image classification using ArmCL and TensorFlow with OpenCL on HiKey 960 ([CK GitHub workflow](https://github.com/dividiti/ck-request-asplos18-mobilenets-armcl-opencl), [paper DOI](https://doi.org/10.1145/3229762.3229767), [CK workflow snapshot DOI](https://doi.org/10.1145/3229773))

You can see associated [results report](https://portalparts.acm.org/3230000/3229762/fm/frontmatter.pdf),
[ACM proceedings](https://doi.org/10.1145/3229762)
and the [live ReQuEST scoreboard](http://cKnowledge.org/request-results).

All above workflows implement image classification across a very diverse model/software/hardware stack:

* **Models:** MobileNets, ResNet-18, ResNet-50, Inception-v3, VGG16, SSD and AlexNet.
* **Data types:** 8-bit integer, 16-bit floating-point (half), 32-bit floating-point (float).
* **AI frameworks and libraries:** MXNet, TensorFlow, Caffe, Keras, Arm Compute Library, cuDNN, TVM and NNVM.
* **Platforms:** Xilinx Pynq-Z1 FPGA, Arm Cortex CPUs and Arm Mali GPGPUs (Linaro HiKey960 and T-Firefly RK3399), a farm of Raspberry Pi devices, NVIDIA Jetson TX2, and Intel Xeon servers in Amazon Web Services, Google Cloud and Microsoft Azure.

The reproduced results, available on the [ReQuEST scoreboard](http://cKnowledge.org/request-results), also exhibit amazing diversity:
* **Latency:** 4 .. 500 ms
* **Throughput:** 2 .. 465 images/sec
* **Top 1 accuracy:** 41 .. 75 %
* **Top 5 accuracy:** 65 .. 93 %
* **Platform cost:** 40 .. 1200 $
* **Device frequency:** 100 .. 2600 MHz
* **Peak power consumption:** 2.5 .. 180 Watts
* **Trained model size (weights):** 2 .. 130 MB
* **Cloud usage cost per inference:** 2.6E-6 .. 9.5E-6 $



## Feedback

Feel free to get in touch with the [[CK community|Contacts]] if you have questions or comments!
