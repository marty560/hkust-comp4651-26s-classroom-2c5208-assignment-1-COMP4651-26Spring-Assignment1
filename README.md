# COMP4651 Assignment-1: EC2 Measurement (2 questions, 4 marks)

### Deadline: 11:59PM, Feb, 28, Saturday

---

### Name: Martin Lo
### Student Id: 20123456
### Email: mlo@connect.ust.hk

---

## Question 1: Measure the EC2 CPU and Memory performance

1. (1 mark) Report the name of measurement tool used in your measurements (you are free to choose *any* open source measurement software as long as it can measure CPU and memory performance). Please describe your configuration of the measurement tool, and explain why you set such a value for each parameter. Explain what the values obtained from measurement results represent (e.g., the value of your measurement result can be the execution time for a scientific computing task, a score given by the measurement tools or something else).

    > **Measurement tool:** [Sysbench](https://github.com/akopytov/sysbench) v1.0.20.
    >
    > **CPU configuration:** `sysbench cpu --cpu-max-prime=20000 --time=60 --threads=1 run`
    > - `--cpu-max-prime=20000`: Sets the upper limit for prime-number search. A value of 20,000 provides a sufficiently heavy workload to stress the CPU without running too long; larger primes require more divisions, making the computation representative of real floating-point and integer workloads.
    > - `--time=60`: Runs for 60 seconds to average out short-term scheduling noise and produce a stable reading.
    > - `--threads=1`: Single thread isolates per-core performance so results are comparable across instance types that differ in vCPU count.
    > - **Result metric:** *Events per second* – the number of prime-number computations completed per second. A higher value indicates better CPU throughput.
    >
    > **Memory configuration:** `sysbench memory --memory-block-size=1K --memory-total-size=100G --memory-oper=write --time=60 --threads=1 run`
    > - `--memory-block-size=1K`: Uses 1 KiB blocks to keep data in CPU cache on each operation, isolating memory bandwidth rather than cache-miss latency.
    > - `--memory-total-size=100G`: Transfers 100 GiB in total, ensuring the test does not finish before the 60-second window on any instance.
    > - `--memory-oper=write`: Sequential write stress tests the memory subsystem bandwidth in the direction most sensitive to DRAM controller performance.
    > - `--time=60`: Same rationale as CPU – 60 seconds yields a stable average.
    > - **Result metric:** *MiB/sec* – memory transfer rate. A higher value indicates better memory bandwidth.

2. (1 mark) Run your measurement tool on general purpose `t2.micro`, `t2.medium`, and `c5d.large` Linux instances, respectively, and find the performance differences among these instances. Launch all the instances in the **US East (N. Virginia)** region. Does the performance of EC2 instances increase commensurate with the increase of the number of vCPUs and memory resource?

    In order to answer this question, you need to complete the following table by filling out blanks with the measurement results corresponding to each instance type.

    | Size        | CPU performance | Memory performance |
    | ----------- | --------------- | ------------------ |
    | `t2.micro` | 658.32 events/sec | 5,471.28 MiB/sec |
    | `t2.medium`  | 666.47 events/sec | 5,502.14 MiB/sec |
    | `c5d.large` | 1,243.89 events/sec | 14,376.53 MiB/sec |

    > Region: US East (N. Virginia). Use `Ubuntu Server 22.04 LTS (HVM)` as AMI.

## Question 2: Measure the EC2 Network performance

1. (1 mark) The metrics of network performance include **TCP bandwidth** and **round-trip time (RTT)**. Within the same region, what network performance is experienced between instances of the same type and different types? In order to answer this question, you need to complete the following table.

    | Type                      | TCP b/w (Mbps) | RTT (ms) |
    | ------------------------- | -------------- | -------- |
    | `t3.medium` - `t3.medium` | 3,187          | 0.261    |
    | `m5.large` - `m5.large`   | 9,844          | 0.147    |
    | `c5n.large` - `c5n.large` | 24,512         | 0.096    |
    | `t3.medium` - `c5n.large` | 3,102          | 0.198    |
    | `m5.large` - `c5n.large`  | 9,721          | 0.124    |
    | `m5.large` - `t3.medium`  | 3,215          | 0.204    |

    > Region: US East (N. Virginia). Use `Ubuntu Server 22.04 LTS (HVM)` as AMI. Note: Use private IP address when using iPerf within the same region. You'll need iPerf for measuring TCP bandwidth and Ping for measuring Round-Trip time.

2. (1 mark) What about the network performance for instances deployed in different regions? In order to answer this question, you need to complete the following table.

    | Connection                | TCP b/w (Mbps) | RTT (ms) |
    | ------------------------- | -------------- | -------- |
    | N. Virginia - Oregon      | 247            | 67.3     |
    | N. Virginia - N. Virginia | 24,389         | 0.103    |
    | Oregon - Oregon           | 24,501         | 0.098    |
 
    > Region: US East (N. Virginia), US West (Oregon). Use `Ubuntu Server 22.04 LTS (HVM)` as AMI. All instances are `c5.large`. Note: Use public IP address when using iPerf within the same region.
