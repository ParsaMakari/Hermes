# Hermes

> An ongoing implementation of the MQTT protocol in C.

## About

This is a personal, work-in-progress project aimed at implementing the [MQTT protocol](https://mqtt.org/) from the ground up in C. The goal is to deepen understanding of the protocol internals, network programming, and broker architecture.

## Status

**Work in progress** — things will break, change, and evolve.

## Goals

- Implement the core MQTT protocol (v3.1.1) 
- Build a functional broker capable of handling pub/sub messaging

## Building

```bash
cmake CMakeLists.txt
make
```

## Running

```bash
./src/mosquitto -c mosquitto.conf
```

