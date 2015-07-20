''[[|Home]]''

Unfortunately, academic promotion in computer engineering is still mainly based on a total number of publications rather than usefulness, statistical meaningfulness, availability of code and data, and reproducibility of experimental results. 

This means that researchers willing to spend much more time on carefully validating their results 
has a disadvantage and may easily loose competition.

We hope that CK with shared components and statistical analysis will help researchers quickly 
but rigorously validate their research ideas across many platforms and with the help of the community, while being able to publish truly novel techniques and share results (see our vision [https://hal.inria.fr/hal-01006563 paper]).

For all other researchers willing to publish incremental papers, we made a present: [http://cknowledge.org/repo/web.php?cid=dissemination.publication:template-joke&action=generate&html=yes automatic title generator]

You can run it from command line as following:
 > ck pull repo:ck-dissemination
 > ck generate dissemination.publication:template-joke

You can even customize it for your own needs by editing meta description of the ''dissemination.publication:template-joke'' entry:
 > ck find dissemination.publication:template-joke
 edit [found_path]/.cm/meta.json file
or
 > ck edit dissemination.publication:template-joke
 
Have fun!


  

