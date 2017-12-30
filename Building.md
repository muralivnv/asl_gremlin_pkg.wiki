**NOTE**: Make sure __C++ 14 compiler__ is installed before proceeding to the following build.
__GCC 5__ can be installed by using the following commands 
* `sudo add-apt-repository ppa:ubuntu-toolchain-r/test`
* `sudo apt-get update`
* `sudo apt-get install gcc-5 g++-5`
* `sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-5 60 --slave /usr/bin/g++ g++ /usr/bin/g++-5`

Once all the necessary setup is done(discussed in previous sections), use the following commands  
```bash
cd ~/asl_gremlin_pkg
 
catkin_make -j1 #(for compiling on ARM-devices)
catkin_make #(for compiling on normal systems)
```
After the above command process is done, **source** the __asl_gremlin_pkg__ as follows
```bash
echo "source ~/asl_gremlin_pkg/devel/setup.bash" >> ~/.bashrc
source ~/.bashrc
```
Export path to the provided **bash_scripts**
```bash
echo "PATH=\${HOME}/asl_gremlin_pkg/src/bash_scripts:\${PATH}" >> ~/.bashrc
echo "export PATH" >> ~/.bashrc
source ~/.bashrc
```
**[\<\<PrevPage](Dependency-Installation-and-Parameter-setup)**  |  **[NextPage\>\>](Namespace-setup)**

