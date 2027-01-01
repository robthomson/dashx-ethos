# 2.0.5

- Cache Lua modules as they are used so later starts can load compiled code. Outdated or unreadable caches are rebuilt automatically.

For manual updates, remove old .luac files before copying the new scripts.

***

# 2.0.4

 Improve memory usage
 
# 2.0.3

Improve smart fuel voltage support
Support ethos 26 themes
Small bug fixes

# 2.0.2

Fix bug when new theme chosen; resulting in dashboard not updating
Added ablity to scale the fuel locally for current sensors that are not accurate

# 2.0.1

Fix logo display
Improve log module

# 2.0.0

Total rewrite to simplify and save ram.

# 1.0.1-20251003

Snapshot relase with 'beta' support via themes for both inav and betaflight.  Elrs sensors are now also supported for the regular themes. 

# 1.0.0

Initial functional release of DashX. 

Install as follows:

-  Download the release version and extract the files to your radios sdcard.   The expected location is
   
   /scripts/dashx

   You would expext to see

   /script/dashx/main.lua
   /scripts/dashx/tasks
   etc

- Setup a full screen widget and choose 'DashX' from the list of widgets

- Go to model settings, page 2,  lua  and enable the 'DashX Background Tasks'

- You should now see a display on your radio with the voltage etc showing.

- Go to system -> dashx

  With the model connected; open the 'model menu'

  In 'Triggers' configure the two switches
  In 'Battery' confiure your battery parameters.

- Enjoy

# 0.0.2

Couple of really minor display fixes for i18n text

#  0.0.1

Release 0.0.1 of DashX .  Lets give this a try and see what does/does not need work!
