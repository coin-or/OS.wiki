1. Download OS: svn co ​https://projects.coin-or.org/svn/OS/stable/2.10
2. Go to ThirdParty folder and execute: 
`./ASL/get.ASL && Blas/get.Blas && Glpk/get.Glpk && Lapack/get.Lapack &&  Metis/get.Metis && Mumps/get.Mumps`
3. Copy coinhsl folder (including subfolders include and lib) to the ThirdParty/HSL. Note that it should be the source files for the HSL libraries and not the binary.
4. Add #undef strtod after `#include asl.h` in `Couenne/readnl/readnl.cpp`
5. Run 
`./configure --enable-shared --prefix=/opt/OS-2.10 COIN_SKIP_PROJECTS="DyLP SYMPHONY" -C --enable-cbc-parallel | tee log.txt`
Add `--debug for creating a version for debugging`
6. make 
7. make install

Note that make distclean can be used to bring the configuration to its initial version.

See https://ma.juii.net/blog/install-coin-or.
