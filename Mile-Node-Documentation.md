# Mile Node Documentation 

* [Introduction](#introduction)
* [Node Setup](#node-setup)
* [Minting Premium](#minting-premium)
* [Mile Shell Commands](#mile-shell-commands)
* [Join Mile Testnet](#join-mile-testnet)
* [FAQ](#faq)

## Introduction
Basically there are two types of nodes: active and passive nodes.

### Active (Consensus) Node

Registered with 10 000—100 000 XDR node that takes part in blockchain consensus (that keeps blockchain operation on). 

Active nodes can vote for MILE/XDR rate and can receive [minting premium](#minting premium).

### Passive Node

Unregistered node. It doesn't take part in blockchain consensus, doesn't receive minting premium, it can't vote for MILE/XDR rate, but it stores the full blockchain. 

## Node Setup

To run a node your node host must comply with certain [requirements](#requirements).

To set up [active (consesus) node](#active-consensus-node) you need to go trough these steps:

1. [Download and install Mile Node And Mile Shell](#download-and-install-mile-node-and-mile-node-shell)
2. [Launch Mile Node And Mile Shell](#launch-mile-node-and-mile-shell)
3. [Register node](#node-registration) 

To set up [passive node](#passive-node) you need only steps 1—2.

**Note:** As soon as [minting premium](#minting-premium) for running an consesus node depends on the amount of blocks in the blockchain your node closed, to receive the maximum possible premium your node have to stay active and online permanently. To do so you might want to use web hosting services. 

### Requirements

* OS Supported: Linux Centos 7.x

* System:

 | Minimum | Recommended |
 |:-------:| :----------:|
 |2 GB RAM|8 GB RAM|
 |1 CPU core|8 CPU cores|
 |60GB HDD|512GB SDD|
 
* Static IP address (only for active nodes).

### Download And Install Mile Node And Mile Shell

You can install Mile Node and Mile Shell using package managers like [RPM](#RPM) or [YUM](#YUM). 

Main-net Genesis Block is included in the package.
