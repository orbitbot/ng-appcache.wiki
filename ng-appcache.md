Changelog:
==========

- [Version 2.0.0](https://github.com/orbitbot/ng-appcache/releases/tag/2.0.0):  
  Major version updated because of incompatible changes in the service API:
  - ```appcache.status``` returns the numerical status of ```window.applicationCache.status```, instead of a textual representation
  - ```appcache.textStatus``` returns the textual representation that was previously ```appcache.status```
  - ```appcache.abortUpdate()``` is no longer a promise-based method, and will instead return a boolean. ```true``` is returned if an ongoing application cache update is canceled, and ```false``` is returned in all other cases, even if no application cache exists for the page or the browser does not support application cache.

- [Version 1.0.0](https://github.com/orbitbot/ng-appcache/releases/tag/1.0.0):  
  Initial release.