To compile (and install) cosmo++ you need to use [cmake](https://cmake.org/). Cosmo++ depends on a few libraries for full functionality, but it can be compiled with any subset of them or even without any of them. However, the functionality will be limited if you compile without any other libraries, and it's usually easy to tell what will be missing if you don't include a certain dependency (for example, if you don't link it against the Planck likelihood code then the Planck likelihood calculation functionality will be missing from cosmo++).

##Simple install

1. You first need to create a cmake_settings.txt file in the main directory of cosmo++. Simply copy cmake_settings_template.txt to cmake_settings.txt.
2. Create an 'install' directory anywhere you want to install cosmo++ header files and the library (and call it anything you like). Edit the cmake_settings.txt file and set `CMAKE_INSTALL_PREFIX` to point to that directory. You can also point to anywhere else you'd like to install cosmo++, such as `/usr/local` if you like.
3. Comment out everything else inside cmake_settings.txt except for the last line of `add_definitions`
4. Create a 'build' directory inside the main directory and switch into it. This will actually be a directory where the code will be compiled. You can, in fact create any directory anywhere you like and call it anything you like, but it's simpler to just make a 'build' directory inside the main directory.
5. Run `cmake ..` (if you created another build directory anywhere else then replace `..` with a path to the main directory of cosmo++).
6. Run `make`.
7. (Optional) run `make test` to run tests.
8. Run `make install` to install. If you don't have write access to the install directory you chose then you might have to do `sudo make install`.