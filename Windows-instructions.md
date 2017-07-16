To use CSTool on Windows 10 (Pro or Enterprise required), you need to install the following dependencies:
* [Anaconda](https://www.continuum.io/downloads#windows) (Python 3 version)
* [Docker](https://store.docker.com/editions/community/docker-ce-desktop-windows)
* [Git for Windows](https://git-scm.com/download/win)

Now open *Windows PowerShell* from the Start Menu and follow the instructions from the README file, with some modifications:
* Replace `python3` with `python`.
* **Skip** the two commands in the *create a virtual environment* step.

> If you get this error when installing: `numpy.distutils.system_info.NotFoundError: no lapack/blas resources found`, run the command `conda install scipy`, and try again.