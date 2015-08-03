''[[|Home]]''


== Main shared modules and their actions (automatically generated) ==

* all - common operations for the whole CK
** pull - update CK and all repos
* announcements.funding - announcments about funding
* announcements.job - announcements about jobs
* choice - exploring choices in multi-dimensional spaces (customizing autotuning)
** make - make next choice in multi-dimensional space
** select_list - select from a list of choices in console mode
* class - universal classifications
* compiler - describing compilers and their optimization choices
** extract_to_pipeline - prepare compiler flag choices for universal tuning via program pipeline (experimental workflow)
* dataset - datasets
* dataset.features - dataset features
** convert_raw_rgb_image - convert raw RGB image to png (originally used for SLAM application tuning)
** extract - extract data set features
* demo - demos
* dissemination.announcement - dissemination: announcements
* dissemination.conference - dissemination: conference titles
* dissemination.event - dissemination: events
* dissemination.hardware - dissemination: hardware
* dissemination.journal - dissemination: journal titles
* dissemination.keynote - dissemination: keynotes
* dissemination.lecture - dissemination: lectures
* dissemination.patent - dissemination: patents
* dissemination.pitfall - dissemination: pitfalls
* dissemination.poster - dissemination: posters
* dissemination.presentation - dissemination: presentations
* dissemination.press-release - dissemination: press-releases
* dissemination.publication - dissemination: publications (can be interactive)
** generate - generate research paper title
* dissemination.publication.artifact - dissemination: artifacts along with publications
* dissemination.repo - dissemination: public repositories of knowledge/artifacts
* dissemination.soft - dissemination: software
* dissemination.workshop - dissemination: workhsop titles
* env - software environments (to abstract multiple tools and their versions)
** refresh - refresh environment setup (re-setup related software version)
** resolve - resolve all dependencies for a given software
** set - prepare and set environment for a given software
** show - show all installed software environments
* experiment - universal experiment entries
** add - process and add experiment
** convert_table_to_csv - Convert experiment table to CSV
** delete_points - delete multiple points from multiple entries
** filter - filter / pre-process data
** get - get points from multiple entries
** get_all_meta - get all meta information from all entries
** html_viewer - view experiment as html
** list_points - list all points in a given entry
** load_point - load all info about a given point (and subpoint)
** multi_stat_analysis - perform statistical analysis (with multiple points at the same time)
** replay - replay experiment == the same as reproduce
** reproduce - reproduce/replay/rerun a given experiment
** rerun - rerun experiment == the same as reproduce
** sort_table - sort table, substitute index with a sequence (html)
** stat_analysis - process multiple experimental results and perform statistial analysis (including expected values)
** substitute_x_with_loop - substitute x axis in table with a sequence
* experiment.view - customizable views for experiments
* fgg.misc - auxiliary functions shared by Grigori Fursin
** refresh_json - update json file
** replace_string_in_file - replace string in a file
* graph - universal graphs for experiments
** continuous_plot - update plot periodically (useful to demonstrate continuous experiments and active learning)
** html_viewer - view graph in html
** plot - plot graph
** replay - replay saved graph (to always keep default graphs for interactive papers)
* graph.dot - .dot graphs (graphviz - useful ot customize decision trees from predictive analytics)
** convert_to_decision_tree - convert .dot file a universal decision tree (useful before converting into C code for adaptive applications and libraries)
* index - indexing of CK entries via hadoop-based ElasticSearch to speed up search
** clean - flush whole index
** off - turn transparent indexing off
** on - turn transparent indexing on
** show - show transparent indexing status (ON or OFF)
** test - test ElasticSearch indexing server
* kernel - kernel configuration
** setup - setup CK (user, license, indexing, web service, etc)
* math.frontier - detecting (Pareto) frontier for multi-objective optimizations
** filter - filter experiments with multiple characteristics (performance, energy, accuracy, size, etc) to leave only points on a (Pareto) frontier
* math.variation - analyzing variation of experimental results (min,max,average,expected values,etc)
** analyze - analyze variation of experimental results including multiple expected values
* model - universal predictive modeling
** build - build predictive model
** convert_to_csv - convert table to CSV
** use - use existing model to predict values
** validate - validate predictive model (detect mispredictions, calculate RMSE, etc)
* model.r - predictive modeling via R
** build - build predictive model
** validate - validate predictive model
* model.sklearn - predictive modeling via python-based scikit-learn
** build - build predictive model
** convert_categories_to_floats - convert categories to floats
** validate - validate predictive model
* module - CK modules (aka wrappers or containers)
** add - add new module (aka plugin, wrapper, container) with a dummy python code
** show - list all modules with their actions (txt, html, mediawiki)
* organization - dissemination: organizations
* os - description of operating systems (OS)
** find_close - find the most close description for the host OS
* package - managing software packages (installing tools, registering in CK environments)
** install - install CK package (download a tool if needed, install it, and register environment
** setup - setup package (only register environment but do not install it)
* person - dissemination: people
** html_viewer - view person as html
* photo - photos (can be used as data sets)
* pipeline - defining universal pipelines (experiment workflows)
** autotune - perform autotuning of any available CK pipeline (workflow)
** run - run a given pipeline (workflow) once
** run_stat - run a given pipeline (workflow) N times and perform statistical analysis
** setup - setup a given pipeline (workflow) for execution/autotuning
* pipeline.cmd - demonstrating command line pipeline (for CMD-based autotuning)
** pipeline - run universal command line pipeline (demo)
* platform - detecting and describin platforms
** deinit - de-initialize device (put shared computational devices to powersave mode after experiments)
** detect - detect various properties (features) of a given platform
** exchange - exchange various information with a public server (for crowd-benchmarking/crow-tuning)
** get_from_wmic - get information from WMIC tool on Windows
** init_device - init remote device (useful when preparing shared computational device)
* platform.accelerator - describing and detecting platform's accelerators
** detect - detect various properties (features) of a given accelerator (GPU, FPGA, neural network accelerator, etc)
** set_freq - set frequency of a given acelerator (if supported)
* platform.cpu - describing and detecting platform's CPUs
** detect - detect various properties (features) of a given CPU
** set_freq - set frequency of a given CPU (if supported)
* platform.os - describing and detecting platform's operating systems
** detect - detect various properties (features) of a host and target OS
* program - program compilation and execution workflow (pipeline)
** autotune - universal, multi-objective, multi-dimensional software/hardware autotuning
** clean - clean temporal files and directories of a given program
** compile - compile a given program
** pipeline - universal program compilation and execution pipeline (workflow)
** run - run a given program
** select_uoa - select program UOA in console mode
* program.experiment.speedup - checking program speedups vs compiler flags vs data sets
** describe - describe experiment
** reproduce - reproduce experiment
* program.species - classification of similar programs using machine learning or manually by the community
* program.static.features - program semantic features
* qr-code - generating QR codes
** generate - generate QR code
* repo - CK repositories
** add - register new repository in CK
** create - register new repository in CK
** delete - remove repository from CK
** deps - resolve dependencies on other repositories for a given repository
** get_and_unzip_archive - (receive repository from web if needed in zip), unzip and register repository in CK
** import - register repository from current path in CK
** pull - if a given repository is shared, pull it from GIT
** push - if a given repository is shared shared, push and commit it to GIT
** recache - recache all local repositories (to speed up search)
** remove - remove repository from CK
** rm - remove repository from CK
** unzip - unzip entries from an archive to a given CK repository
** update - update repository description
** where - find local path to a given repository
** zip - archive repository to zip (can be shared with public, for Artifact Evaluation, etc)
* report - preparing experimental reports (html)
** html_viewer - view report as html
* research.topic - systematizing research topics
* scenario.compiler.flags - collective experiment: compiler flag tuning
** crowdtune - crowd-tune compiler flags (on-going)
* script - scripts
** run - run a given script (host OS dependent)
* soft - managing software (registering in CK environment)
** detect - detect version of a given software
** setup - setup CK environment for a given software
* table - preparing experimental tables (txt,html)
** draw - draw experiment table (in txt or html)
* test - functionality tests
** test - test CK functionality (under development)
* tmp - temporary code or data
* video - videos (can be used as data sets)
* web - CK web service
** start - start CK web service (by default at http://localhost:3344)
** test - test CK web service
* wfe - CK web front-end (browsing repository and entries, visualizing experiments, viewing interactive graphs and articles, etc)
** clean - clean tmp cache of a CK web service
** convert_ck_list_to_select_data - convert CK list to html to select data
** create_button - create html button
** create_input - create html search
** create_selector - create html universal selector
** index - browse CK repositories
** parse_txt - parse text or json files to process, high-light and cross-link special CK words including $#cm_, $#ck_, http ...
** process_all_pages - process all pages and convert them into static ones (to create static websites)
** process_ck_page - process special CK words in html pages
** start_form - start html form
** view_page - view a given CK page
** webadd - add/update CK entries via html
