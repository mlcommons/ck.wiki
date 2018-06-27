&#91; [[Home|Home]] &#93;

''Under preparation''

''Here we describe how to add new CK workflows, software detection plugins and packages
either in a new CK repository or in already existing one. We strongly suggest you to 
read CK [[First-feeling|getting started guide]] and [https://michel-steuwer.github.io/About-CK basics] before.''

=== Creating new CK repository ===












=== Describing and detecting existing software ===
                                                                               
CK '''soft''' entries describe how to detect already installed software 
already installed in the system, automatically find all available 
versions, and generate a local script for each or selected version 
to set up all required environment variables such as paths to binaries, 
libraries, include files, scripts and auxiliary tools. 
We use combination of JSON meta information and individual python modules
to implement this functionality.

The community already shared many CK entries to detect various types
of software in the ''ck-env'' repository. You can list all available 
software descriptions via
<pre>
 $ ck pull repo:ck-env
 $ ck list soft
</pre>

When searching for a specific software description, you can use wildcards
or tags separated by comma as show in the following example
(flag --all tells CK to show full CID including a repository of a given entry):
<pre>
 $ ck list soft:compiler*
 $ ck search soft --tags=lib,blas --all
</pre>

For example, CK entry ''soft:compiler.gcc'' has the following 
self-explanatory ''meta.json'' description:

<pre>
{
  "auto_detect": "yes", 
  "customize": {
    "add_only_with_version": "yes", 
    "add_to_path": "yes", 
    "check_that_exists": "yes", 
    "env_prefix": "CK_ENV_COMPILER_GCC", 
    "languages": [
      "C", 
      "CPP", 
      "F77", 
      "F90", 
      "F95"
    ], 
    "limit_recursion_dir_search": {
      "linux": 3, 
      "win": 4
    }, 
    "only_for_target_os_tags": [
      "mingw", 
      "linux"
    ], 
    "soft_file": {
      "linux": "gcc", 
      "win": "gcc.exe"
    }, 
    "soft_file_from_host_os": "yes", 
    "soft_version_cmd": {
      "linux": "--version > $#filename#$ 2>&1", 
      "win": " --version > $#filename#$ 2>&1"
    }
  }, 
  "soft_name": "GCC compiler", 
  "tags": [
    "compiler", 
    "gcc", 
    "lang-c" 
  ]
}
</pre>

Basically, it describes how to find GCC on various OS and obtain its version.
It also has user-friendly tags which helps you find this software or 
later set a software dependency in your research projects.

After finding a required software entry in the CK such as GCC, 
you can attempt to automatically detect it on your system simply
as follows
<pre>
 $ ck detect soft:compiler.gcc
</pre>
or via
<pre>
 $ ck detect soft --tags=compiler,gcc
</pre>

If software is not found, a user will be shown a file ''install.txt''
from the same entry as well as either ''install.linux.txt'' on Linux 
or ''install.win.txt'' on Windows. These files describe how to install
a required software on your system with all dependencies:
<pre>
 $ cat `ck find soft:compiler.gcc`/install.linux.txt
</pre>

Above entry also has a Python script ''customize.py''. 
You can view it via:
<pre>
 $ cat `ck find soft:compiler.gcc`/customize.py
</pre>

It has several functions including ''limit'' to prune falsely detect software instances
(for example, stripped GCC binary can be found in other projects such as X11),
''parse_version'' to obtain versions of each found GCC instance, and ''setup''
which sets up environment variables for a given version of a software 
such as ''PATH'', ''LD_LIBRARY_PATH'', ''CK_CC'', and so on.
These variables will be recorded to a special OS script 
using CK ''env'' module as describe in the next section.

''Hints:''

* Whenever you want to add and share description of a new software, we use a Wikipedia-like concept, i.e. you should find similar existing software entry, copy it to the new CK entry via ''ck cp soft:compiler.gcc my-repo:soft:new-soft'', and then edit ''meta.json'' and ''customize.py'' files in the newly created entry.

* If you want to know which variables are passed to ''limit'', ''parse_version'' and ''setup'', simply print the input and stop the script. The reason is that  we successfully use ''agile development methodology'' where input is continuously extended while keeping backward compatibility, so the API documentation may not be always up to date.

* If you are lost in the API and meta, simply send your question to the [https://groups.google.com/forum/#!forum/collective-knowledge CK mailing list] ;) ...

We would like to thank the community for sharing more and more of such
software descriptions - any help is very welcome!

=== Setting up software environment ===

'''Env''' entries are used to store prepared environment for a detected software instance 
in an ''env.sh'' script on a Linux host or ''env.bat'' script on a Windows host. 
The meta description of these entries contain software tags, detect version and various
auxiliary info (such as specific command line switches for compilers).

It is possible to see all software registered in the CK with their UID, versions
and tags in a user friendly way via
<pre>
 $ ck show env
</pre>

It is also possible to prune this list by tags via
<pre>
 $ ck show env --tags=gcc
</pre>

You can see how a meta of one of the added ''env'' entries look like via
<pre>
 $ ck load `ck search env --tags=gcc` --min
</pre>

You can also see a generated environment script on a Linux host as follows
<pre>
 $ CID=`ck search env --tags=gcc` ; P=`ck find $CID`; cat $P/env.sh
</pre>

The idea is that when your research project needs a compiler,
you can query a CK to find such environment, call it, and then call a compiler, i.e.
<pre>
 $ CID=`ck search env --tags=gcc` ; P=`ck find $CID`; . $P/env.sh ; which $CK_CC ; $CK_CC --version
</pre>

However, do not worry, CK automates this too as will be shown in this section below!

=== Automating installation of a missing software ===

Whenever a required software is not found, rather then asking a user 
to install it, we've implemented a CK functionality to automatically
attempt to install it using '''package''' module.

''Package'' entries describe how to install a specific version of a given software 
using ''install.sh'' script on a Linux host or ''install.bat'' on a Windows host.
Entries may even contain a package for this software or contain instructions about
how to download it (using ''wget'' or ''git'' for example). 

For example, you can list all available packages in the public ''ck-caffe'' GitHub repository 
(intended to unify benchmarking and optimization of a [http://caffe.berkeleyvision.org Caffe Deep Learning framework]
across multiple platforms) via
<pre>
 $ ck pull repo --url=https://github.com/dividiti/ck-caffe
 $ ck list ck-caffe:package:*
</pre>

You can also list only packages related to Caffe via
<pre>
 $ ck search package --tags=caffe
</pre>

or related to Caffe models via
<pre>
 $ ck list package:*caffemodel*
</pre>

You can then install a required packages simply as follows:
<pre>
 $ ck install package:caffemodel-bvlc-googlenet
 $ ck install package:imagenet-2012-val
 $ ck install package:lib-caffe-bvlc-master-cuda
</pre>

Note, that if a package has other software dependencies, CK will attempt
to automatically detect and register or install them too!

You may see a meta description of a ''imagenet-2012-val'' package as follows:
<pre>
 $ ck load package:imagenet-2012-val --min
</pre>

Similarly to ''soft'' entries, we also attempted to use keys as self-explanatory as possible in the ''package'' entries:

<pre>
{
  "check_exit_status": "yes",
  "customize": {
    "extra_dir": "",
    "force_ask_path":"yes",
    "no_os_in_suggested_path": "yes", 
    "no_ver_in_suggested_path": "yes", 
    "install_env": {
       "IMAGENET_VAL_URL":"http://www.image-net.org/challenges/LSVRC/2012/nnoupb/ILSVRC2012_img_val.tar",
       "IMAGENET_VAL_MD5":"29b22e2961454d5413ddabcf34fc5622"
    },
    "version": "2012"
  },
  "deps": {
  },
  "need_cpu_info": "no",
  "end_full_path": {
    "linux": "ILSVRC2012_val_00000001.JPEG"
  }, 
  "process_script": "install",
  "soft_uoa": "ff47fc6a33b4b03b",
  "suggested_path": "dataset-imagenet-ilsvrc2012-val",
  "tags": [
    "dataset", 
    "imagenet", 
    "raw",
    "val",
    "caffe",
    "ilsvrc2012"
  ]
}
</pre>

Note, that ''soft_uoa'' points to the UID of the related ''soft'' entry for this package 
to let CK automatically set up and register environment after this package is installed.
By default, packages are installed in the $HOME/CK-TOOLS directory on Linux or %USERPROFILE%\CK-TOOLS
on Windows.

You can also see the installation script as follows:
<pre>
 $ cat `ck find package:imagenet-2012-val`/install.sh
</pre>

You can help the community by sharing more packages using above example as a template!

=== Using virtual environment for binary packages ===

CK also allows ùòó to start virtual environment similar to Python and Conda 
but for binary packages installed via CK as follows:

<pre>
 $ ck virtual env --tags=gcc
  or
 $ ck virtual env:{UID from "ck show env"}
  or
 $ ck virtual env {UID1 from "ck show env"} {UID2 from "ck show env"} {UID3 from "ck show env"}
</pre>

These commands will pre-set environment for one (or more CK environments) 
and will open an interactive OS shell.

=== Registering software for a different target device ===

Sometimes we need to install software on our host while it is intended 
for another target device such as Android and Windows-based mobile phones
(compilers, libraries, auxiliary tools and scripts). 

Hence, we provided an option ''--target_os'' in the CK to let users
specify a target OS/arch tuple stored using CK ''os'' module
from the ''ck-env'' repository.

You can see available OS/arch tuples via
<pre>
 $ ck list os
</pre>

For example, if you want to detect GCC from Android NDK for Android21 target
with ARM64 (Samsung Galaxy S7), you can find the most close ''os'' entry 
and then add it to the ''ck detect soft'' command as follows:

<pre>
 $ ck list os:android*
 $ ck detect soft:compiler.gcc.android.ndk --target_os=android21-arm64
</pre>

You can see meta information of this ''os:android21-arm64'' meta via
<pre>
 $ ck load os:android21-arm64 --min
</pre>

Now, you can see all software registered for this target via
<pre>
 $ ck show env --target_os=android21-arm64
</pre>

You can also install (and possibly build) packages (such
as XOpenME interface to instrument programs and expose
their parameters via JSON from the ''ck-autotuning'' repo)
for this target via
<pre>
 $ ck pull repo:ck-autotuning
 $ ck install package:lib-rtl-xopenme --target_os=android21-arm64
</pre>

=== Detecting and unifying platform properties ===

Researchers often write ad-hoc scripts to detect various properties of the host 
and target machine. We decided to unify this process and provided
several CK modules ''platform.os'', ''platform.cpu'', ''platform.gpu'',
''platform.nn'' and ''platform'' with ''detect'' function 
to obtain OS,CPU,GPU,Neural Network Accelerator,
and general platform properties respectively and record them 
in JSON format. 

For example, you can obtain your host OS and CPU properties via 
<pre>
 $ ck detect platform.os
 $ ck detect platform.gpu
</pre>

or you can detect all available properties and output in JSON via 
<pre>
 $ ck detect platform --out=json
</pre>

You can also detect properties of target devices other than your host
(such as Android) as follows:
<pre>
 $ ck detect platform --target_os=android21-arm64
</pre>

If you have more than one Android device connected, you can
find its UID via ''adb devices'' and then specify it via ''--target_device_id''
as follows:
<pre>
 $ ck detect platform --target_os=android21-arm64 --target_device_id={take from "adb devices"}
</pre>

Finally, ''platform.init'' entries keep various auxiliary scripts and tools 
required for different platforms (for example, to read or set CPU and GPU
frequency, set frequency governors, measure power consumption, etc). 
We plan to extend it in the future (including auto-detection of a correct platform).
You can obtain a list of available ones via:
<pre>
 $ ck list platform.init
</pre>

Note that other repositories may provide similar modules for a specialized hardware.
For example, repository ''ck-autotuning'' has a module to detect GPGPU properties
(currently CUDA and OpenCL capabilities):
<pre>
 $ ck pull repo:ck-autotuning
 $ ck detect platform.gpgpu
</pre>

Our idea is to let the community collaboratively extend these modules
or add new via CK and GitHub while unifying their output (properties) 
across various platforms including Linux, MacOS, BSD, Windows, Android, etc.
In the future, we may be interested to add more tools such as 
[https://www.open-mpi.org/projects/hwloc/ hwloc] to the CK.

The community can also extend and reuse related CK entries with platform properties.
For example, we also started recording and publicly share properties of various
platforms in the CK format during our program/compiler crowdtuning campaign 
at [https://github.com/ctuning/ck-crowdtuning-platforms GitHub].

You can easily obtain this repository (continuously updated) and use it 
for your own research or to embed it to your tools via
<pre>
 $ ck pull repo:ck-crowdtuning-platforms
</pre>

You can see the online list of the above platforms
at [http://cknowledge.org/repo] (see "Participated Platforms").

=== Implementing portable and customizable workload template (example of a universal workload characterization) ===

Above approach provided all the basic blocks needed to quickly prototype
various portable experimental workflows independent of software and hardware,
while reusing and cross-linking shared CK entries via JSON meta and CK UIDs.
It is vital to enable collaborative and reproducible computer systems' research.

For example, we used all above functionality to involve the community 
and make our machine learning based crowd-tuning, autotuning, run-time adaptation and SW/HW co-design techniques 
practical ([[Demo-ARM-TechCon'16|1]], 
[http://bit.ly/ck-date16 2], [http://arxiv.org/abs/1506.06256 3], [https://hal.inria.fr/hal-01054763 4],
[https://scholar.google.com/citations?view_op=view_citation&hl=en&user=IwcnpkwAAAAJ&citation_for_view=IwcnpkwAAAAJ:LkGwnXOMwfcC 5],
[http://arxiv.org/abs/1407.3487 6]) as follows.

We've implemented module '''program''' from the ''ck-autotuning'' repository
as a universal workflow template with JSON API
to be able to share various programs, benchmarks, kernels, codelets in
a platform-independent format, describe their software dependencies,
compile and run them with different optimization choices 
for any target device, and record their behavior 
in a unified JSON.

For example, let us have a look at the popular program ''susan'' to detect image corners
that we have shared in the CK format in the ''ctuning-programs'' repository. You can obtain,
compile and run it on your machine simply as follows:
<pre>
 $ ck pull repo:ctuning-programs
 $ ck compile program:cbench-automotive-susan --speed
 $ ck run program:cbench-automotive-susan
</pre>

The module ''program'' will automatically detect available compiler
on your host machine required to compile this program, set its environment,
compile program, and ask you to select possible command line to run this program 
(since it can detect corners and edges of an image or smooth it). 

Also note that you will be asked to select a dataset that can fit this program.
Datasets are recorded and shared in the CK using ''dataset'' module from the
same repository. You can see all available datasets in the CK via
<pre>
 $ ck list dataset
</pre>

You can also list only jpeg datasets via
<pre>
 $ ck search dataset --tags=jpeg
</pre>

Datasets are described using JSON meta. For example,  ''dataset:image-jpeg-0001'' 
has the following description including list of files, tags and publications where
it was used:
<pre>
 $ ck load dataset:image-jpeg-0001 --min
</pre>

You can list files in this entry as follows:
<pre>
 $ ck list_files dataset:image-jpeg-0001
</pre>

Let us have a closer look at the ''susan'' entry. It has ''susan.c''
source file and the following partially self-explanatory JSON meta:
<pre>
 $ ck load program:cbench-automotive-susan --min
</pre>

<pre>
{
  "backup_data_uid": "ffbf51c23a91343c", 
  "build_compiler_vars": {
    "XOPENME": ""
  }, 
  "compile_deps": {
    "compiler": {
      "local": "yes", 
      "name": "C compiler", 
      "sort": 10, 
      "tags": "compiler,lang-c"
    }, 
    "xopenme": {
      "local": "yes", 
      "name": "xOpenME library", 
      "sort": 20, 
      "tags": "lib,xopenme"
    }
  }, 
  "compiler_env": "CK_CC", 
  "data_name": "cbench-automotive-susan", 
  "extra_ld_vars": "$<<CK_EXTRA_LIB_M>>$", 
  "main_language": "c", 
  "process_in_tmp": "yes", 
  "program": "yes", 
  "run_cmds": {
    "corners": {
      "dataset_tags": [
        "image", 
        "pgm", 
        "dataset"
      ], 
      "hot_functions": [
        {
          "name": "susan_corners", 
          "percent": "95"
        }
      ], 
      "ignore_return_code": "no", 
      "run_time": {
        "fine_grain_timer_file": "tmp-ck-timer.json", 
        "run_cmd_main": "$#BIN_FILE#$ $#dataset_path#$$#dataset_filename#$ tmp-output.tmp -c", 
        "run_cmd_out1": "tmp-output1.tmp", 
        "run_cmd_out2": "tmp-output2.tmp", 
        "run_correctness_output_files": [
          "tmp-output.tmp", 
          "tmp-output2.tmp"
        ], 
        "run_output_files": [
          "tmp-output.tmp", 
          "tmp-ck-timer.json"
        ]
      }
    }, 
    "edges": {
      "dataset_tags": [
        "image", 
        "pgm", 
        "dataset"
      ], 
      "hot_functions": [
        {
          "name": "susan_edges", 
          "percent": "70"
        }, 
        {
          "name": "susan_thin", 
          "percent": "18"
        }
      ], 
      "ignore_return_code": "no", 
      "run_time": {
        "fine_grain_timer_file": "tmp-ck-timer.json", 
        "run_cmd_main": "$#BIN_FILE#$ $#dataset_path#$$#dataset_filename#$ tmp-output.tmp -e", 
        "run_cmd_out1": "tmp-output1.tmp", 
        "run_cmd_out2": "tmp-output2.tmp", 
        "run_correctness_output_files": [
          "tmp-output.tmp", 
          "tmp-output2.tmp"
        ], 
        "run_output_files": [
          "tmp-output.tmp", 
          "tmp-ck-timer.json"
        ]
      }
    }, 
    "smoothing": {
      "dataset_tags": [
        "image", 
        "pgm", 
        "dataset"
      ], 
      "hot_functions": [
        {
          "name": "susan_smoothing", 
          "percent": "98"
        }
      ], 
      "ignore_return_code": "no", 
      "run_time": {
        "fine_grain_timer_file": "tmp-ck-timer.json", 
        "run_cmd_main": "$#BIN_FILE#$ $#dataset_path#$$#dataset_filename#$ tmp-output.tmp -s", 
        "run_cmd_out1": "tmp-output1.tmp", 
        "run_cmd_out2": "tmp-output2.tmp", 
        "run_correctness_output_files": [
          "tmp-output.tmp", 
          "tmp-output2.tmp"
        ], 
        "run_output_files": [
          "tmp-output.tmp", 
          "tmp-ck-timer.json"
        ]
      }
    }
  }, 
  "run_vars": {
    "CT_REPEAT_MAIN": "1"
  }, 
  "source_files": [
    "susan.c"
  ], 
  "tags": [
    "cbench", 
    "lang-c", 
    "susan", 
    "automotive", 
    "benchmark", 
    "program", 
    "small", 
    "crowd-tuning"
  ], 
  "target_file": "a"
}
</pre>

The most important keys here are:

* ''source_files'' - program source files;
* ''tags'' - list of user-friendly tags to classify and find this program;
* ''compile_deps'' - software dependencies required to compile this program:

<pre>
  "compile_deps": {              
    "compiler": {                # specifies that CK should find CK environment with a C compiler
                                 # by default, we provided pre-installed environments for GCC
      "local": "yes", 
      "sort": 10, 
      "tags": "compiler,lang-c"  
    }, 

    "xopenme": {                 # specifies dependency on our xOpenME library (stripped plugin based framework)
                                 #  which is used to instrument programs and expose
                                 #  various run-time features in JSON format.
                                 # You may keep this dependency even if you don't use 
                                 #  this library (since we use it in most of CK benchmarks and 
                                 #  you may want to use and extend it in the future)
                                 #  or you can remove this dependency.
      "local": "yes", 
      "sort": 20, 
      "tags": "lib,xopenme"
    }
  }, 
</pre>

* ''build_compiler_vars'' - build variables which will be added to the compilation command line. They will be likely prefixed with -D on Linux and with /D on Windows (this information is set by the compiler CK environment).
* ''run_cmds'' - available command lines that may invoke various algorithms inside a given program (such as detecting corners, edges, etc):

<pre>                           
  "run_cmds": {                

    "corners": {               # User key describing a given execution command line

      "dataset_tags": [        # Data set tags - will be used to query CK
        "image",               # and automatically find related entries such as images
        "pgm", 
        "dataset"
      ], 

      "run_time": {            # Next is the execution command line format
                               # $#BIN_FILE#$ will be automatically substituted with the compiled binary
                               # $#dataset_path#$$#dataset_filename#$ will be substituted with
                               # the first file from the CK data set entry (see above example
                               # of adding new data sets to CK).
                               # tmp-output.tmp is and output file of a processed image.
                               # Basically, you can shuffle below words to set your own CMD

        "run_cmd_main": "$#BIN_FILE#$ $#dataset_path#$$#dataset_filename#$ tmp-output.tmp -c", 

        "run_cmd_out1": "tmp-output1.tmp",  # If !='', add redirection of the stdout to this file
        "run_cmd_out2": "tmp-output2.tmp",  # If !='', add redirection of the stderr to this file

        "run_output_files": [               # Lists files that are produced during
                                            # benchmark execution. Useful when program
                                            # is executed on remote device (such as
                                            # Android mobile) to pull necessary
                                            # files to host after execution
          "tmp-output.tmp", 
          "tmp-ck-timer.json"
        ],


        "run_correctness_output_files": [   # List files that should be used to check
                                            # that program executed correctly.
                                            # For example, useful to check benchmark correctness
                                            # during automatic compiler/hardware bug detection
          "tmp-output.tmp", 
          "tmp-output2.tmp"
        ], 

        "fine_grain_timer_file": "tmp-ck-timer.json"  # If XOpenME library is used, it dumps run-time state
                                                      # and various run-time parameters (features) to tmp-ck-timer.json.
                                                      # This key lists JSON files to be added to unified 
                                                      # JSON program workflow output
      },

      "hot_functions": [                 # Specify hot functions of this program
        {                                # to analyze only these functions during profiling
          "name": "susan_corners",       # or during standalone kernel extraction
          "percent": "95"                # with run-time memory state (see "codelets"
                                         #  shared in CK repository from the MILEPOST project
                                         #  and our recent papers for more info)
        }
      ] 

      "ignore_return_code": "no"         # Some programs have return code >0 even during
                                         # successful program execution. We use this return code
                                         # to check if benchmark failed particularly during
                                         # auto-tuning or compiler/hardware bug detection
                                         #  (when randomly or semi-randomly altering code,
                                         #   for example, see Grigori Fursin's PhD thesis with a technique
                                         #   to break assembler instructions to detect 
                                         #   memory performance bugs) 
    }, 
    ...
  }, 
</pre>

* ''run_vars'' - environment variables required before running this program.

Furthermore, ''program'' module can also take ''--target_os'' and ''--target_device_id'' as input
to build and run this program on a remote device.

For example, it is possible to run it on your Android mobile phone or tablet connected via ADB as follows:
<pre>
 $ ck compile program:cbench-automotive-susan --speed --target_os=android19-arm
 $ ck run program:cbench-automotive-susan --target_os=android19-arm
</pre>

=== Chaining CK modules into experiment pipelines as LEGO (TM) ===

Above approach allows computer systems' researchers avoid wasting considerable amount of 
time writing their own ad-hoc experimental workflows for various architectures.
Instead, they can reuse CK ''program'' module with shared programs and datasets, and 
focus on new experiments and innovation.

It is possible to easily integrate ''program'' with other scripts or CK modules 
due to a unified JSON input/output. It is possible to obtain API for each module's action via
<pre>
 $ ck compile program --help
 $ ck run program --help
</pre>

It is also possible to prepare ''input.json'' as follows

<pre>
 {
  "data_uoa":"cbench-automotive-susan", 
  "speed":"yes",
  "target_os":"android19-arm",
  "out":"json_file",
  "out_file":"output.json"
 }
</pre>

and then compile program with this input file, while producing ''output.json'':
<pre>
 $ ck compile program @input.json
</pre>

It is also possible to compile program from another module or python script via
''access'' function from the CK kernel
<pre>
    r=ck.access({"action":"compile",
                 "module_uoa":"b0ac08fe1d3c2615", 
                 "data_uoa":"cbench-automotive-susan", 
                 "speed":"yes",
                 "target_os":"android19-arm"})
    if r['return']>0: return r
    print (r)
</pre> 

Note, that instead of ''program'' we used its alias ''b0ac08fe1d3c2615'' 
(obtained via ''ck info module:program'') since we strongly recommend
to reference other modules or data from within CK via their UID and not alias,
as described [[Development#Referencing_other_modules_and_entries|here]].

You may be interested to have a look at the implementation 
of the ''program'' module to understand above concepts better:
<pre>
 $ cat `ck find module:program`/module.py
</pre>

Next, we've created a higher-level function ''pipeline'' in this module to 
enable reproducible experimentation by chaining other CK modules to compile and run
code several times while setting and monitoring CPU and GPU frequency between experiments,
profiling code, extracting program and dataset features, performing basic statistical 
analysis of results, and so on. This experimental pipeline is continuously extended by the community to chain new tools
when they become available such as [ http://github.com/dividiti/dvdt-prof dividiti's OpenCL profiler].
You can see all currently available options via
<pre>
 $ ck pipeline program --help
</pre>

This function also unifies the input and output API according to our concept of collaborative 
and machine-learning based program auto-tuning and crowd-tuning as a natural science
(see [http://arxiv.org/abs/1506.06256 PDF]). Basically we expose four main keys in the API: 
* design and optimization '''choices'''
* multiple '''characteristics'''
* hardware and software '''features'''
* run-time '''state'''

Such unification, in turn, allowed us to implement a universal and multi-objective
autotuner that takes as input any other module with a ''pipeline'' function,
start exploring exposed ''choices'', applies Pareto filter and complexity reduction 
(if needed), and records behavior in a '' local'' CK repository using ''experiment'' 
module as conceptually shown in the following figure:

[[https://github.com/ctuning/ck-guide-images/blob/master/image-pipelines2.png]]

For example, you can invoke compiler flags autotuning of the previously mentioned ''susan'' program
with a selected data set on your machine simply as follows:
<pre>
 $ ck autotune program:cbench-automotive-susan
</pre>

CK will then automatically detect available compilers, ask you to select a specific
version, will select its flags, embed it to the "choices" input key, and will perform 30 iterations with random selection of flags.
At the end, CK will report you which CK entry your results are in, and how to visualize
results using CK module ''graph'' from the ''ck-analytics'' repository.

Again, you can easily retarget autotuning via
<pre>
 $ ck autotune program:cbench-automotive-susan --target_os=android19-arm
 $ ck autotune program:cbench-automotive-susan --target_os=mingw-64
 ...
</pre>

You may check available compiler descriptions via
<pre>
 $ ck list compiler
</pre>

You can also see an example of compiler choices for GCC 6.1.0 in CK format via
<pre>
 $ ck load compiler:gcc-6.1.0-auto --min
</pre>

We expect that users will be gradually add more compiler versions
or provide more optimization flags and passes to the meta.

We've also implemented a CK machine learning module ''model''
with our JSON API and with 3 functions ''build'' (to build a predictive model), 
''validate'' (to cross-validate new models) and ''use''
to predict values or classes (such as optimizations).
It is available in the ''ck-analytics'' repository and attempts
to unify various available regression and classification algorithms
which users can embed into their pipelines.

You can find several related demos (including decision trees, 
unified statistical analysis and graph capabilities in the CK) 
in the following ''demo'' entries:
<pre>
 $ ck pull repo:ck-analytics
 $ ck list ck-analytics:demo:*
</pre>

Just navigate to any of the above directories and run demo scripts there with json inputs:
<pre>
 $ cd `ck find demo:ml-decision-tree`
 $ ./model-sklearn-dtc-build.bat
 $ ./model-sklearn-dtc-validate.bat
 $ ./model-sklearn-dtc-use.bat
</pre>

Note, that ''model'' module may require ''sklearn'', ''math'', ''matplotlib'', ''numpy'' Python packages
as well as ''dot'' tool installed on your system. If you use [https://www.continuum.io/downloads Anaconda Scientific Python], 
you will have most of those Python packages already installed.

After our approach of accessing various machine learning algorithms via a web service
provided in the [cTuning.org] since 2009 gained considerable popularity, we extended 
this concept using simple web server integrated with CK. For example, [http://cknowledge.org/repo our live repo]
provides an access to all above ML techniques via CK web service with unified JSON API!
You can see if this module is available at the remote server using CK simply as follows:
<pre>
 $ ck list remote-ck:module:model*
</pre>

At the same time, we work with the community to gradually add more machine learning 
algorithms including recent DNN frameworks ([http://github.com/dividiti/ck-caffe Caffe], 
[http://github.com/ctuning/ck-tensorflow TensorFlow] and others) which can be accessible 
in a unified way via CK web services with JSON API, and can be easily
integrated with your own AI-based projects.

=== Implementing portable experiment crowdsourcing ===

Integrated CK web-service with JSON API, also makes it relatively straightforward
to record benchmarking and autotuning results in some remote server rather than 
in the local repository of the user machine. 
This should then be enough to start collaboratively benchmarking, tuning and 
learning behavior of shared workloads across multiple systems provided by volunteers,
exchange results via public (or private) repositories of knowledge, 
and even classify and predict optimizations when enough knowledge is collected.

We've implemented several several crowd-tuning scenarios such as 
GCC and LLVM compiler flag multi-objective autotuning in a ''ck-crowdtuning'' repository.
You can obtain it and start immediately participating in collaborative
performance tuning via
<pre>
 $ ck pull repo:ck-crowdtuning
 $ ck crowdtune program
</pre>

All the results are publicly shared in the CK-based public repository
at [http://cknowledge.org/repo]. This dashboard is implemented 
in a module ''program.optimization'' via ''show'' function which
returns prepared HTML while cross-linking all available information
in the repository about hardware, compilers, workloads and optimizations.

Furthermore, unified JSON API of the CK web service allowed us to implement
a simple Android application that can let volunteers use their mobile phones
and tablets to participate in crowd-tuning. You can download this application
via [https://play.google.com/store/apps/details?id=openscience.crowdsource.experiments Google Play Store] 
and get its sources at [https://github.com/ctuning/crowdsource-experiments-using-android-devices GitHub].
In fact, this application is a universal framework for crowdsourcing experiments
since it simply queries available public servers for available experiment packs,
downloads and runs them, and then send required statistics back to the server.

We now continue adding more collaborative optimization scenarios 
such as OpenCL/CUDA/CPU-based library crowd-tuning (see our [http://github.com/dividiti/ck-caffe CK-based CAFFE DNN framework],
[http://github.com/dividiti/gemmbench CK-GEMMBENCH]) and compiler bug detection 
(see [https://github.com/ctuning/ck-clsmith CK-powered CLSMITH])
with the help of the community, [http://dividiti.com dividiti] and the non-profit [http://cTuning.org cTuning foundation].

We also started converting all our past research techniques to CK 
to help the community not only reproduce our past research, but also build upon it 
(see [http://github.com/ctuning/reproduce-milepost-project CK-powered MILEPOST GCC]
and our [http://ctuning.org/reproducibility-wiki initiative on reproducible research]).

The community also helps us add more realistic workloads (programs, benchmarks, kernels and datasets),
collaboratively crowd-benchmark and crowd-tune them across as many platforms 
as possible, continuously exchange optimization knowledge via our open repository 
[http://cknowledge.org/repo], and then extrapolate it to suggest 
how to build next generation of efficient self-tuning computer systems 
while dramatically reducing development costs (see our [[Publications|publications]] for more details) -
please join our collaborative effort!

== Installing packages to env entries rather than CK_TOOLS ==

By default, CK installs packages in the {USER dir}/CK_TOOLS directory,
while creating an associate "env" entry in the CK "local" repository.

However, we realized that it is actually possible to install packages
directly in their CK "env" entries. In such case it is very easy to remove
unused or outdated entries immediately with their installed packages!

Therefore, we added such an experimental mode to install packages directly 
to CK "env" entries rather than to CK_TOOLS directories. You can turn it on
via 
```
 $ ck setup kernel --var.install_to_env=yes
```

You can turn it off via
```
 $ ck setup kernel --var.install_to_env=no
```

Note that when package installation starts (and not yet completed), 
CK adds 'tmp' tag to a newly created entry. This means that if package 
installation failed, you will still have a temporal env entry which can
be easily deleted via
```
 $ ck rm env:* --tags=tmp -f
```

=== Related projects ===

There are two interesting and useful projects to automate installation of 
HPC packages while supporting multiple software versions:
* [https://hpcugent.github.io/easybuild EasyBuild]
* [https://github.com/LLNL/spack Spack]

CK package manager also has some overlapping functionality with these tools,
but the main difference is our high-level JSON API and meta information allowing
us to directly integrate this package manager with CK high-level experimental workflows!

The community can also share software descriptions and packages 
as CK entries in their own public or private repositories in a decentralized way
(see [https://github.com/ctuning/ck-env/tree/master/soft CK soft entries])!

We can also retarget our package manger to any OS (via CK "os" entries)
and currently support Linux, Windows, MacOS and Android.

See example of a portable and customizable CK workflow transparently using our
package manager in the following CGO'17 distinguished artifact: 
[https://github.com/SamAinsworth/reproduce-cgo2017-paper GitHub], 
[http://ctuning.org/ae/resources/paper-with-distinguished-ck-artifact-and-ae-appendix-cgo2017.pdf Paper with AE appendix and CK workflow], 
[https://github.com/SamAinsworth/reproduce-cgo2017-paper/files/618737/ck-aarch64-dashboard.pdf PDF snapshot of the interactive CK dashboard]
and ReQuEST'18 @ ASPLOS'18 submission: [https://github.com/dividiti/ck-request-asplos18-mobilenets-armcl-opencl].

[http://acm.org ACM] plans to integrate CK with the ACM Digital Library to share artifacts
as portable and reusable components: see [https://www.acm.org/publications/dl-pilot-integrations ACM pilot integrations].
For example, they converted artifacts from SC'16 paper to the CK format: see [https://dl.acm.org/citation.cfm?doid=2807591.2807619 see "source materials"].

We plan to discuss possible collaboration and integration between CK and spack at SC'18 (see [http://rescue-hpc.org ResCuE-HPC'18 workshop])!

== Questions and comments ==

You are welcome to get in touch with the [[Contacts|CK community]] if you have questions or comments!
