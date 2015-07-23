''[[|Home]]''

CK web service, originally used to exchange knowledge and browse repository, 
can be easily used as a simple and personal web server similar to Drupal
and Mediawiki, but using CK repository with Hadoop-based ElasticSearch
instead of MySQL databases. Furthermore, it makes it possible to easily 
embed output of various CK modules to create [[Advanced_usage_interactive|live and interactive content]]
(interactive graphs, interactive articles, etc). 

Here, we will demonstrate another CK usage - we convert interactive 
(but relatively slow) websites into traditional static html pages that 
can be uploaded to standard web services. 

We use such approach to create two websites:
* [[http://fursin.net Grigori Fursin's personal website]]
* [[http://adapt-workshop.org ADAPT workshop website (will be updated in August)]]

We shared ADAPT workshop website as standard CK repository via GITHUB.
It is possible to obtain it simply as:
 > ck pull repo:ck-web-adapt-workshop

All ADAPT files (html templates, html pages, css styles, images, etc) can be found
in ''wfe:adapt-workshop'' entry:
 > ck find wfe:adapt-workshop

The meta description of this entry (''.cm/meta.json'') describes 
main html template used for all pages, global keywords, share code and top menu description:

 {
 "template_file": "_resources/_template.html",
 "menu_desc":[
   {
     "html_start":"<div id=\"ck_menu_0\"><div style=\"padding:3px;margin-top:6px;\">",
     "html_end":"</div></div>",
     "html_on_start":"<span id=\"ck_menu_text_0_selected\">",
     "html_on_end":"</span>",
     "html_off_start":"<span id=\"ck_menu_text_0\">",
     "html_off_end":"</span>",
     "nodes":[
       {"id":"index", "name":"Home", "link":"$#wfe_url_prefix_page#$index"},
       {"id":"cfp", "name":"CFP","link":"$#wfe_url_prefix_page#$cfp2016"},
       {"id":"program", "name":"Program","link":"$#wfe_url_prefix_page#$program2016"},
       {"id":"submission", "name":"Submission","link":"$#wfe_url_prefix_page#$submission"},
       {"id":"reproducibility", "name":"Reproducibility","link":"$#wfe_url_prefix_page#$reproducibility"},
       {"id":"prior", "name":"Prior workshops","link":"$#wfe_url_prefix_page#$prior_workshops"},
       {"id":"committees", "name":"Committees","link":"$#wfe_url_prefix_page#$committees"}
     ]
   }
 ],
 "global_keywords":"adapt workshop, self-tuning, adaptation, performance, energy, size, cost, reproducible experimentation, big data, predictive analytics",
 "share":" <!-- AddToAny BEGIN -->\n <div class=\"a2a_kit a2a_default_style\" style=\"margin:0 auto;font-size:12px;width:60px;\">\n  <a class=\"a2a_dd\" href=\"https://www.addtoany.com/share_save\">Share</a>\n </div>\n <script type=\"text/javascript\" src=\"//static.addtoany.com/menu/page.js\"></script>\n <!-- AddToAny END -->\n"
 }
