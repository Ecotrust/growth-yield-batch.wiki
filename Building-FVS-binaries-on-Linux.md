```
sudo apt-get install gfortran cmake unixodbc-dev subversion
cd /usr/local/src

svn checkout https://open-fvs.googlecode.com/svn/trunk open-fvs
#cd open-fvs/bin

svn checkout https://open-fvs.googlecode.com/svn/branches/dev open-fvs-dev
cd open-fvs-dev/bin
```

EDIT `makefile`
Add -O2 for optimizations; http://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html
```
# export FFLAGS = $(PIC) -g -Wall -ffpe-trap=invalid,zero -O2
```

Build the makefiles
```
cmake -G"Unix Makefiles" .
```

Compile
```
make clean

make FVSpnc && make FVSwcc && make FVSecc && make FVSbmc && make FVScac && make FVSsoc && sudo cp FVSpnc FVSwcc FVSecc FVSbmc FVScac FVSsoc /usr/local/bin/
```