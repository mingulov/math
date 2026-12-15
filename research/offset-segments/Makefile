CXX ?= g++
CXXFLAGS ?= -std=gnu++17 -O2 -Wall -Wextra -Wconversion -Wshadow
PYTHON ?= python3
SAN = -O1 -g -fno-omit-frame-pointer -fsanitize=address,undefined -fno-sanitize-recover=all -no-pie

.PHONY: all check contest-check contest-full sanitize range-check range-full
all: build/solve build/editorial

build:
	mkdir -p $@

build/%: contest/%.cpp | build
	$(CXX) $(CXXFLAGS) $< -o $@

build/%-san: contest/%.cpp | build
	$(CXX) $(CXXFLAGS) $(SAN) $< -o $@

contest-check: all
	$(PYTHON) tests/contest.py

contest-full: all
	$(PYTHON) tests/contest.py --depth 8 --random 1000

sanitize: build/solve-san build/editorial-san
	$(PYTHON) tests/contest.py --no-python --depth 5 --random 200 --cpp build/solve-san --baseline build/editorial-san

range-check:
	$(PYTHON) tests/range_index.py

range-full:
	$(PYTHON) tests/range_index.py --depth 7 --max-power 11 --sampled 100

check: contest-check range-check
