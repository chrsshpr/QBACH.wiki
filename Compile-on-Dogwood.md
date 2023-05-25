This is how to compile qball on Dogwood. It is fairly simple as all the libraries needed are already installed in the machine.

First download Qball for github:

```
git clone https://github.com/chrsshpr/QBACH/qball.git
```

Enter the new directory:

```
cd qball/
```

and create the configuration files (this is part of the autotools framework that Qball uses to configure and compile the program)

```
autoreconf -i
```

