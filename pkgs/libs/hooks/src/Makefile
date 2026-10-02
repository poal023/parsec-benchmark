# Wrapper Makefile to choose how to build the hooks library. Supported options:
#   1. Makefile.static - Create a static library
#   2. Makefile.shared - Create a shared library
#
# Creating a shared library is the default. This allows us to change the
# instrumentation of PARSEC workloads without recompiling the benchmark
# programs, but it makes things a little more complicated
#
# The shared library Makefile uses libtool, which is part of the PARSEC
# distribution. You also need to make sure that the shared library can be
# found at run time. The PARSEC framework already takes care of this.

# gem5 ROI markers (see hooks.c):
#   make GEM5=1            -> SE mode, m5_hypercall(1999/2000)
#   make GEM5=1 GEM5_FS=1  -> FS mode, m5_hypercall_addr(1999/2000) + map_m5_mem
# gem5 binaries are linked -static, so the gem5 build uses the static library.
# GEM5_ROOT must point at the gem5 source tree (for gem5/m5ops.h and m5_mmap.h).
GEM5 ?= 0
GEM5_FS ?= 0

ifeq ($(GEM5),1)
  CFLAGS += -DGEM5 -I$(GEM5_ROOT)/include -I$(GEM5_ROOT)/util/m5/src
  ifeq ($(GEM5_FS),1)
    CFLAGS += -DGEM5_FS
  endif
  include Makefile.static
else
  #include Makefile.static
  include Makefile.shared
endif

