# ==============================================================================
# SystemC + cocotb Test Makefile
# ==============================================================================

SYSTEMC ?= /usr
CXX ?= g++
# SystemC requires C++17 or newer; CXX_STD must match the standard SystemC was built with.
CXX_STD ?= c++17
ifneq ($(filter %++98 %++03 %++0x %++11 %++1y %++14,$(CXX_STD)),)
$(error CXX_STD=$(CXX_STD) is too old; SystemC requires C++17 or newer)
endif
RANDOM_SEED ?= 12345
SIM ?= icarus

# Repo root relative to this Makefile (examples/basic/)
ROOT ?= ../..
SCVPI_SRC := $(ROOT)/src

# ------------------------------------------------------------------------------
# Compiler and Linker Configuration
# ------------------------------------------------------------------------------
# Flags SCVPI needs; always passed in addition to any user CXXFLAGS/LDFLAGS.
BASE_CXXFLAGS = -I$(SYSTEMC)/include -I. -I$(SCVPI_SRC) -export-dynamic
BASE_LDFLAGS  = -ldl -lsystemc

# SystemC library paths
empty :=
space := $(empty) $(empty)
SYSTEMC_LIB_DIRS := $(foreach d,lib-linux64 lib64 lib,$(if $(wildcard $(SYSTEMC)/$(d)),$(SYSTEMC)/$(d)))
SYSTEMC_LDFLAGS := $(foreach d,$(SYSTEMC_LIB_DIRS),-L$(d))
SYSTEMC_LD_PATH := $(subst $(space),:,$(SYSTEMC_LIB_DIRS))

# ------------------------------------------------------------------------------
# cocotb Configuration
# ------------------------------------------------------------------------------
# Python interpreter with cocotb 2.x: PYTHON=<python> if given, else python3 if
# it can import cocotb, else the interpreter of the uv project environment.
ifeq ($(origin PYTHON),undefined)
PYTHON := $(shell python3 -c 'import cocotb_tools' 2>/dev/null && command -v python3 || (command -v uv >/dev/null 2>&1 && uv run python -c 'import sys; print(sys.executable)' 2>/dev/null) || command -v python3)
endif

# TESTCASE=a,b runs exactly the cocotb tests named a and b.
comma := ,
TEST_FILTER = $(if $(TESTCASE),(^|\.)($(subst $(comma),|,$(TESTCASE)))\Z)

COCOTB_CMD           = $(PYTHON) -m cocotb_tools.config
COCOTB_PREFIX        = $(shell $(COCOTB_CMD) --prefix 2>/dev/null || echo "")
COCOTB_LIBPYTHON     = $(shell $(COCOTB_CMD) --libpython 2>/dev/null || echo "")
COCOTB_LIBPYTHON_DIR = $(dir $(COCOTB_LIBPYTHON))
COCOTB_PYTHON_BIN    = $(shell $(COCOTB_CMD) --python-bin 2>/dev/null || echo "python3")
COCOTB_LIB_DIR       = $(shell $(COCOTB_CMD) --lib-dir 2>/dev/null || echo "")
COCOTB_PYGPI_ENTRY   = $(shell $(COCOTB_CMD) --pygpi-entry-point 2>/dev/null || echo "")

# VPI library paths
COCOTB_VPI_VERILATOR = $(shell $(COCOTB_CMD) --lib-name-path vpi verilator 2>/dev/null || echo "")
COCOTB_VPI_QUESTA    = $(shell $(COCOTB_CMD) --lib-name-path vpi questa 2>/dev/null || echo "")
COCOTB_VPI_XCELIUM   = $(shell $(COCOTB_CMD) --lib-name-path vpi xcelium 2>/dev/null || echo "")
COCOTB_VPI_ICARUS    = $(shell $(COCOTB_CMD) --lib-name-path vpi icarus 2>/dev/null || echo "")
COCOTB_VPI_LIB       = $(shell $(COCOTB_CMD) --lib-name-path vpi $(SIM) 2>/dev/null || echo "")

