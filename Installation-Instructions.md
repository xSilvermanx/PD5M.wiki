
1. Download [radialmenu](https://github.com/bepo13/FiveM-RadialMenu) and [warmenu](https://github.com/warxander/warmenu)
1. Download the latest master-branch of [PD5M](https://github.com/xSilvermanx/PD5M)
1. Move radialmenu, warmenu and PD5M to resource/ directory (or any category)
1. Make sure that the warmenu-resource is called warmenu, or you'll need to edit the PD5M-__resource.lua
1. Edit your server.cfg to include:

<pre><code>ensure warmenu
ensure radialmenu
ensure PD5M</code></pre>

6. Open PD5M/Radialmenu/ directory. Move the files config.lua and radialmenu.lua to the radialmenu/ resource (replace the existing files)
1. Open PD5M/Radialmenu/html directory. Move the file menu.html to the radialmenu/html/ resource (replace the existing file)