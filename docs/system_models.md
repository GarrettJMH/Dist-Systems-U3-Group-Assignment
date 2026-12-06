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
<<<<<<< HEAD

> 1.**Communicating Entities:** Roles and responsibilities of each component.
> 3.**Communication Paradigms:** Contrast indirect communication vs. direct RPC calls.
> 5.**Placement & Reconfiguration Transparency:** Explain how patching `ecargo.role` pod labels achieves dynamic role reassignment without container restarts.
=======
1. **Communicating Entities:** Roles and responsibilities of each component.

The system architecture contains 3 main layers: The agents (Kubernetes pods), the python application, and the Kubernetes control plane. Each layer has its own responsibilities and moving parts. Starting with the agent layer, the agents represent the actual robots that receive responsibilities and are modelled using Kubernetes pods.

The next layer, the python application, contains the main working system the project uses. Starting with the telemetry state bus, which provides information about the robots’ current capabilities and sends that state snapshot into the group scenario, which is the file that introduces the sensor failure for our Track 2, as well as calculates the robot qualification matrix and constraints. This then leads into the E-CARGO solver, which determines the optimal assignment of each robot to the given roles, and is then sent into the swarm orchestrator, which is responsible for coordinating the role assignment and applying the decisions to the robot pods. There is also the demo runner within this layer, which initiates both the baseline and modified phases of the program.
Finally, the Kubernetes control plane layer, which includes the Kubernetes API server that receives and processes requests to retrieve or modify pod metadata, and etcd, which stores the cluster state which includes that same pod metadata.

2. **Communication Paradigms:** Contrast indirect communication vs. direct RPC calls.

The system contains both indirect communication and direct remote procedure calls. Indirect communication is implemented through the simulated asynchronous telemetry snapshots, and the direct RPC is through the synchronous request-reply communication between the swarm orchestrator and Kubernetes API.

In terms of indirect communication, this corresponds to the dotted lines in the diagram above. It connects the robots to the telemetry state bus, which allows robots to independently send information such as battery levels, LiDAR functionality (which is important for our Track 2), signal strength, etc., without needing them to communicate directly with the swarm orchestrator. The advantage of using indirect communication is both space and time decoupling, allowing the robots to not need to know what uses their telemetry and not need to be active simultaneously. In this case, this communication is simulated with predefined snapshots.

In terms of direct communication, this corresponds to the solid request-response lines connecting the swarm orchestrator and the Kubernetes API. These components directly communicate through the GET and PATCH RPC operations, which gets a robot’s current role, and updates the ecargo.role label when a change is required respectively. In this case, the orchestrator must wait for a response before proceeding, which is useful since the orchestrator need to know whether its request has been successfully processed as opposed to indirect communication which does not necessarily need that immediate response.

3. **Placement & Reconfiguration Transparency:** Explain how patching `ecargo.role` pod labels achieves dynamic role reassignment without container restarts.

Reconfiguration transparency is achieved by separating the role assignments of the robots from the execution of their Kubernetes containers. Each robot’s role is represented by the ecargo.role label within its pod metadata. When the E-CARGO solver determines that a role reassignment is needed, the swarm orchestrator sends a PATCH request to the Kubernetes API to update the corresponding label. Since this operation only modifies pod metadata instead of the container, the existing containers can continue running without needing a restart. 

