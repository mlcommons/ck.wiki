''[[|Home]]''

CK component structure and support of web services makes it possible
to directly create interactive graphs, articles and other objects
integrated with HTML pages. 

At the moment this functionality is working well but on low SDK level,
i.e. it is not yet user-friendly to create such content. However,
it should not be difficult to provide extra high-level modules
to simplify creation of widgets. It is in our ToDo list and any help
or sponsorship will be really appreciated.

Here, we will just demonstrate a few examples of creating such
interactive content based on autotuning examples of an image processing
benchmark. The live examples can be seen here:
* http://cknowledge.org/repo/web.php?wcid=graph:
* http://cknowledge.org/repo/web.php?wcid=2d41f89bcf32d4d4:41f0ab84fcdd56c0
* http://cknowledge.org/repo/web.php?wcid=reports:

Above examples are available in ''ck-autotuning'' repository which can be obtained via
 > ck pull repo:ck-autotuning

It is possible to perform compiler flag autotuning of ''cbench-automotive-susan'' benchmark
via scripts from ''demo:cbench-automotive-susan'' entry:
 > ck find demo:cbench-automotive-susan
 > switch to above path
 > ./_clean_program_pipeline.sh
 > ./_setup_program_pipeline.sh
 > ./autotune_program_pipeline_i100.sh

During this autotuning, experimental results are recorded in 
''experiment:demo-autotune-flags-susan-linux-i100'' entry.

Then, it is possible to record a graph in PNG format 
(can be other formats including jpeg and PDF) 
into ''graph:demo-autotuning-compiler-flags-susan-linux'' entry 
using prepared script:
 > ./plot_as_points_with_pareto_save_to_file.sh

This script is customized via ''plot_as_points_with_pareto_save_to_file.json'':

 ...
  "out_repo_uoa":"ck-autotuning",
  "out_data_uoa":"demo-autotuning-compiler-flags-susan-linux",
  "out_to_file":"2d_points_time_vs_size_with_pareto.png",
  "save_table_to_json_file":"2d_points_time_vs_size_with_pareto.json",
  "save_table_to_csv_file":"2d_points_time_vs_size_with_pareto.csv"
 }

It specifies where to record PNG file (repo and entry UOA) as well as 
experimental table and CSV file (useful to rebuild graphs interactively)
or allowing the community to process table via their own third-party
tools such as Microsoft Excel, MATLAB, OpenOffice, etc.

The non-user friendly part is to prepare meta-information of 
the graph entry ''graph:demo-autotuning-compiler-flags-susan-linux'' 
to tell CK how to produce interactive HTML - we skip this part
and let you check it yourself via:
 > ck load graph:demo-autotuning-compiler-flags-susan-linux

You can now start you local CK web server:
 > ck start web

And then visualize this graph via:
 > firefox http://localhost/ck/repo/web.php?wcid=graph:demo-autotuning-compiler-flags-susan-linux

This shows that you can not only share artifacts and workflows via
CK repositories but also interactive graphs and reports making
it much more convenient for the community or reviewers to test/validate
your approach.

Furthermore, it is possible even to push output of benchmarks 
(such as slambench) directly to pages thus sharing efficient live demos 
and live reports as briefly described [[Getting_started_guide_example3|here]]:
* http://cknowledge.org/repo/web.php?wcid=1e348bd6ab43ce8a:3d487daf942ff64b

We plan to gradually improve this documentation. If you are interested
in this functionality, please talk to us [[Contacts|directly]].
