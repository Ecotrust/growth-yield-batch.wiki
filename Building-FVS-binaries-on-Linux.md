```
sudo apt-get install gfortran cmake unixodbc-dev subversion
cd /usr/local/src

svn checkout https://open-fvs.googlecode.com/svn open-fvs
cd open-fvs/trunk/bin
```

*Optional*: EDIT `makefile`
Add -O2 for optimizations; http://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html
```
# export FFLAGS = $(PIC) -g -Wall -ffpe-trap=invalid,zero -O2
```

Set to build all variants in CMakeLists.txt
```
file(GLOB tobuild FVS*_sourceList.txt)
```

Build the makefiles
```
cmake -G"Unix Makefiles" .
```

Compile
```
make clean

make FVSpnc && make FVSwcc && make FVSecc && make FVSbmc && make FVScac && make FVSsoc && make FVSncc && sudo cp FVSpnc FVSwcc FVSecc FVSbmc FVScac FVSsoc FVSncc /usr/local/bin/
```

or if you want to compile everything blazing fast on multicores
```
make -j 32 && sudo cp FVS*c /usr/local/bin
```