In Track 2, this lets the system adapt to the LiDAR failure of robot-a1 by redetermining responsibilities among the robots. The affected robot can be reassigned to a role that does not depend on LiDAR functionality, while another robot assumes that position. This demonstrates reconfiguration transparency at the metadata level, as the system can adapt its role assignments without interrupting execution.
>>>>>>> 8dc1cf92204ce6458f5d4b3cb85c227f9eaa90bf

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
    participant STATE as Scenario / telemetry
    participant ORCH as Orchestrator
    participant SOLVE as GRA solver
    participant API as Kubernetes API

    Note over RUN,ORCH: Phase 1 baseline complete
    RUN->>RUN: time.sleep(2)
    RUN->>STATE: inject_scenario_event()
    Note over RUN,STATE: Fresh snapshot<br/>Set robot-a1 lidar_ok = False
    STATE-->>RUN: Telemetry, pending_jobs
    RUN->>ORCH: apply_swarm_reconfiguration(...)
    ORCH->>STATE: q_bounds_fn(telemetry, pending_jobs)
    STATE-->>ORCH: Q, L_min, L_max
    ORCH->>SOLVE: solve_gra(Q, L_min, L_max)
    SOLVE-->>ORCH: Assignment matrix X

    loop Each robot (a0 to a3)
        ORCH->>API: GET pod
        API-->>ORCH: Pod metadata
        opt Current role differs from assigned role
            ORCH->>API: PATCH ecargo.role
            API-->>ORCH: Updated pod
        end
    end

    Note over ORCH,API: Expected 4 GETs and 2 PATCHes
    ORCH->>ORCH: Print assignment and utility
    ORCH-->>RUN: Return X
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

<<<<<<< HEAD
> **[GROUP TODO]:** Add a fault-propagation and recovery diagram and analyze:
> -Exact failure/degradation mode modeled in your assigned track (omission, partial hardware fault, energy exhaustion, or QoS overload)
> -Contrast **crash-stop failures** (Unit 2 reactive pod deletion) against **graceful role reconfiguration** (Unit 3 preemptive E-CARGO handoff)
=======
The failure model defines the ways a system's processes and communication channels can fail, so that designers can state what the system tolerates and what it does not. CDK5 classifies failures as omission failures, arbitrary (Byzantine) failures and timing failures. Track 2 models a **partial hardware fault**: `robot-a1` loses its LiDAR sensor, but its process, drivetrain, network link and payload capacity of `0.85` continue to work. The robot can no longer perform one role correctly, but it can still perform others.

#### 2.2.1 Fault Propagation and Recovery Diagram

The diagram follows the fault from the failed sensor to the corrected role labels. The lower part contrasts it with the crash-stop handling used in Unit 2.

```mermaid
flowchart TD
    subgraph Fault["1. Fault: partial hardware degradation"]
        F1["robot-a1 LiDAR fails"]
        F2["Drivetrain, payload 0.85, battery 90% and network link still healthy"]
    end

    subgraph Detect["2. Detection through telemetry"]
        D1["Telemetry reports lidar_ok = False"]
        D2["robot-a1 still reports battery, payload, RSSI and distance"]
    end

    subgraph Contain["3. Containment in the qualification matrix Q"]
        C1["precision-mapper score: 0.828 to 0.02"]
        C2["lead-scout score: 0.935 to 0.125"]
        C3["cargo-carrier score unchanged: 0.765"]
    end

    subgraph Recover["4. Recovery by graceful role reconfiguration"]
        R1["GRA solver keeps every role staffed within L_min and L_max"]
        R2["PATCH robot-a1: precision-mapper to cargo-carrier"]
        R3["PATCH robot-a2: cargo-carrier to precision-mapper"]
        R4["All four pods keep running, RESTARTS = 0"]
    end

    F1 --> D1
    F2 --> D2
    D1 --> C1
    D1 --> C2
    D2 --> C3
    C1 --> R1
    C2 --> R1
    C3 --> R1
    R1 --> R2
    R2 --> R3
    R3 --> R4

    subgraph Unit2["Contrast: Unit 2 crash-stop handling"]
        U1["Pod stops or is deleted"]
        U2["Controller detects missing replica"]
        U3["New identical replica is created"]
        U4["Capacity is lost until the replacement is ready"]
        U1 --> U2 --> U3 --> U4
    end
```

#### 2.2.2 Classifying the Track 2 Failure

