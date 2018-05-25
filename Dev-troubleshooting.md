# Initial setup issues

- `npm install` does not install `react-native`, this has to be installed manually
- `re-natal` also has to be installed manually
- `./re-natal enable-source-maps` complains about missing metro-bundler, so it again has to be installed manually. This deletes node_modules/metro and adds node_modules/metro-bundler
- after that `re-natal` is gone, so again `npm install re-natal`
- `react-native run-desktop` gives this:
```
Command failed: ./build.sh -e "node_modules/react-native-i18n/desktop;node_modules/react-native-config/desktop;node_modules/react-native-fs/desktop;node_modules/react-native-http-bridge/desktop;node_modules/react-native-webview-bridge/desktop;modules/react-native-status/desktop"
/path-to-status-react/modules/react-native-status/desktop/rctstatus.cpp:22:10: fatal error: 'libstatus.h' file not found
#include "libstatus.h"
         ^~~~~~~~~~~~~
1 error generated.
make[2]: *** [lib/CMakeFiles/react-native.dir/path-to-status-react/modules/react-native-status/desktop/rctstatus.cpp.o] Error 1
make[1]: *** [lib/CMakeFiles/react-native.dir/all] Error 2
make: *** [all] Error 2
```
After `npm install react-native` we get:
```
Command failed: ./build.sh -e "node_modules/react-native-i18n/desktop;node_modules/react-native-config/desktop;node_modules/react-native-fs/desktop;node_modules/react-native-http-bridge/desktop;node_modules/react-native-webview-bridge/desktop;modules/react-native-status/desktop"
CMake Error at CMakeLists.txt:18 (add_subdirectory):
  add_subdirectory given source
  "/path-to-status-react/desktop/../node_modules/react-native-i18n/desktop"
  which is not an existing directory.


CMake Error at CMakeLists.txt:18 (add_subdirectory):
  add_subdirectory given source
  "/path-to-status-react/desktop/../node_modules/react-native-config/desktop"
  which is not an existing directory.


CMake Error at CMakeLists.txt:18 (add_subdirectory):
  add_subdirectory given source
  "/path-to-status-react/desktop/../node_modules/react-native-fs/desktop"
  which is not an existing directory.


CMake Error at CMakeLists.txt:18 (add_subdirectory):
  add_subdirectory given source
  "/path-to-status-react/desktop/../node_modules/react-native-http-bridge/desktop"
  which is not an existing directory.

```
