This is how to compile qball on Dogwood. It is fairly simple as all the libraries needed are already installed in the machine.

First download Qball for github:

```
git clone https://github.com/chrsshpr/QBACH
```

Enter the new directory:

```
cd QBACH
```

and create the configuration files (this is part of the autotools framework that Qball uses to configure and compile the program)

```
autoreconf -i
```

Load the following modules needed for compiling 

```
module load mvapich2_2.3a/intel_17.2
module load intel/19.4
```

Save the following into ``` file_name.sh ``` and 