The LiDAR fault is a failure of one component inside an agent, not a failure of the agent's process. A crash failure would stop `robot-a1` completely, and its telemetry would stop arriving. In Track 2, `robot-a1` keeps reporting telemetry and accepting label changes. It is therefore still useful to the swarm.

The fault is also **detectable**, because the robot reports it honestly through the `lidar_ok` flag. This resembles CDK5's *fail-stop* idea applied to a single capability: other parts of the system can tell that mapping has failed and respond. The more dangerous case would be a sensor that continues to produce plausible but incorrect readings while `lidar_ok` remains `True`. That would be an **arbitrary failure**. The current design cannot detect it, because the scenario module trusts the telemetry values it receives.

The table shows how the fault changes `robot-a1`'s qualification scores, calculated from `compute_q_and_bounds()`:

| `robot-a1` role | Baseline `Q` | After LiDAR fault | Reason |
| :--- | ---: | ---: | :--- |
| `lead-scout` | 0.935 | 0.125 | LiDAR multiplier drops from 0.95 to 0.05 |
| `precision-mapper` | 0.828 | 0.02 | Mapping requires a healthy LiDAR |
| `cargo-carrier` | 0.765 | 0.765 | Battery x payload, which the fault does not affect |
| `standby` | 0.36 | 0.36 | Battery only |

Because each role must have at least `L_min` agents, the solver cannot leave `precision-mapper` empty. It moves the role to the next most qualified robot, `robot-a2` (score 0.81), and gives `robot-a2`'s former cargo work to `robot-a1`. The fault therefore causes only a small loss of total swarm utility, from about 3.364 to about 3.275, rather than the loss of a whole agent.

#### 2.2.3 Crash-Stop Failures vs. Graceful Role Reconfiguration

| Aspect | Unit 2: crash-stop, reactive pod replacement | Unit 3 Track 2: graceful role reconfiguration |
| :--- | :--- | :--- |
| Failure assumed | The whole process stops and does not resume | One capability fails; the process keeps running |
| Detection | The controller notices a missing or terminated replica | Telemetry reports `lidar_ok = False` |
| Response | Delete the pod and create an identical replacement | Re-solve GRA and patch `ecargo.role` labels |
| Assumption about nodes | Replicas are identical and stateless, so any replacement works | Agents are heterogeneous, so tasks must match the remaining capabilities |
| Effect on the faulty node | Discarded, including its working parts | Kept and given a role that does not need LiDAR |
| Service continuity | Capacity is reduced until the new pod is scheduled and ready | Every role stays staffed; no pod is restarted (`RESTARTS = 0`) |
| Timing | After the failure has happened | Before a failing sensor causes a failed mapping task |

Crash-stop recovery suits Unit 2's identical web replicas, because a new copy is as good as the old one. It suits a robot swarm poorly. A physical robot cannot be recreated by scheduling a new pod. Restarting `robot-a1`'s container would not repair its LiDAR. Discarding the robot would also waste a healthy drivetrain and payload bay. Graceful reconfiguration instead treats failure as a change in capability. It **masks** the fault at the service level: the swarm still provides scouting, mapping and cargo transport, even though one robot can no longer map.

#### 2.2.4 Failures the Model Does Not Handle

The recovery path depends on the reconciliation loop itself working correctly. The current implementation has the following limits:

- **Partial reconfiguration.** As noted in Section 2.1.5, the two patches are not atomic. If the `robot-a1` patch succeeds and the `robot-a2` patch fails, the labels show two cargo carriers and no precision mapper. The orchestrator does not retry. Re-running the demo is safe, though, because the orchestrator only patches labels that differ from the solver's assignment, so already-applied changes are skipped.
- **Omission of telemetry.** If a robot's reports stop arriving, the controller has no way to tell whether the robot crashed or its link failed. The simulation always supplies complete telemetry, so this case is not modelled. Track 3 addresses signal decay explicitly.
- **Infeasible assignments.** If too many robots lose capabilities to satisfy every `L_min`, `solve_gra()` raises a `RuntimeError` instead of producing a degraded assignment. A production design would need a fallback, such as relaxing lower-priority role bounds.
- **Untrusted or faulty reports.** Arbitrary sensor failures and deliberately falsified telemetry both feed incorrect values into `Q`. Section 2.3 covers the security side of this risk.

