ALL: default
##### User configurable options #####

SHELL       = /bin/sh
ARCH        = LINUX
MPI_HOME    = $(I_MPI_ROOT)
# Intel MPI compiler wrappers.  Under Intel MPI the generic wrappers
# (mpicc / mpicxx / mpif90) drive the GNU compilers by default, so use the
# Intel-specific wrappers to build with the oneAPI compilers:
#   mpiicx / mpiicpx  replace the classic mpiicc / mpiicpc (icc / icpc were
#                     removed in oneAPI 2024)
#   mpiifort          still ships in 2024.2 (ifort module) but is deprecated;
#                     switch to mpiifx for oneAPI 2025 and later
CC          = mpiicx
CLINKER     = $(CC)
F77         = mpiifort
FLINKER     = ld
FFLAGS      = -g
F90         = mpiifort
F90LINKER   = $(F90)
CXX         = mpiicpx
CCLINKER    = $(CXX)
AR          = ar
RANLIB      = ranlib
LOG_LIB     = -mpilog -lm
PROF_LIB    = -lmpe -lm
OPTFLAGS    =
MPE_DIR     =
#
.SUFFIXES:      .cc .C .f90

EXECS     =  hello-world hello-world-parallel 

.PHONY: all default clean clean-objects

default: all

all: $(EXECS) 
	rm -f *.o

# 
hello-world.o: hello-world.f90
	$(F90) $(FFLAGS) -c $<

hello-world-parallel.o: hello-world-parallel.f90
	$(F90) $(FFLAGS) -c $<

hello-world: hello-world.o
	$(F90LINKER) -o $@ $^

hello-world-parallel: hello-world-parallel.o
	$(F90LINKER) -o $@ $^

clean:
	rm -f *.o  $(EXECS) core
.c.o:
	$(CC) $(CFLAGS) -c $<
.f.o:
	$(F77) $(FFLAGS) -c $<
.cc.o:
	$(CXX) -c $<
.C.o:
	$(CXX) -c $<
.f90.o:
	$(F90)  $(FFLAGS) -c $<
.f:
	$(F77) -c $<
	$(FLINKER) -o $* $*.o
.c:     
	$(CC) -c $<
	$(CLINKER) -o $* $*.o

