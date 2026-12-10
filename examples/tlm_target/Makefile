SYSTEMC ?= /usr
# SystemC requires C++17 or newer; CXX_STD must match the standard SystemC was built with.
CXX_STD ?= c++17
ifneq ($(filter %++98 %++03 %++0x %++11 %++1y %++14,$(CXX_STD)),)
$(error CXX_STD=$(CXX_STD) is too old; SystemC requires C++17 or newer)
endif
# Python interpreter with cocotb 2.x: PYTHON=<python> if given, else python3 if
# it can import cocotb, else the interpreter of the uv project environment.
ifeq ($(origin PYTHON),undefined)
PYTHON := $(shell python3 -c 'import cocotb_tools' 2>/dev/null && command -v python3 || (command -v uv >/dev/null 2>&1 && uv run python -c 'import sys; print(sys.executable)' 2>/dev/null) || command -v python3)
endif

# TESTCASE=a,b runs exactly the cocotb tests named a and b.
comma := ,
TEST_FILTER = $(if $(TESTCASE),(^|\.)($(subst $(comma),|,$(TESTCASE)))\Z)

SIM ?= icarus
RANDOM_SEED ?= 12345
PYTHON_BIN := $(shell command -v $(PYTHON))
BUILD_DIR ?= build
SCVPI_DIR := ../..

COCOTB_CMD := $(PYTHON) -m cocotb_tools.config
COCOTB_LIBPYTHON := $(shell $(COCOTB_CMD) --libpython 2>/dev/null)
COCOTB_LIBPYTHON_DIR := $(dir $(COCOTB_LIBPYTHON))
COCOTB_PYGPI_ENTRY := $(shell $(COCOTB_CMD) --pygpi-entry-point 2>/dev/null)
COCOTB_VPI := $(shell $(COCOTB_CMD) --lib-name-path vpi $(SIM) 2>/dev/null)
SYSTEMC_LIB_DIR := $(firstword $(foreach d,lib-linux64 lib64 lib,$(if $(wildcard $(SYSTEMC)/$(d)),$(SYSTEMC)/$(d))))

SIMS := icarus verilator questa xcelium

.PHONY: all build run test-native clean show-config help $(addprefix run-,$(SIMS))

all: run

build:
	cmake -S . -B $(BUILD_DIR) -DCMAKE_PREFIX_PATH=$(SYSTEMC) -DCMAKE_CXX_STANDARD=$(lastword $(subst ++, ,$(CXX_STD))) -DPython3_EXECUTABLE="$(PYTHON_BIN)"
	cmake --build $(BUILD_DIR) --parallel

test-native: build
	ctest --test-dir $(BUILD_DIR) -R tlm_target_native --output-on-failure

run: build
	@test -n "$(COCOTB_LIBPYTHON)" || (echo "cocotb is unavailable; install SCVPI Python dependencies first"; exit 1)
	@test -n "$(COCOTB_VPI)" || (echo "No cocotb VPI library found for SIM=$(SIM)"; exit 1)
	@test -x "$(BUILD_DIR)/tlm_target_cocotb" || (echo "Python development files are required for the cocotb example"; exit 1)
	rm -f "$(abspath $(BUILD_DIR))/results.xml"
	cd $(BUILD_DIR) && env \
		PYTHONPATH="$(abspath ../../python):$(abspath tests):$$PYTHONPATH" \
		PYTHONHOME= \
		PYGPI_PYTHON_BIN="$(PYTHON_BIN)" \
		GPI_USERS="$(COCOTB_LIBPYTHON);$(COCOTB_PYGPI_ENTRY)" \
		COCOTB_TEST_MODULES=test_target \
		COCOTB_RESULTS_FILE="$(abspath $(BUILD_DIR))/results.xml" \
		COCOTB_RANDOM_SEED="$(RANDOM_SEED)" \
		$(if $(TESTCASE),COCOTB_TEST_FILTER='$(TEST_FILTER)',) \
		TOPLEVEL=top TOPLEVEL_LANG=verilog \
		LD_LIBRARY_PATH="$(COCOTB_LIBPYTHON_DIR):$(SYSTEMC_LIB_DIR):$$LD_LIBRARY_PATH" \
		GPI_EXTRA="$(abspath $(BUILD_DIR))/libscvpi_tlm_target_ext.so:scvpi_tlm_target_ext_entry" \
		./tlm_target_cocotb +vpi="$(COCOTB_VPI)"
	$(PYTHON) ../../tools/check_cocotb_results.py "$(abspath $(BUILD_DIR))/results.xml"

$(addprefix run-,$(SIMS)):
	@$(MAKE) --no-print-directory run SIM=$(patsubst run-%,%,$@)

clean:
	rm -rf $(BUILD_DIR) results.xml

show-config:
	@echo "SYSTEMC=$(SYSTEMC)"
	@echo "SYSTEMC_LIB_DIR=$(SYSTEMC_LIB_DIR)"
	@echo "CXX_STD=$(CXX_STD)"
	@echo "PYTHON=$(PYTHON_BIN)"
	@echo "BUILD_DIR=$(BUILD_DIR)"
	@echo "RANDOM_SEED=$(RANDOM_SEED)"
	@echo "SIM=$(SIM)"
	@echo "TESTCASE=$(TESTCASE)"
	@echo "COCOTB_VPI=$(COCOTB_VPI)"

help:
	@echo "Available targets:"
	@echo "  run (default)     - Build and run the cocotb test with SIM"
	@echo "  run-<sim>         - Shortcut for 'run SIM=<sim>' ($(SIMS))"
	@echo "  build             - Configure and build with CMake"
	@echo "  test-native       - Run the native C++ target tests (no cocotb needed)"
	@echo "  show-config       - Display the active configuration"
	@echo "  clean             - Remove built files and results"
	@echo ""
	@echo "Variables:"
	@echo "  SIM=<simulator>   - cocotb VPI library flavor (default: icarus)"
	@echo "  RANDOM_SEED=<n>   - Set the cocotb random seed (default: 12345)"
	@echo "  TESTCASE=<names>  - Run only the named cocotb test(s), comma-separated"
	@echo "  SYSTEMC=<path>    - SystemC install prefix (default: /usr)"
	@echo "  CXX_STD=<std>     - C++ standard, c++17 or newer (default: c++17);"
	@echo "                      must match the standard SystemC was built with"
	@echo "  PYTHON=<python>   - Python with cocotb 2.x (default: python3 if it has"
	@echo "                      cocotb, else the uv project environment)"
	@echo "  BUILD_DIR=<path>  - CMake build directory (default: build)"