**Implementation references:** [Track 2 scenario](../scenarios/group_scenario.py), [telemetry schema](../core/telemetry_bus.py), [GRA solver](../core/ecargo_gra_solver.py) and [swarm orchestrator](../core/swarm_orchestrator.py).

**Theoretical references:** Coulouris, Dollimore, Kindberg and Blair, *Distributed Systems: Concepts and Design*, 5th edition, Section 2.4.2, supported by the authors' [Chapter 2 presentation points](https://www.cdk5.net/instructors-guide/presentation-points/presentation-pointspresetation-points-chapter-2).
>>>>>>> 8dc1cf92204ce6458f5d4b3cb85c227f9eaa90bf

### 2.3 Security Model

The security model identifies which principals are trusted to supply telemetry, compute assignments, and change the fleet's role labels. Under CDK5 Section 2.4.3, an adversary can impersonate a participant or observe, alter, inject, and replay messages on a communication channel. A secure channel authenticates the communicating principals and protects message confidentiality and integrity. The controller must also decide whether a report is recent enough and whether its sender is authorized to provide it. Denial of service remains possible even when the channel is protected.

#### 2.3.1 Trust Boundaries and Threat Model Diagram

The security model separates the proposed field fleet, Python controller, and Kubernetes control plane. Telemetry is simulated locally, while Kubernetes GET and conditional PATCH requests cross an actual API trust boundary. The dashed paths represent proposed field communication and defenses.

```mermaid
flowchart TD
    subgraph EDGE["Field fleet (proposed)"]
        ROBOT["Robot sensor and device identity"]
    end

    subgraph HOST["Python controller"]
        INGRESS["Proposed checks<br/>mTLS, signature, freshness, validation"]
        LOCAL["Simulated snapshot and fault"]
        STATE["Telemetry snapshot"]
        DECIDE["Compute Q and bounds, solve X"]
        RUNNER["Orchestrator with API credentials"]
        INGRESS -.-> STATE
        LOCAL --> STATE
        STATE --> DECIDE --> RUNNER
    end

    subgraph CLUSTER["Kubernetes control plane"]
        API["API authentication and authorization"]
        POLICY["Proposed scoped RBAC and admission"]
        POD["Fleet pod role labels"]
        API --> POD
        POLICY -.-> API
    end

    ROBOT -. "Proposed wireless telemetry" .-> INGRESS
    WIRE["Threats: spoof, intercept,<br/>alter, or replay"] -.-> INGRESS
    RUNNER <-->|"Live GET and PATCH if role differs"| API
    WRITE["Threat: unauthorized<br/>or misused PATCH"] -.-> API
```

The protected assets include telemetry, job demand, qualification matrix `Q`, staffing bounds, assignment matrix `X`, API credentials, and `ecargo.role` labels.

#### 2.3.2 Security Threats and Attack Surfaces

- **Telemetry spoofing:** False sensor measurements can manipulate `Q[i,j]` and cause unsuitable role assignments. False RSSI or job counts can also alter staffing requirements.
- **Unauthorized PATCH operations:** A compromised or overprivileged Kubernetes identity could modify role labels without consulting the solver.
- **Wireless tampering:** In a deployed fleet, attackers could intercept, alter, inject, or replay telemetry reports.
- **Assignment integrity:** An optimal GRA solution does not guarantee safety if its inputs are false or hardware eligibility is not enforced.

#### 2.3.3 Authentication and Authorization

The runner uses kubeconfig or falls back to in-cluster configuration. Its effective permissions depend on the cluster, and the supplied manifest defines no dedicated ServiceAccount or RBAC policy.

