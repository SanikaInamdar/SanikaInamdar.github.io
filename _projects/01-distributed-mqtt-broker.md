---
layout: page
title: "AstraMQ: Distributed MQTT Broker"
description: fault-tolerant MQTT broker cluster in Go for large-scale IoT · IEEE ESCI 2024, ICCCNT 2025
img: assets/img/mqtt-broker.png
importance: 1
category: distributed systems
when: "2023 – 2024"
summary: "A fault-tolerant cluster of MQTT brokers for large-scale IoT messaging, built as a three-person final-year project. It led to two IEEE papers and won 2nd Runner-Up at Impetus and Concepts."
stack: ["Go", "Mochi MQTT", "Redis Streams", "Memberlist", "Docker", "React"]
links:
  - label: "IEEE ESCI 2024"
    url: "https://ieeexplore.ieee.org/document/10497427"
  - label: "AstraMQ paper"
    url: "https://ieee-hpec.org/wp-content/uploads/2025/01/76.pdf"
---

Final-year project at PICT with Rohan Doshi and Tanmay Karmarkar, sponsored and mentored by Ishan Daga from Golain and guided by Prof. Madhuri Wakode.

A traditional MQTT broker runs on a single machine, so that machine sets the limit on clients, and its failure stops every message. We built a cluster of brokers instead:

- a **load balancer** is the single entry point, and assigns each client to a live broker in round-robin order;
- brokers share messages through **Redis Streams**, so each needs one connection to the log rather than one to every other broker;
- brokers find each other through **gossip** (HashiCorp Memberlist), and the load balancer hears about joins and departures as they happen;
- when a broker goes down, its clients **reconnect** and land on a healthy one;
- a **React dashboard** shows which brokers are up and where clients are connected.

The first design put the load balancer in the path of every message, and polled for new brokers every five seconds. Testing showed the polling was slowing the load balancer down, so the second version replaced it with events. We also studied etcd with Raft, and Apache Kafka, as alternatives.

In a local benchmark with three brokers on one laptop, ten publishers and ten subscribers, mean latency was 37.4 ms and the maximum was 42.1 ms. Because everything ran on one machine, we never saw how the cluster behaves when the network between brokers splits. That is still the question I most want to explore.

**Papers and awards**

- "Distributed MQTT Broker: A Load-Balanced Redis-Based Architecture", IEEE ESCI 2024, Pune: [IEEE Xplore](https://ieeexplore.ieee.org/document/10497427)
- "AstraMQ: Distributed MQTT Broker", accepted at IEEE ICCCNT 2025 and presented as a poster at IEEE HPEC: [paper](https://ieee-hpec.org/wp-content/uploads/2025/01/76.pdf)
- 2nd Runner-Up, Concepts (CN domain), INC 2024 (Impetus and Concepts, PICT)
