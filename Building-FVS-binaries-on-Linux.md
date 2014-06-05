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
rm -rf *_CmakeDir
cmake -G"Unix Makefiles" .
```

Compile
```
cd FVSwcc_CmakeDir && make -j32 && sudo cp FVS*c /usr/local/bin && cd ..
cd FVSpnc_CmakeDir && make -j32 && sudo cp FVS*c /usr/local/bin && cd ..
cd FVSbmc_CmakeDir && make -j32 && sudo cp FVS*c /usr/local/bin && cd ..
cd FVScac_CmakeDir && make -j32 && sudo cp FVS*c /usr/local/bin && cd ..
cd FVSncc_CmakeDir && make -j32 && sudo cp FVS*c /usr/local/bin && cd ..
cd FVSsoc_CmakeDir && make -j32 && sudo cp FVS*c /usr/local/bin && cd ..
cd FVSecc_CmakeDir && make -j32 && sudo cp FVS*c /usr/local/bin && cd ..
```