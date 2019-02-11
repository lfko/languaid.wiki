_Some witty remarks regarding BM and CI over here!_

### Build Management ###
Since python does not really offer a targetable build format like a jar I decided to build up an archive file (.zip, .gztar) as a result of the build process. There is no real support for this on Travis so far, so I have to do this manually via build script. The build script itself uses the python module `sdist` for creating the package. In order for this to wrap up, one has to create a setup.py and place it in the main directory of the project. 
This file is then called via python:
`sudo python setup.py sdist --formats=gztar,zip`
As a result it creates a new folder `dist` where it puts the archive files. These files contain the compressed project, which could then be easily extracted in the desired target directory.

### Continuous Integration ###
The application code is integrated in a Travis CI pipeline. With every commit a new build will be executed (in addition to this: a sonarcube metric will be generated). Also some unit test are used during the build to ensure that everything still works fine within the code. See the `.travis.yml` for the explicit setting.