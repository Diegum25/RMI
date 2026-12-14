#!/usr/bin/make

FILES = src/main.c

CFLAGS = -Wall -Wextra -g -ggdb
LFLAGS = -I../include -I../build/glad/include -lSDL3 -L../build -Wl,-rpath,'$$ORIGIN' -lrmi -lglad

.PHONY: all

all: build/test

build:
	mkdir -p build

../build/librmi.so:
	$(MAKE) -C .. all

../build/libglad.so:
	$(MAKE) -C .. all

build/librmi.so: ../build/librmi.so| build
	cp $< $@

build/libglad.so: ../build/libglad.so | build
	cp $< $@

build/test: $(FILES) build/librmi.so build/libglad.so | build
	gcc $(CFLAGS) $(FILES) $(LFLAGS) -o$@