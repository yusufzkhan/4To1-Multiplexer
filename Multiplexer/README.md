# 4-to-1 Multiplexer (Verilog)

## Description

This project implements a 4-to-1 Multiplexer using Verilog.

## How it works

A multiplexer selects one of four inputs based on a 2-bit selector.

## Truth Table

* 00 → i0
* 01 → i1
* 10 → i2
* 11 → i3

## Files

* design.sv
* testbench.sv

## How to run

iverilog -g2012 design.sv testbench.sv
vvp a.out

## Author

Yusuf Khan

