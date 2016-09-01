To compile (and install) cosmo++ you need to use [cmake](https://cmake.org/). Cosmo++ depends on a few libraries for full functionality, but it can be compiled with any subset of them or even without any of them. However, the functionality will be limited if you compile without any other libraries, and it's usually easy to tell what will be missing if you don't include a certain dependency (for example, if you don't link it against the Planck likelihood code then the Planck likelihood calculation functionality will be missing from cosmo++).

##Simple install

1. You first need to create a cmake_settings.txt file in the main directory of cosmo++. Simply copy cmake_settings_template.txt to cmake_settings.txt. If you don't edit it then it will not include any other dependency.
2. Create an 'install' directory anywhere you want to install cosmo++ header files and the library.