```
sudo apt-get install gfortran cmake unixodbc-dev subversion
cd ~
mkdir src
cd src
svn checkout https://open-fvs.googlecode.com/svn/ open-fvs
cd open-fvs/trunk/bin
cmake -G"Unix Makefiles" .
```
EDIT `makefile`
Add -O2 for optimizations; http://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html
```
# export FFLAGS = $(PIC) -g -Wall -ffpe-trap=invalid,zero -O2
```

Make it
```
make clean

make FVSpnc
sudo cp FVSpnc /usr/local/bin/
make FVSwcc
sudo cp FVSwcc /usr/local/bin/
make FVSecc
sudo cp FVSecc /usr/local/bin/
make FVSbmc
sudo cp FVSbmc /usr/local/bin/
make FVScac
sudo cp FVScac /usr/local/bin/
make FVSsoc
sudo cp FVSsoc /usr/local/bin/
```