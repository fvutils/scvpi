CWD := $(CURDIR)

export COCOTB_REDUCED_LOG_FMT = 1
export PYTHONPATH := $(abspath ..):$(PYTHONPATH)

SIM ?= icarus
TOPLEVEL_LANG ?= verilog

# Python interpreter with cocotb 2.x: PYTHON=<python> if given, else python3 if
# it can import cocotb, else the interpreter of the uv project environment.
ifeq ($(origin PYTHON),undefined)
PYTHON := $(shell python3 -c 'import cocotb_tools' 2>/dev/null && command -v python3 || (command -v uv >/dev/null 2>&1 && uv run python -c 'import sys; print(sys.executable)' 2>/dev/null) || command -v python3)
endif
# cocotb's Makefile.sim would otherwise pick the cocotb-config found on PATH.
override PYTHON_BIN := $(PYTHON)

VERILOG_SOURCES := \
  $(CWD)/tinyalu.sv \
  $(CWD)/TinyALUreg.sv

COCOTB_TEST_MODULES := tests.testbench
TOPLEVEL := tinyalu

COCOTB_HDL_TIMEUNIT := 1ns
COCOTB_HDL_TIMEPRECISION := 1ps

include $(shell $(PYTHON) -m cocotb_tools.config --makefiles)/Makefile.sim