How to install DCE-NS3 on Ubuntu 20.04 LTS

NOTE: It does not work on a VMWARE machine. 

Bake Setup
* ` git clone https://gitlab.com/ParthPratim1/bake.git`
*  `cd bake`
*  `git checkout glibc-build`
*  `export PATH=$PATH:pwd/build/bin:pwd/build/bin_dce`
*  `export PYTHONPATH=$PYTHONPATH:pwd/build/lib`
*  `export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:pwd/build/lib`

Bake Build

* `python3 bake.py configure -e dce-ns3-dev`
* `python3 bake.py download -vvv`
* `python3 bake.py build -vvv`

Testing DCE

* `cd source/ns-3-dce`
* `python3 waf --run dce-iperf`
It works !...(at least for now)
Source References :

https://gitlab.com/ParthPratim1/bake/-/tree/glibc-build
https://github.com/ParthPratim/ns-3-dce/tree/glibc-build
https://gitlab.com/ParthPratim1/ns-3-dev/-/tree/glibc-build

