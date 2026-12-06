# Unit 3 Architectural & Fundamental System Models (CDK5 Chapter 2)

**Group Members:** `<Garrett Hersemeyer, Joaquim Small, Mani Shahrokhi, Jace Rokos, Joel Gauthier>`  
**Assigned Track:** `<Track 2>`  

---

## 1. Architectural Model (CDK5 Section 2.3)

### 1.1 System Architecture Diagram

```mermaid
flowchart TD
    subgraph Edge["Robot Agents (Pods)"]
    A0[Robot a0]
    A1[Robot a1]
    A2[Robot a2]
    A3[Robot a3]
end

    subgraph Host["Python Application (Host)"]
    T[Telemetry State Bus]
    G[Group Scenario]
    E[E-CARGO GRA Solver]
    S[Swarm Orchestrator]
    D[Demo]

    T --> |State snapshot| G
    G --> |Q matrix & L bounds| E
    E --> |Optimal X matrix| S
    D --> |Base and error demonstrations| G
    D --> |Initiate reconfiguration| S
end

A0 -.-> |Simulated asynchronous telemetry| T
A1 -.-> |Simulated asynchronous telemetry| T
A2 -.-> |Simulated asynchronous telemetry| T
A3 -.-> |Simulated asynchronous telemetry| T

    subgraph K["Kubernetes Control Plane"]
    API[Kubernetes API Server]
    DB[etcd]
    API <-->|Reading and writing cluster state| DB
end

S --> |"RPC get/patch (ecargo.role)"| API
API --> |RPC response| S
API --> |Pod role updated| Edge
```

### 1.2 Architectural Analysis
> 1. **Communicating Entities:** Roles and responsibilities of each component.
>The system architecture contains 3 main layers: The agents (Kubernetes pods), the python application, and the Kubernetes control plane. Each layer has its own responsibilities and moving parts. Starting with the agent layer, the agents represent the actual robots that receive responsibilities and are modelled using Kubernetes pods.
>The next layer, the python application, contains the main working system the project uses. Starting with the telemetry state bus, which provides information about the robots’ current capabilities and sends that state snapshot into the group scenario, which is the file that introduces the sensor failure for our Track 2, as well as calculates the robot qualification matrix and constraints. This then leads into the E-CARGO solver, which determines the optimal assignment of each robot to the given roles, and is then sent into the swarm orchestrator, which is responsible for coordinating the role assignment and applying the decisions to the robot pods. There is also the demo runner within this layer, which initiates both the baseline and modified phases of the program.
Finally, the Kubernetes control plane layer, which includes the Kubernetes API server that receives and processes requests to retrieve or modify pod metadata, and etcd, which stores the cluster state which includes that same pod metadata.

> 2. **Communication Paradigms:** Contrast indirect communication vs. direct RPC calls.
>The system contains both indirect communication and direct remote procedure calls. Indirect communication is implemented through the simulated asynchronous telemetry snapshots, and the direct RPC is through the synchronous request-reply communication between the swarm orchestrator and Kubernetes API.
>In terms of indirect communication, this corresponds to the dotted lines in the diagram above. It connects the robots to the telemetry state bus, which allows robots to independently send information such as battery levels, LiDAR functionality (which is important for our Track 2), signal strength, etc., without needing them to communicate directly with the swarm orchestrator. The advantage of using indirect communication is both space and time decoupling, allowing the robots to not need to know what uses their telemetry and not need to be active simultaneously. In this case, this communication is simulated with predefined snapshots.
>In terms of direct communication, this corresponds to the solid request-response lines connecting the swarm orchestrator and the Kubernetes API. These components directly communicate through the GET and PATCH RPC operations, which gets a robot’s current role, and updates the ecargo.role label when a change is required respectively. In this case, the orchestrator must wait for a response before proceeding, which is useful since the orchestrator need to know whether its request has been successfully processed as opposed to indirect communication which does not necessarily need that immediate response.

