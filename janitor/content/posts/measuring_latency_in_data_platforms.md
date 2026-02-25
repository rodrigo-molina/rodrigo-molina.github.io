+++
date = '2026-02-25T17:59:15+01:00'
draft = false
title = 'Measuring Latency in a Data Platform'
author= "Rodrigo Molina"
tags= ["platform", "engineering", "architecture"]
categories= ["architecture"]
lightgallery= true
+++


## Introduction
Ultimately, Data Platforms solely exist to actually extract value out of the data. 

Conceptually speaking, these perform three things well:

* capture data  
* transform it into usable formats  
* make it available to consumers

At the scale of billions of events per day, the question isn’t whether the system works. It’s:

**How long does it take until data becomes usable?**

That’s latency. And understanding it is key to running a reliable platform.

---

## **Latency Is Not a Single Number**

Latency in data systems is often oversimplified. In reality, it includes:

* **End-to-end latency**: since ingestion until it’s available for consumption  
* **Step latency**: time spent in each component  
* **Freshness**: how current the data is when consumed

And more importantly:

* **Averages don’t tell the story**  
* **Tail latency (p95/p99) is where systems degrade**  
* **Trends matter more than snapshots**

If latency occasionally spikes and you don’t notice, your users will.

---

## **The Real Tradeoff: Latency, Throughput, Cost**

Every data platform is constantly balancing three forces:

| Dimension | Goal |
| ----- | ----- |
| Latency | Make data available to consumers |
| Throughput | Process large volumes efficiently (events per second) |
| Cost | Keep resource usage sustainable |

You don’t get all three for free.

Take batching as an example:

* Larger batches → better compression → higher throughput and lower cost  
* But batching requires waiting → higher latency

This isn’t a flaw in the system, it’s a design choice.

*Good platforms don’t eliminate tradeoffs. They make them explicit.*

---

## **Where Latency Actually Matters**

Not every millisecond is worth optimizing.

Latency matters when it affects outcomes:

* **User-facing data products** need predictable freshness  
* **Downstream systems** depend on timely inputs  
* **Traffic spikes and backfills** can introduce sustained lag, and backlog accumulation is a hard poison pill.

A useful mental model:

Latency is not just delay—it’s how well your system keeps up under pressure.

If your system processes at most **X events/sec** and receives **2X**, the platform is not “slightly slower”, it’s continuously accumulating delay. In the example, after 10 minutes, you should expect roughly 10 minutes of latency. The backlog will only shrink once throughput exceeds input rate.

Understanding these dynamics is more valuable than any single latency number.

---

## **Measuring Latency: The Difference Between Guessing and Knowing**

Most teams think they measure latency. Few actually do.

Common approaches:

* Looking at ingestion vs output timestamps  
* Checking consumer lag in messages  
* Sampling production traffic

These are useful signals, but most likely incomplete.

They tend to be:

* Noisy  
* Hard to compare over time  
* Disconnected from root causes

If measurements aren’t stable and explainable, reasoning about them becomes difficult.

---

## **A Practical Approach That Works**

A reliable latency measurement system should be:

* Representative  
* Consistent  
* Low overhead  
* Affordable

Here’s our approach that meets those criteria.

### **1\. Synthetic Events**

Inject synthetic events continuously into production.

They:

* Follow the exact same pipeline  
* Go through the same routing and transformations  
* Are emitted at a constant rate

This gives:

* Stable measurements  
* Independence from traffic variability  
* Continuous visibility into the system

---

### **2\. Step-Level Timing**

Each component appends a processing timestamp.

From that:

* **Step latency** \= current processing timestamp − previous timestamp  
* **End-to-end latency** \= final timestamp − ingestion timestamp

This turns latency from a black box into a breakdown:

* Where time is spent  
* Where it accumulates  
* Where optimization actually matters

---

### **3\. Golden Consumers**

Data platforms usually expose a small set of ingestion entry points (e.g., APIs, queues). From there, data is routed to multiple destinations such as S3, Kafka, SQS, Elasticsearch, or other APIs.

In this approach, each destination has a **reference consumer** that:

* Tracks synthetic events  
* Measures latency for that specific destination

This helps isolating problems:

* Platform-wide vs destination-specific. For example, if a particular endpoint starts applying backpressure, the degradation can be identified and analyzed in isolation.

Without this, everything looks like “the pipeline is slow.”

---

### **4\. Round-Trip Validation**

The producer of synthetic events also consumes them from one destination. Not all destinations are needed as they are assumingly covered by the golden consumers.

This closes the loop:

* Full end-to-end latency  
* Missing or delayed events  
* Latency distributions over time

Now you’re not just measuring speed, you’re measuring reliability. When an analyst swears an event is missing, we can come back to these numbers.

---

## **What This Enables in Practice**

This is where measurement starts paying off.

### **Focused Optimization**

You know where latency actually accumulates, so effort goes where it matters.

---

### **Early Detection**

Latency trends reveal issues before they become incidents:

* Backlog building  
* Throughput saturation  
* Slow recovery trends

  ---

### **Informed Tradeoffs**

Decisions like:

* Smaller batches vs higher cost  
* Faster processing vs more infrastructure

become explicit, measurable choices.

---

### **Shared Understanding**

Latency becomes a **common language** across:

* Platform teams  
* Data consumers  
* Stakeholders

These expectations form the foundation for data products and business decisions. Understanding both required and actual data freshness is critical.*Does it make sense to buy a lottery ticket from yesterday’s raffle?*

---

## **Be Aware of the Edges**

This approach is pragmatical and practical, not perfect.

* Synthetic events won’t capture every real-world pattern like constant poison pills (skewed events) , bursts or aggressive (or too naive) client side batching  
* Accurate measurement depends on proper clock synchronization  
* Propagating metadata introduces coupling and additional overhead.

These are manageable tradeoffs, but they should be acknowledged.

---

## **Final Thoughts**

Latency in data platforms isn’t something you eliminate.

It’s something you **understand, measure, and continuously rebalance**.

As traffic evolves and systems grow, the “right” balance between latency, throughput, and cost will shift.

Measurement is what keeps that balance grounded in reality.

Without it, you’re guessing.  
With it, you’re engineering.