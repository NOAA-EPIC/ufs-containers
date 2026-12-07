ALL: default
##### User configurable options #####

SHELL       = /bin/sh
ARCH        = LINUX
MPI_HOME    = $(MPI_ROOT)
CC          = mpicc
CLINKER     = $(CC)
F77         = mpif77
FLINKER     = ld
FFLAGS      = -g
F90         = mpif90
F90LINKER   = $(F90)
CXX         = mpic++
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