# ------------------------------------------------------------------------------
# cocotb Runtime Environment
# ------------------------------------------------------------------------------
BASE_COCOTB_ENV = \
	PYTHONPATH=.:$$PYTHONPATH \
	PYGPI_PYTHON_BIN=$(COCOTB_PYTHON_BIN) \
	GPI_USERS="$(COCOTB_LIBPYTHON);$(COCOTB_PYGPI_ENTRY)" \
	COCOTB_TEST_MODULES=tb \
	COCOTB_RESULTS_FILE=$(RESULTS_FILE) \
	COCOTB_RANDOM_SEED=$(RANDOM_SEED) \
	$(if $(TESTCASE),COCOTB_TEST_FILTER='$(TEST_FILTER)')

define MAKE_COCOTB_ENV
$(BASE_COCOTB_ENV) \
	LD_LIBRARY_PATH=$(SYSTEMC_LD_PATH):$(COCOTB_LIBPYTHON_DIR):$$LD_LIBRARY_PATH
endef

COCOTB_ENV    = $(call MAKE_COCOTB_ENV)
VERILATOR_ENV = $(call MAKE_COCOTB_ENV)
QUESTA_ENV    = $(call MAKE_COCOTB_ENV)
XCELIUM_ENV   = $(call MAKE_COCOTB_ENV)
ICARUS_ENV    = $(call MAKE_COCOTB_ENV)

# ------------------------------------------------------------------------------
# Helper Paths
# ------------------------------------------------------------------------------
RESULTS_FILE    := $(CURDIR)/results.xml
RESULTS_CHECKER := $(CURDIR)/../../tools/check_cocotb_results.py

# ------------------------------------------------------------------------------
# Build Targets
# ------------------------------------------------------------------------------
SCVPI_SRCS := \
	$(SCVPI_SRC)/scvpi.cpp \
	$(SCVPI_SRC)/scvpi_tlm_bridge.cpp

.PHONY: all
all: run

.PHONY: run
run: test
	@test -n "$(COCOTB_VPI_LIB)" || (echo "No cocotb VPI library found for SIM=$(SIM)"; exit 1)
	@echo "Running cocotb test (SIM=$(SIM))..."
	@rm -f $(RESULTS_FILE)
	@$(COCOTB_ENV) ./test +vpi=$(COCOTB_VPI_LIB)
	@$(COCOTB_PYTHON_BIN) $(RESULTS_CHECKER) $(RESULTS_FILE)

.PHONY: test
test: test.cpp $(SCVPI_SRCS)
	$(CXX) $(CXXFLAGS) $(BASE_CXXFLAGS) $(DEBUG_CXXFLAGS) -std=$(CXX_STD) $(SCVPI_SRCS) test.cpp -o test $(LDFLAGS) $(SYSTEMC_LDFLAGS) $(BASE_LDFLAGS)

# Simulator-specific builds
.PHONY: test-verilator test-questa test-xcelium test-icarus
test-verilator test-questa test-xcelium test-icarus: test

# ------------------------------------------------------------------------------
# Simulator Targets
# ------------------------------------------------------------------------------
.PHONY: verilator questa xcelium icarus
verilator: test-verilator
questa: test-questa
xcelium: test-xcelium
icarus: test-icarus

# ------------------------------------------------------------------------------
# Debug Build Targets
# ------------------------------------------------------------------------------
.PHONY: debug
debug: DEBUG_CXXFLAGS = -DEN_DEBUG_VPI
debug: test

.PHONY: verilator-debug questa-debug xcelium-debug icarus-debug
verilator-debug questa-debug xcelium-debug icarus-debug: DEBUG_CXXFLAGS = -DEN_DEBUG_VPI
verilator-debug questa-debug xcelium-debug icarus-debug: test

# ------------------------------------------------------------------------------
# Run Targets
# ------------------------------------------------------------------------------
# $(3) is the *name* of the environment variable so that it is expanded only
# once, at recipe time, rather than again by $(eval).
define make_run_target
.PHONY: run-$(1)
run-$(1): test-$(1)
	@echo "Running cocotb test with $(2)..."
	@rm -f $(RESULTS_FILE)
	@$$($(3)) ./test $(4)
	@$(COCOTB_PYTHON_BIN) $(RESULTS_CHECKER) $(RESULTS_FILE)

