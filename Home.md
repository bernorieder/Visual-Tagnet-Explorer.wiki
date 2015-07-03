### Introduction

A small script that connects to the Instagram API with a user's credentials, retrieves the latest media tagged with a specified term (via [this](https://instagram.com/developer/endpoints/tags/#get_tags_media_recent) API call), and creates:
- a tabular file containing a list of media with losts of meta-information;
- a tabular file with information on the users related to those media (additional information is retrieved via [this](https://instagram.com/developer/endpoints/users/#get_users) API call;
- a co-tag file (GDF format) to analyze e.g. in gephi;

### Credits

This script is written and maintained by [Bernhard Rieder](http://rieder.polsys.net), Associate Professor in [Media Studies](http://mediastudies.nl) at the [University of Amsterdam](http://uva.nl) and researcher with the [Digital Methods Initiative](https://www.digitalmethods.net).

It uses uses the [PHP Instagram API wrapper](https://github.com/cosenary/Instagram-PHP-API) by Christian Metz.

### Installation

You do not have to install this software to use it. There is a running version [here](https://tools.digitalmethods.net/netvizz/instagram/). But if you want your own installation:

This script requires a web server (tested: Apache on Linux) with PHP installed (tested: 5.3 and 5.4). The basic steps to install the script are: 
- download all the files and move them to a publicly accessible directory in your server environment (e.g. http://yourserver.com/instagram/);
- create a directory named "data" in the same place and make sure that the script has the permissions to write to the directory;
- register the script with Instagram (https://instagram.com/developer/clients/manage/) and make sure that the website URL is your public directory (e.g. http://yourserver.com/instagram/) and the redirect URI points to success.php (e.g. http://yourserver.com/instagram/success.php);
- copy the client ID and client secret to conf_example.php and rename it to conf.php;

If this does not work, please contact your institution's tech support for help and not the author.

### Screenshots

_The query interface:_

![](http://labs.polsys.net/tools/instagram/tagnet/ihe_form.png)

_The results page:_

![](http://labs.polsys.net/tools/instagram/tagnet/ihe_resultscreen.png)
