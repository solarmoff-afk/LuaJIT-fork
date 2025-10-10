MAJVER=  2
MINVER=  1
ABIVER=  5.1
NODOTABIVER= 51

DEFAULT_CC = gcc
CC = $(DEFAULT_CC)
CCOPT = -O2 -fomit-frame-pointer
CCWARN = -Wall
TARGET_LFSFLAGS = -D_FILE_OFFSET_BITS=64
XCFLAGS = $(TARGET_LFSFLAGS)
ASOPTIONS = $(CCOPT) $(CCWARN) $(XCFLAGS)
CCOPTIONS = $(ASOPTIONS)

TARGET_CC = $(CC)
TARGET_LD = $(CC)
TARGET_AR = ar rcus
TARGET_STRIP = strip
HOST_CC = $(CC)
HOST_LUA = host/minilua.exe

TARGET_XCFLAGS= $(TARGET_LFSFLAGS) -U_FORTIFY_SOURCE
TARGET_XLIBS= -lm
TARGET_ACFLAGS= $(CCOPTIONS) $(TARGET_XCFLAGS) $(TARGET_FLAGS)
HOST_ACFLAGS = $(CCOPTIONS) -I.

TARGET_TESTARCH:=$(shell $(TARGET_CC) $(TARGET_ACFLAGS) -E lj_arch.h -dM)
ifneq (,$(findstring LJ_TARGET_X64,$(TARGET_TESTARCH)))
  TARGET_LJARCH= x64
else
  TARGET_LJARCH= x86
endif

DASM_DIR= ../dynasm
DASM= $(HOST_LUA) $(DASM_DIR)/dynasm.lua
DASM_ARCH= $(TARGET_LJARCH)
ifeq (x64,$(TARGET_LJARCH))
  ifeq (,$(findstring LJ_FR2 1,$(TARGET_TESTARCH)))
    DASM_ARCH= x86
  endif
endif
DASM_DASC= vm_$(DASM_ARCH).dasc
DASM_FLAGS= -D WIN -D JIT -D FFI -D P64 -D ENDIAN_LE

MINILUA_O = host/minilua.o
MINILUA_T = host/minilua.exe

BUILDVM_O = host/buildvm.o host/buildvm_asm.o host/buildvm_peobj.o host/buildvm_lib.o host/buildvm_fold.o
BUILDVM_T = host/buildvm.exe
BUILDVM_X = $(BUILDVM_T)

LJVM_O = lj_vm.o

LJLIB_O = lib_base.o lib_math.o lib_bit.o lib_string.o lib_table.o \
	 lib_io.o lib_os.o lib_package.o lib_debug.o lib_jit.o lib_ffi.o \
	 lib_buffer.o
LJLIB_C = $(LJLIB_O:.o=.c)

LJCORE_O = lj_assert.o lj_gc.o lj_err.o lj_char.o lj_bc.o lj_obj.o lj_buf.o \
	  lj_str.o lj_tab.o lj_func.o lj_udata.o lj_meta.o lj_debug.o \
	  lj_prng.o lj_state.o lj_dispatch.o lj_vmevent.o lj_vmmath.o \
	  lj_strscan.o lj_strfmt.o lj_strfmt_num.o lj_serialize.o \
	  lj_api.o lj_profile.o \
	  lj_lex.o lj_parse.o lj_bcread.o lj_bcwrite.o lj_load.o \
	  lj_ir.o lj_opt_mem.o lj_opt_fold.o lj_opt_narrow.o \
	  lj_opt_dce.o lj_opt_loop.o lj_opt_split.o lj_opt_sink.o \
	  lj_mcode.o lj_snap.o lj_record.o lj_crecord.o lj_ffrecord.o \
	  lj_asm.o lj_trace.o lj_gdbjit.o \
	  lj_ctype.o lj_cdata.o lj_cconv.o lj_ccall.o lj_ccallback.o \
	  lj_carith.o lj_clib.o lj_cparse.o \
	  lj_lib.o lj_alloc.o lib_aux.o \
	  $(LJLIB_O) lib_init.o

LJVMCORE_O = $(LJVM_O) $(LJCORE_O)
LUAJIT_O = luajit.o
LUAJIT_A = libluajit.a
LUAJIT_T = luajit.exe

default: $(LUAJIT_T)

all: $(LUAJIT_T)

$(LUAJIT_A): $(LJVMCORE_O)
	@echo "AR        $@"
	@$(TARGET_AR) $@ $(LJVMCORE_O)

$(LUAJIT_T): $(LUAJIT_A) $(LUAJIT_O)
	@echo "LINK      $@"
	@$(TARGET_LD) -o $@ $(LUAJIT_O) $(LUAJIT_A) $(TARGET_XLIBS)
	@echo "OK        Successfully built LuaJIT"

luajit.h: luajit_rolling.h
	@echo "VERSION   $@"
	@echo 1 > luajit_relver.txt
	@$(HOST_LUA) host/genversion.lua

host/buildvm_arch.h: $(DASM_DASC) $(MINILUA_T) lj_arch.h
	@echo "DYNASM    $@"
	@$(DASM) $(DASM_FLAGS) -o $@ $(DASM_DASC)

$(BUILDVM_T): $(BUILDVM_O)
	@echo "HOSTLINK  $@"
	@$(HOST_CC) -o $@ $(BUILDVM_O)

$(LJVM_O): $(BUILDVM_T)
	@echo "BUILDVM   $@"
	@$(BUILDVM_X) -m peobj -o $@

%.o: %.c
	@echo "CC        $@"
	@$(TARGET_CC) $(TARGET_ACFLAGS) -c -o $@ $<

host/%.o: host/%.c
	@echo "HOSTCC    $@"
	@$(HOST_CC) $(HOST_ACFLAGS) -c -o $@ $<

clean:
	-del /F /Q *.o *.exe *.a host\*.o host\*.exe 2>nul