> 3. **Placement & Reconfiguration Transparency:** Explain how patching `ecargo.role` pod labels achieves dynamic role reassignment without container restarts.
>Reconfiguration transparency is achieved by separating the role assignments of the robots from the execution of their Kubernetes containers. Each robot’s role is represented by the ecargo.role label within its pod metadata. When the E-CARGO solver determines that a role reassignment is needed, the swarm orchestrator sends a PATCH request to the Kubernetes API to update the corresponding label. Since this operation only modifies pod metadata instead of the container, the existing containers can continue running without needing a restart. 
>In Track 2, this lets the system adapt to the LiDAR failure of robot-a1 by redetermining responsibilities among the robots. The affected robot can be reassigned to a role that does not depend on LiDAR functionality, while another robot assumes that position. This demonstrates reconfiguration transparency at the metadata level, as the system can adapt its role assignments without interrupting execution.

---

## 2. Fundamental Models (CDK5 Section 2.4)

### 2.1 Interaction Model

The interaction model describes the order and timing of communication as robot status data produces a new role assignment. The agents are the four robot pods, and their roles are the jobs assigned to them. Telemetry describes each agent's battery level, LiDAR health, payload capacity, wireless signal strength and distance from the base gateway. In this demonstration, Python supplies these values as simulated inputs. The code does not calculate distance from actual LiDAR readings.

For Track 2, `inject_scenario_event()` sets `robot-a1.lidar_ok` to `False` while preserving its other telemetry, including its payload capacity of `0.85`. The scenario module lowers that agent's mapping qualification score. The optimizer then chooses the expected reassignment: `robot-a1` changes from `precision-mapper` to `cargo-carrier`, and `robot-a2` changes from `cargo-carrier` to `precision-mapper`.

#### 2.1.1 Sequence and Timing Diagram

The diagram follows the implemented Phase 2 sequence. The telemetry and scenario participant represents local Python functions. The Kubernetes API participant represents network request-reply communication.

```mermaid
sequenceDiagram
    autonumber
    participant RUN as Demo runner
    participant STATE as Telemetry and scenario
    participant ORCH as Swarm orchestrator
    participant SOLVE as GRA solver
    participant API as Kubernetes API server

    Note over RUN,API: Phase 1 baseline reconciliation has completed
    Note over RUN: Pause for 2 seconds before injecting the event
    RUN->>STATE: inject_scenario_event()
    Note over STATE: Create a fresh baseline snapshot and set a1 lidar_ok to False
    STATE-->>RUN: Event telemetry and pending jobs
    RUN->>ORCH: apply_swarm_reconfiguration(telemetry, jobs)
    ORCH->>STATE: compute_q_and_bounds(telemetry, jobs)
    STATE-->>ORCH: Qualification matrix Q and staffing bounds L_min, L_max
    ORCH->>SOLVE: solve_gra(Q, L_min, L_max)
    Note over SOLVE: Wait for ILP optimization to complete
    SOLVE-->>ORCH: Assignment matrix X
    loop Each robot in order a0, a1, a2, a3
        ORCH->>API: GET current pod
        API-->>ORCH: Current role label
        opt Current role differs from assigned role
            ORCH->>API: PATCH metadata.labels ecargo.role
            API-->>ORCH: Updated pod
        end
    end
    Note over ORCH,API: Expected Phase 2: four GETs and two PATCHes
    ORCH-->>RUN: Return X after printing assignment results
```

The orchestrator first calculates `Q` and the role staffing bounds, then waits for the PuLP solver to return `X`. It subsequently reads each pod and patches `ecargo.role` only when the assigned role differs from the current label. With the expected baseline established and all requests succeeding, Phase 2 performs four pod reads and two patches. The runner executes exactly two reconciliation cycles, baseline and disruption, rather than a continuous polling loop.

#### 2.1.2 Asynchronous Timing and Synchronous Calls

In the intended distributed fleet, agents can publish telemetry independently, and the controller can consume the available state through an indirect communication mechanism. Reports may experience different network and processing delays. Under the CDK5 asynchronous interaction model, the design cannot rely on known bounds for process execution, message delivery or clock drift. A synchronous system model would require explicit bounds on these properties.

The implemented demonstration represents telemetry snapshots using local Python objects. It contains no running publish-subscribe broker or network telemetry collector. Its Kubernetes calls use synchronous, blocking request-reply communication: the orchestrator waits for each response before continuing. This calling pattern does not establish a synchronous distributed system or guarantee a response deadline. The local solver also blocks the controller until optimization completes.

#### 2.1.3 Latency and Response Time

A successful reconciliation includes snapshot creation, qualification scoring, optimization and sequential Kubernetes API exchanges. A simplified latency budget is:

