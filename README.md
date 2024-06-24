[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-24ddc0f5d75046c5622901739e7c5dd533143b0c8e959d652212380cedb1ea36.svg)](https://classroom.github.com/a/8hZT8-Bd)

# Project06 RISC-V Pipelined Processor Hazard unit

## About

In [Project05](https://github.com/USF-CS631-S24/project05-againTraviscodes), you built a single-cycle processor that can execute a subset of the RISC-V instruction set. Modern processors are much more sophisticated than our single-cycle implementation. There are many micro-architecture designs that improve instruction execution performance. One early strategy breaks instructions into smaller steps (stages) and then pipelines the steps so that the processor is executing multiple instructions at the same time, but at any given time instructions are executing in different stages. Pipeline can give good performance improvement over single-cycle and multi-cycle designs. Learning about pipelines also gives a glimpse into even more advanced micro-archtiectures in use today.

## Deliverables

1. For this project, you will start with a given, basic implementation of a pipelined processor. This is a 5-stage pipeline processor that includes pipeline registers between each stage. To execute code on this processor, code must contain `nop` (no operation) instructions (`addi x0, x0, 0`) between real instructions so that the register file is updated properly. We will learn how this processor works in class this week.
2. You will evolve the given implementation to include data path additions and a Hazard Unit, which provide support for register forwarding for data dependencies, stalling for memory reads, and flushing the pipeline to handle branches. The ultimate goal is to remove the need for `nop` instructions to properly execute code and to allow the pipeline to run at the fastest rate possible.
3. You will commit the entire implementation of your pipelined processor, including the given circuits and ROMs, to your assignment repo. Your top-level processor must be named `project06.dig`.

## Requirements

For this project you will evolve the given processor design to include data path additions and a Hazard Unit. The Hazard Unit gives the processor the ability to automatically handle the hazard conditions described in the following test cases.

### 04-add-fwd.s

```assembly
main:
    li a1, 1
    li a2, 2
    add a0, a1, a2   # a0 should be 3
    unimp            # marker instruction
```

This program illustrates a Data Hazard, since `a0` depends on the Writeback stage of the two immediate-form `li` (`addi`) instructions. Your Hazard Unit will enable Register Forwarding so that the values of `a1` and `a2` are available when the `add` instruction begins the Execute stage.

This test requires the implementation of forwarding from the MEM and WB stages to the EX stage if a instructions in these stages are going to write to RD0 or RD1. Here is is an outline of what is needed:

* New datapath lines that connect ALUR_3 and the MR_4 MUX output to two new MUXex in the EX stage.
* There will be two EX MUXes. One for RD0 and one for RD1.
	- That is the RD0 from the DR/EX registers will go to the MUX and the output of the MUX will go to all the inputs where RD0 was original connected. Same for RD1.
* The RD0 MUX will have three inputs: RD0, ALUR_3, and MR_4 and the selector is called FRD0.
* The RD1 MUX will have three inputs: RD1, ALUR_3, and MR_4 and the seledtor is called FRD1.
* The logic in the Hazard Unit for for FRD0, looks like this:

```c
if ((RR0_2 == WR_3) && (RFW_3)) {
    FRD0 = 1;
} else if ((RR0_2 == WR_4) && (RFW_4)) {
    FRD0 = 2;
} else {
    FRD0 = 0;
}
```

### 05-ld-stl.s

```assembly
main:
    li a0, 0
    li a1, 1
    sd a1, (a0)
    ld a2, (a0)
    addi a0, a2, 1   # a0 should be 2
    unimp            # marker instruction
```

This program illustrates the need to Flush the EX/MEM registers and Stall the pipeline, since the addi instruction depends on the value loaded by the `ld` instruction. Your Hazard Unit will enable a Stall in the appropriate Pipeline Registers.  

Here is an outline of the implementation:  

* We need to be able to flush the EX/MEM register so that we don’t propogate the instruction in the EX stage. Essentially we need to insert a NOP. To do this, we can just set the CLR input to the EX/MEM registers to 1.  
* We need to stall all the instructions in EX, DR, and IF:  
	- We just need to disable (set enable to 0) on the DR/EX registers, IF/DR registers, and the PC.  
* Here is the logic we need in the Hazard Unit:  

```c
if ((RFW_3 == 1) && (MLD_3 == 1) && ((RR0_2 == WR_3) || (RR1_2 == WR_3))) {
    PC_EN = 0;
    IF_DR_EN = 0;
    DR_EX_EN = 0;
    EX_MEM_CLR = 1;
} else {
    PC_EN = EN_ORG;
    IF_DR_EN = 1;
    DR_EX_EN = 1;
    EX_MEM_CLR = CLR_ORG;
}
```

### 06-jal-fls.s

```assembly
main:
    li a0, 2
    jal foo
    unimp           # marker instruction
foo:
    addi a0, a0, 4  # a0 should be 6
    ret
```

This program illustrates a Control Hazard. Since the jal instruction means that subsequent instructions (the marker) should not be executed, we need to update the PC in the EX stage and flush the pipeline upto EX.  

Here is an outline of the implementation:  

* The second input to the PCBr MUX should come from the ALU Result in the EX stage (not from the MR_4 MUX.  
* The PCBr MUX selector should come from PCbr_2, not PCbr_4.  
* The Hazard Unit need the following logic to Flush IF/DR and DR/EX:  

```c
if (PCbr_2 == 1) {
   IF_EX_CLR = 1;
   EX_DR_CLR = 1;
} else {
   IF_EX_CLR = CLR_ORG;
   EX_DR_CLR = CLR_ORG;
}
```


## Links

Tests: https://github.com/USF-CS631-S24/tests/tree/main/project06  

Autograder: https://github.com/phpeterson-usf/autograder  

### External Dependencies  

This project was relies on the following external repository for additional functionality:  

[Digital](https://github.com/hneemann/Digital.git)  

## Testing

### Manual

To test the circuits, install Digital following their instructions. From the Digital folder, double-click the `.jar` file or run

```bash
java -jar Digatal.jar
```

There will be two primary buttons to use. The Play button will start an interactive circuit in which you can manually click the inputs on and off. The Play button with a green arrow will run the `Test`.

### Autograder

To test the processor using the [Autograder](https://github.com/phpeterson-usf/autograder), first install [Digital](https://github.com/hneemann/Digital.git) on the machine or environment of choice. (Note that assembling the provided Assembly files may result in different instruction counts if using an architexture other than RISC-V.) Configure the path to Digital.jar following example in Autograder's guide. From this repository's folder, run

```bash
grade test
```
