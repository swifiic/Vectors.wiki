The code for the servers (sender and receiver) are split among three folders:

* `cfg`     - JSVM / Scalble video config files
* `scripts` - multiple scripts based on deplayment scenario - refer README here
* `src`     - SVC layer extraction at source and combination at sink/destination

## Installation

### Install SHVC

Checkout the code from SVN:

`svn export https://hevc.hhi.fraunhofer.de/svn/svn_SHVCSoftware/tags/SHM-12.4/ SHM-12.4`

Build the code:

```
cd /path/to/SHM-12.4/build/linux
make
```

We also use DownConvertStatic binary in JSVM to down scale the recorded sample.

To download and build the JSVM binaries:

`git clone https://github.com/floriandejonckheere/jsvm.git`

Build the code:

```
cd /path/to/JSVM/H264Extension/build/linux
make
```