```text
T_reconcile = T_snapshot + T_Q + T_solve + sum(T_GET) + sum(T_PATCH)
```

Here, `T_reconcile` covers the interval from creating the event snapshot through completion of the per-pod API loop, including the final read of `robot-a3` after the required patches. The expression omits local processing overheads. Each API exchange includes request transmission, server processing and the response. Because the calls execute sequentially, their durations accumulate. A deployed robot fleet would additionally incur sensing, telemetry collection and transport delays before the controller can use a report.

The repository provides no measured latency or guaranteed maximum response time. Its two-second sleep occurs after baseline reconciliation and before event injection, so it does not measure failure recovery time. Assessing a response deadline would require timing the individual stages and verifying the resulting state. Physical robot response would also require an acknowledgment from the robot software.

#### 2.1.4 Clock Skew, Freshness and State Snapshots

Clock skew is a difference between clock readings at a particular moment. Clock drift describes clocks advancing at different rates. These effects complicate comparisons between telemetry timestamps from different agents. For example, an older healthy LiDAR report from a robot whose clock is ahead could appear newer than a recent report. Using that stale state could cause the optimizer to overestimate the robot's suitability for mapping.

A real fleet snapshot can combine measurements taken at different times. Collecting the latest available report from every robot does not automatically produce a simultaneous or causally consistent global state. The current simulation creates its data locally and has no sample timestamps, sequence numbers or freshness checks, so it does not implement distributed snapshot coordination.

A deployed design could attach per-agent sequence numbers to identify older or reordered updates, record controller receipt times, and synchronize clocks with a known uncertainty when estimating sample age. Sequence numbers order one agent's updates without synchronizing clocks. Receipt time measures elapsed time since arrival, but cannot reveal how long a report spent in transit. A freshness policy should account for these limitations and mark outdated telemetry before using it for an assignment. These are proposed safeguards rather than features implemented by this demonstration.

#### 2.1.5 Ordering During the Role Handoff

The solver's staffing constraints apply to the final assignment. The orchestrator applies that assignment through separate pod patches, processing `robot-a1` before `robot-a2`. After the first successful patch and before the second, the labels can temporarily indicate two cargo carriers and no precision mapper. There is no atomic transaction covering both pods. This intermediate state follows from the code's ordering and may be too brief for a normal `kubectl get pods` command to capture.

Updating metadata leaves the containers running, but a successful API response alone does not prove that a physical robot has begun its new task. The supplied containers do not execute robot duties or acknowledge role changes. An operational fleet would need a handoff protocol that confirms replacement readiness and task execution as well as updating the desired role labels.

**Implementation references:** [demo runner](../run_demo.py), [telemetry schema](../core/telemetry_bus.py), [Track 2 scenario](../scenarios/group_scenario.py), [GRA solver](../core/ecargo_gra_solver.py) and [swarm orchestrator](../core/swarm_orchestrator.py).

**Theoretical references:** Coulouris, Dollimore, Kindberg and Blair, *Distributed Systems: Concepts and Design*, 5th edition, Section 2.4.1, supported by the authors' [Chapter 2 presentation points](https://www.cdk5.net/instructors-guide/presentation-points/presentation-pointspresetation-points-chapter-2). The authors' [Chapter 14 presentation points](https://www.cdk5.net/instructors-guide/presentation-points/presentation-points-chapter-14) provide further discussion of clocks and global states.

### 2.2 Failure Model
> **[GROUP TODO]:** Add a fault-propagation and recovery diagram and analyze:
> - Exact failure/degradation mode modeled in your assigned track (omission, partial hardware fault, energy exhaustion, or QoS overload)
> - Contrast **crash-stop failures** (Unit 2 reactive pod deletion) against **graceful role reconfiguration** (Unit 3 preemptive E-CARGO handoff)

### 2.3 Security Model
> **[GROUP TODO]:** Add a trust-boundary and threat-model diagram and analyze:
> - Trust boundaries between field robot pods and the Kubernetes control plane
> - Potential threats (e.g., spoofed telemetry falsifying `Q[i,j]`, unauthorized pod label `PATCH` operations, wireless link tampering)
> - Concrete security defenses (Kubernetes RBAC least-privilege `ServiceAccount`, mTLS API authentication, cryptographic payload signing)
