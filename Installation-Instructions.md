
* Download radialmenu and warmenu
* Download the latest master-branch of PD5M
* Move radialmenu, warmenu and PD5M to resource/ directory (or any category)
* Make sure that the warmenu-resource is called warmenu, or you'll need to edit the PD5M-__resource.lua
* Edit your server.cfg to include:

<pre><code>ensure warmenu
ensure radialmenu
ensure PD5M</code></pre>

* Open PD5M/Radialmenu/ directory. Move the files config.lua and radialmenu.lua to the radialmenu/ resource (replace the existing files)
* Open PD%M/Radialmenu/html directory. Move the file menu.html to the radialmenu/html/ resource (replace the existing file)