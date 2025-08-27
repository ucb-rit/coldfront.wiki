### Issue  Reference
 https://github.com/ucb-rit/coldfront/issues/478

## Confirming understanding of the current state. 

* ColdFront uses a flexible resource model.
* A ResourceType defines broad categories of resources (e.g. Cluster Directory).
* All cluster-based storage directories fall under the "Cluster Directory" type. 
* Within this type, the system has pre-defined Resource entries representing directory hierarchies on the cluster. For example, there is a top-level Groups Directory resource (with path attribute /global/home/groups/) or scratch directory. 
* Child resources like Groups P2/P3 Directory (path /global/home/groups/pl1data) and Scratch P2/P3 Directory (path /global/scratch/p2p3) exist to denote specific secure-storage subtrees
* These parent/child resources model the cluster’s directory structure and are marked as allocatable. 
* Projects obtain access to resources via Allocation records. An Allocation links a Project to one or more Resources (many-to-many) and can carry additional metadata like status, dates, and attributes
* We will introduce two new Resource entries to represent project-specific directories in the two storage areas: - Groups Project Directory (as a child of the main Groups Directory resource) - Scratch Project Directory (as a child of Scratch Directory) @matt - How and why choose one over the other? 


---

## block data-flow diagram 

```mermaid
flowchart LR
  subgraph Client
    U[User - PI or Manager]
    ADM[Admin]
  end

  subgraph Portal
    UI[Project page and request form]
    REQ[(ProjectDirectoryRequest)]
    WF[Approval workflow]
    ALLOC[(Allocation + Attributes + Users)]
    API[REST endpoints]
    HOOKS[Signals - add members on join]
    FF{Feature flag enabled}
  end

  subgraph DirSvc
    PROV[POST provision]
    CB[POST callback]
  end

  subgraph Cluster
    FS[Create directory on filesystem]
    QUOTA[Apply quota]
    GROUP[Add users to group or ACL]
  end

  subgraph Ops
    USYNC[Usage sync job]
    NOTIF[Email and notifications]
  end

  U --> UI --> REQ
  REQ -->|Pending| WF
  ADM --> WF
  WF -->|Approve| REQ
  WF -->|Send provisioning request| PROV
  PROV -->|202 job id| WF
  PROV --> FS --> QUOTA --> GROUP
  PROV -->|On completion| CB --> API
  API --> ALLOC
  ALLOC --> REQ
  ALLOC --> HOOKS
  REQ -->|Complete| UI
  NOTIF --> U
  NOTIF --> ADM
  USYNC --> ALLOC

```