.PHONY: run-$(1)-debug
run-$(1)-debug: $(1)-debug
	@echo "Running cocotb test with $(2) (DEBUG)..."
	@rm -f $(RESULTS_FILE)
	@$$($(3)) ./test $(4)
	@$(COCOTB_PYTHON_BIN) $(RESULTS_CHECKER) $(RESULTS_FILE)
endef

$(eval $(call make_run_target,verilator,Verilator,VERILATOR_ENV,+vpi=$(COCOTB_VPI_VERILATOR)))
$(eval $(call make_run_target,questa,Questa,QUESTA_ENV,+vpi=$(COCOTB_VPI_QUESTA)))
$(eval $(call make_run_target,xcelium,Xcelium,XCELIUM_ENV,+vpi=$(COCOTB_VPI_XCELIUM)))
$(eval $(call make_run_target,icarus,Icarus,ICARUS_ENV,-m $(COCOTB_VPI_ICARUS)))

.PHONY: run-debug
run-debug: debug
	./test

# ------------------------------------------------------------------------------
# Utility Targets
# ------------------------------------------------------------------------------
.PHONY: clean
clean:
	rm -f test results.xml /tmp/cocotb_*.log

.PHONY: show-config
show-config:
	@echo "=== SystemC Configuration ==="
	@echo "SYSTEMC: $(SYSTEMC)"
	@echo "SYSTEMC_LIB_DIRS: $(SYSTEMC_LIB_DIRS)"
	@echo "CXX_STD: $(CXX_STD)"
	@echo ""
	@echo "=== cocotb Configuration ==="
	@echo "PYTHON: $(PYTHON)"
	@echo "COCOTB_PREFIX: $(COCOTB_PREFIX)"
	@echo "COCOTB_LIBPYTHON: $(COCOTB_LIBPYTHON)"
	@echo "COCOTB_LIBPYTHON_DIR: $(COCOTB_LIBPYTHON_DIR)"
	@echo "COCOTB_PYTHON_BIN: $(COCOTB_PYTHON_BIN)"
	@echo "RANDOM_SEED: $(RANDOM_SEED)"
	@echo "SIM: $(SIM)"
	@echo "TESTCASE: $(TESTCASE)"
	@echo ""
	@echo "=== VPI Libraries ==="
	@echo "COCOTB_VPI_LIB: $(COCOTB_VPI_LIB)"
	@echo "COCOTB_VPI_VERILATOR: $(COCOTB_VPI_VERILATOR)"
	@echo "COCOTB_VPI_QUESTA: $(COCOTB_VPI_QUESTA)"
	@echo "COCOTB_VPI_XCELIUM: $(COCOTB_VPI_XCELIUM)"
	@echo "COCOTB_VPI_ICARUS: $(COCOTB_VPI_ICARUS)"

.PHONY: help
help:
	@echo "Available targets:"
	@echo "  all               - Same as run (default)"
	@echo "  run               - Build and run the cocotb test with SIM"
	@echo "  test              - Build the test executable"
	@echo ""
	@echo "Simulator builds:"
	@echo "  verilator         - Build for Verilator"
	@echo "  questa            - Build for Questa"
	@echo "  xcelium           - Build for Xcelium"
	@echo "  icarus            - Build for Icarus"
	@echo ""
	@echo "Simulator-specific runs:"
	@echo "  run-verilator     - Run with Verilator VPI"
	@echo "  run-questa        - Run with Questa VPI"
	@echo "  run-xcelium       - Run with Xcelium VPI"
	@echo "  run-icarus        - Run with Icarus VPI"
	@echo ""
	@echo "Debug builds:"
	@echo "  debug             - Build with debug flags"
	@echo "  *-debug           - Build simulator-specific debug"
	@echo "  run-*-debug       - Run simulator-specific debug"
	@echo ""
	@echo "Utilities:"
	@echo "  clean             - Remove built files, results, and logs"
	@echo "  show-config       - Display configuration"
	@echo "  help              - Show this help message"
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