A proposed deployment should use a dedicated ServiceAccount with namespace-scoped RBAC allowing only `get` and `patch` on the four robot pods. Furthermore, a validating admission policy should restrict the runner's changes to the permitted `ecargo.role` label and approved role values, since RBAC alone cannot enforce field-level restrictions. Conditional writes and protected, short-lived credentials would reduce conflicting updates and credential misuse.

#### 2.3.4 Secure Communication and Telemetry Integrity

- **Mutual TLS (mTLS):** Authenticate both communication endpoints and protect data in transit. API client certificates could provide mTLS, while ServiceAccount tokens over server-authenticated TLS offer a separate authentication method.
- **Cryptographic signing:** Verify each report's origin and integrity using an enrolled robot's public key.
- **Replay protection:** Use authenticated sequence numbers, session identifiers, and timestamps to reject duplicate, outdated, or stale reports.
- **Input validation:** Verify robot identities, telemetry ranges, job counts, and the validity of `Q`, staffing bounds, and `X` before applying assignments.

However, authenticated telemetry may still contain false measurements from a faulty or compromised device. Independent diagnostics and hard eligibility constraints should protect safety-critical duties.

#### 2.3.5 Track 2 Security Implications

The simulated LiDAR failure reduces robot-a1's mapping qualification from **0.828 to 0.020**, while its cargo qualification remains **0.765**. Consequently, robot-a1 is expected to become a cargo carrier, and robot-a2 becomes the precision mapper. False or replayed healthy telemetry could conceal the failure, while a false failure report could trigger unnecessary reassignment.

Furthermore, the two label updates are not atomic. An interrupted handoff could leave two cargo carriers and no precision mapper. A deployed system should verify replacement readiness, track assignment versions, and require acknowledgments before confirming the transition. Affected duties should enter a safe state if the handoff fails.

#### 2.3.6 Availability and Security Limitations

Wireless disruption, excessive requests, solver infeasibility, or API failure can prevent reconfiguration. Proposed defenses include network isolation, rate limiting, bounded retries, request deadlines, and security auditing. These measures reduce disruption and improve detection but cannot guarantee availability.

The demonstration implements simulated telemetry, local optimization, and Kubernetes metadata updates. Physical robot duties, the proposed security controls, effective cluster permissions, and attack recovery have not been verified through live security tests.

**Implementation references:** [assignment requirements](../README.md), [security investigation](../SECURITY_INVESTIGATION.md), [demo runner](../run_demo.py), [telemetry schema](../core/telemetry_bus.py), [Track 2 scenario](../scenarios/group_scenario.py), [GRA solver](../core/ecargo_gra_solver.py), [swarm orchestrator](../core/swarm_orchestrator.py), and [fleet manifest](../manifests/swarm_fleet.yaml).

**Theoretical references:** Coulouris, Dollimore, Kindberg and Blair, *Distributed Systems: Concepts and Design*, 5th edition, [Section 2.4.3, pp. 71–75](https://cs.petrsu.ru/~vadim/books/george-coulouris-distributed-systems-concepts-and-design-5th-edition.pdf#page=89), especially Figures 2.18 and 2.19.

**Technical references:** Kubernetes [authentication](https://kubernetes.io/docs/reference/access-authn-authz/authentication/), [ServiceAccounts](https://kubernetes.io/docs/concepts/security/service-accounts/), [RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/), [validating admission policy](https://kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/), [API concepts](https://kubernetes.io/docs/reference/using-api/api-concepts/), [network policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/), and [auditing](https://kubernetes.io/docs/tasks/debug/debug-cluster/audit/). See also [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446.html) for TLS 1.3, [RFC 8032](https://www.rfc-editor.org/rfc/rfc8032.html) for EdDSA signatures, and [RFC 8785](https://www.rfc-editor.org/rfc/rfc8785.html) for JSON canonicalization.
