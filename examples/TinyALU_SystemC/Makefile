SYSTEMC ?= /usr
CXX ?= g++
# SystemC requires C++17 or newer; CXX_STD must match the standard SystemC was built with.
CXX_STD ?= c++17
ifneq ($(filter %++98 %++03 %++0x %++11 %++1y %++14,$(CXX_STD)),)
$(error CXX_STD=$(CXX_STD) is too old; SystemC requires C++17 or newer)
endif
RANDOM_SEED ?= 12345
SIM ?= icarus

ROOT ?= ../..
SCVPI_SRC := $(ROOT)/src

empty :=
space := $(empty) $(empty)
SYSTEMC_LIB_DIRS := $(foreach d,lib-linux64 lib64 lib,$(if $(wildcard $(SYSTEMC)/$(d)),$(SYSTEMC)/$(d)))
SYSTEMC_LDFLAGS := $(foreach d,$(SYSTEMC_LIB_DIRS),-L$(d))
SYSTEMC_LD_PATH := $(subst $(space),:,$(SYSTEMC_LIB_DIRS))

# Flags SCVPI needs; always passed in addition to any user CXXFLAGS/LDFLAGS.
SCVPI_CXXFLAGS = -I$(SYSTEMC)/include -I./hdl -I$(SCVPI_SRC) -export-dynamic
SCVPI_LDFLAGS  = $(SYSTEMC_LDFLAGS) -ldl -lsystemc

# Python interpreter with cocotb 2.x: PYTHON=<python> if given, else python3 if
# it can import cocotb, else the interpreter of the uv project environment.
ifeq ($(origin PYTHON),undefined)
PYTHON := $(shell python3 -c 'import cocotb_tools' 2>/dev/null && command -v python3 || (command -v uv >/dev/null 2>&1 && uv run python -c 'import sys; print(sys.executable)' 2>/dev/null) || command -v python3)
endif

# TESTCASE=a,b runs exactly the cocotb tests named a and b.
comma := ,
TEST_FILTER = $(if $(TESTCASE),(^|\.)($(subst $(comma),|,$(TESTCASE)))\Z)

COCOTB_CMD           = $(PYTHON) -m cocotb_tools.config
COCOTB_LIBPYTHON     = $(shell $(COCOTB_CMD) --libpython 2>/dev/null || echo "")
COCOTB_LIBPYTHON_DIR = $(dir $(COCOTB_LIBPYTHON))
COCOTB_PYTHON_BIN    = $(shell $(COCOTB_CMD) --python-bin 2>/dev/null || echo "python3")
COCOTB_LIB_DIR       = $(shell $(COCOTB_CMD) --lib-dir 2>/dev/null || echo "")
COCOTB_PYGPI_ENTRY   = $(shell $(COCOTB_CMD) --pygpi-entry-point 2>/dev/null || echo "")
COCOTB_VPI_LIB       = $(shell $(COCOTB_CMD) --lib-name-path vpi $(SIM) 2>/dev/null || echo "")

RESULTS_FILE    := $(CURDIR)/results.xml
RESULTS_CHECKER := $(CURDIR)/../../tools/check_cocotb_results.py

COCOTB_ENV = \
	PYTHONPATH=.:$$PYTHONPATH \
	PYGPI_PYTHON_BIN=$(COCOTB_PYTHON_BIN) \
	GPI_USERS="$(COCOTB_LIBPYTHON);$(COCOTB_PYGPI_ENTRY)" \
	COCOTB_TEST_MODULES=testbench \
	COCOTB_RESULTS_FILE=$(RESULTS_FILE) \
	COCOTB_RANDOM_SEED=$(RANDOM_SEED) \
	$(if $(TESTCASE),COCOTB_TEST_FILTER='$(TEST_FILTER)') \
	LD_LIBRARY_PATH=$(SYSTEMC_LD_PATH):$(COCOTB_LIBPYTHON_DIR):$$LD_LIBRARY_PATH

SCVPI_SRCS := \
	$(SCVPI_SRC)/scvpi.cpp \
	$(SCVPI_SRC)/scvpi_tlm_bridge.cpp

SIMS := icarus verilator questa xcelium

.PHONY: all
all: run

.PHONY: test
test: hdl/main.cpp hdl/tinyalu_systemc.h $(SCVPI_SRCS)
	$(CXX) $(CXXFLAGS) $(SCVPI_CXXFLAGS) -std=$(CXX_STD) $(SCVPI_SRCS) hdl/main.cpp -o test $(LDFLAGS) $(SCVPI_LDFLAGS)

.PHONY: run
run: test
	@test -n "$(COCOTB_VPI_LIB)" || (echo "No cocotb VPI library found for SIM=$(SIM)"; exit 1)
	@echo "Running TinyALU SystemC test (SIM=$(SIM))..."
	@rm -f $(RESULTS_FILE)
	@$(COCOTB_ENV) ./test +vpi=$(COCOTB_VPI_LIB)
	@$(COCOTB_PYTHON_BIN) $(RESULTS_CHECKER) $(RESULTS_FILE)

.PHONY: $(addprefix run-,$(SIMS))
$(addprefix run-,$(SIMS)):
	@$(MAKE) --no-print-directory run SIM=$(patsubst run-%,%,$@)

.PHONY: clean
clean:
	rm -f test results.xml

.PHONY: show-config
show-config:
	@echo "=== TinyALU SystemC Configuration ==="
	@echo "SYSTEMC: $(SYSTEMC)"
	@echo "SYSTEMC_LIB_DIRS: $(SYSTEMC_LIB_DIRS)"
	@echo "CXX: $(CXX)"
	@echo "CXX_STD: $(CXX_STD)"
	@echo "SCVPI_SRC: $(SCVPI_SRC)"
	@echo ""
	@echo "=== cocotb Configuration ==="
	@echo "PYTHON: $(PYTHON)"
	@echo "COCOTB_PYTHON_BIN: $(COCOTB_PYTHON_BIN)"
	@echo "RANDOM_SEED: $(RANDOM_SEED)"
	@echo "COCOTB_LIBPYTHON: $(COCOTB_LIBPYTHON)"
	@echo "SIM: $(SIM)"
	@echo "TESTCASE: $(TESTCASE)"
	@echo "COCOTB_VPI_LIB: $(COCOTB_VPI_LIB)"

.PHONY: help
help:
	@echo "Available targets:"
	@echo "  run (default)     - Build and run the cocotb test with SIM"
	@echo "  run-<sim>         - Shortcut for 'run SIM=<sim>' ($(SIMS))"
	@echo "  test              - Build the SystemC test executable"
	@echo "  show-config       - Display the active configuration"
	@echo "  clean             - Remove built files and results"
	@echo ""
	@echo "Variables:"
	@echo "  SIM=<simulator>   - cocotb VPI library flavor (default: icarus)"
	@echo "  RANDOM_SEED=<n>   - Set the cocotb random seed (default: 12345)"
	@echo "  TESTCASE=<names>  - Run only the named cocotb test(s), comma-separated"
	@echo "  SYSTEMC=<path>    - SystemC install prefix (default: /usr)"
	@echo "  PYTHON=<python>   - Python with cocotb 2.x (default: python3 if it has"
	@echo "                      cocotb, else the uv project environment)"
	@echo "  CXX_STD=<std>     - C++ standard, c++17 or newer (default: c++17);"
	@echo "                      must match the standard SystemC was built with"