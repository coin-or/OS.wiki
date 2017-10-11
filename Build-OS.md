1. Download stable version: 
`svn co https://projects.coin-or.org/svn/OS/stable/2.10/ OS-2.10-original`
2. Download third party packages
3. Add 
`#undef strtod
after 
`#include "asl.h`
in `Couenne/readnl/readnl.cpp

