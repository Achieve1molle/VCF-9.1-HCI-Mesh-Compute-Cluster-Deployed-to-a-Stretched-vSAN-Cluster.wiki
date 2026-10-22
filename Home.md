Welcome to the VCF-9.1-HCI-Mesh-Compute-Cluster-Deployed-to-a-Stretched-vSAN-Cluster wiki!

# VCF 9.1 Single-Site Compute Cluster Deployment Toolkit Wiki

This wiki is the detailed operational companion to `README.md` for `VCF-9.1-HCI-Mesh-Compute-Cluster-Deployed-to-a-Stretched-vSAN-Cluster.ps1`.

## Contents

- [Purpose and scope](#purpose-and-scope)
- [System components](#system-components)
- [Wire workflow](#wire-workflow)
- [Control-flow diagram](#control-flow-diagram)
- [Trust and mutation boundaries](#trust-and-mutation-boundaries)
- [Operator runbook](#operator-runbook)
- [Creation specification contract](#creation-specification-contract)
- [Host and NIC mapping contract](#host-and-nic-mapping-contract)
- [Storage and topology contract](#storage-and-topology-contract)
- [Distributed switch contract](#distributed-switch-contract)
- [NSX network-profile contract](#nsx-network-profile-contract)
- [Preflight and validation contract](#preflight-and-validation-contract)
- [Execution contract](#execution-contract)
- [Evidence and auditing](#evidence-and-auditing)
- [Troubleshooting](#troubleshooting)
- [Change control](#change-control)
- [Release notes](#release-notes)

## Purpose and scope

The toolkit guides an administrator through construction of a VCF 9.1 `ClusterCreationSpec` for a new single-site compute cluster. The target cluster uses explicitly selected commissioned hosts, a new vSphere Distributed Switch, selected portgroups, an NSX network profile, and an existing remote vSAN datastore.

The toolkit does not stretch an existing cluster and does not alter the selected storage server cluster. Apply actions construct the local JSON. Infrastructure creation occurs only through the final execution path.

## System components

### Automation workstation

Runs PowerShell 7 in STA mode and hosts the WPF interface, local state, logs, and evidence.

### SDDC Manager

Provides domain, cluster, host, and image inventory; validates the exact cluster creation specification; and receives the creation request only after all execution gates pass.

### vCenter Server

Provides datacenter, distributed-switch template, cluster, datastore, and vSAN datastore inventory used by the guided selectors.

### NSX Manager

Provides read-only transport-zone, pool, host-switch-profile, and uplink-profile inventory used by the network-profile workflow.

### Local evidence folder

Receives timestamped request, response, validation, inventory, and log files.

## Wire workflow

```mermaid
sequenceDiagram
    autonumber
    actor Operator as VCF Administrator
    participant UI as PowerShell WPF Toolkit
    participant SDDC as SDDC Manager
    participant VC as vCenter Server
    participant NSX as NSX Manager
    participant Evidence as Local Evidence Folder

    Operator->>UI: Launch PowerShell 7 STA session
    UI->>UI: Initialize controls and safety state
    Operator->>UI: Load starter or saved creation JSON
    Operator->>UI: Enter SDDC Manager connection details
    UI->>SDDC: Authenticate
    SDDC-->>UI: Session established

    rect rgb(235,245,255)
        Note over Operator,Evidence: Read-only inventory discovery
        UI->>SDDC: GET domains, clusters, hosts, images
        SDDC-->>UI: VCF inventory
        UI->>VC: Discover datacenters, switches, and datastores
        VC-->>UI: vCenter inventory
        UI->>NSX: Discover transport zones, pools, and profiles
        NSX-->>UI: NSX inventory
        UI->>Evidence: Save raw discovery responses
    end

    rect rgb(239,255,242)
        Note over Operator,UI: Local specification construction
        Operator->>UI: Apply domain, image, name, and datacenter
        Operator->>UI: Select storage server and remote datastore
        Operator->>UI: Check commissioned hosts
        UI->>UI: Commit checked hosts and verify hostSpecs count
        Operator->>UI: Build per-host NIC selectors
        UI->>UI: Map physical NICs to vDS uplinks
        Operator->>UI: Apply vDS and portgroups
        Operator->>UI: Apply NSX profile and TEP addressing
        UI->>UI: Update visible ClusterCreationSpec JSON
    end

    rect rgb(255,248,235)
        Note over Operator,Evidence: Preflight and server-side validation
        Operator->>UI: Generate JSON and run local preflight
        UI->>UI: Validate payload structure and references
        UI->>Evidence: Save preflight report
        UI-->>Operator: PASS popup or blocking error popup
        Operator->>UI: Acknowledge design review
        Operator->>UI: Validate with SDDC Manager
        UI->>SDDC: POST exact payload to validations endpoint
        SDDC-->>UI: COMPLETED/SUCCEEDED or detailed failure
        UI->>Evidence: Save validation response
        UI-->>Operator: Validation result popup
    end

    rect rgb(250,240,255)
        Note over Operator,Evidence: Controlled execution
        alt Script did not start with -EnableDeployment
            UI-->>Operator: Execution remains disabled
        else Execution-enabled session
            UI->>UI: Verify acknowledgement and exact payload hash
            Operator->>UI: Execute creation
            UI->>SDDC: Submit exact validated specification
            SDDC-->>UI: Creation task response
            UI->>Evidence: Record submission result
            UI-->>Operator: Display task information
        end
    end
```

## Control-flow diagram

```mermaid
flowchart LR
    A[Start PowerShell 7 STA] --> B[Load starter JSON]
    B --> C[Connect and discover]
    C --> D[General and image]
    D --> E[Storage and topology]
    E --> F[Select hosts]
    F --> G[Build NIC mappings]
    G --> H[Apply vDS and portgroups]
    H --> I[Apply NSX network profile]
    I --> J[Generate creation JSON]
    J --> K{Local preflight passes?}
    K -- No --> I
    K -- Yes --> L[Design review acknowledgement]
    L --> M{SDDC validation succeeds?}
    M -- No --> I
    M -- Yes --> N{Started with EnableDeployment?}
    N -- No --> O[Close and relaunch execution-enabled]
    O --> B
    N -- Yes --> P{Exact editor hash unchanged?}
    P -- No --> K
    P -- Yes --> Q[Execute creation]
    Q --> R[Monitor SDDC task and retain evidence]
```

## Trust and mutation boundaries

### Read-only operations

- SDDC Manager inventory discovery
- vCenter inventory discovery
- NSX inventory discovery
- Local preflight
- Creation-specification generation
- SDDC validation

### Local-state operations

- Applying guided form selections
- Updating the visible creation JSON
- Saving inventory and evidence files
- Calculating the exact editor-content hash

### Infrastructure mutation

Infrastructure mutation begins only when an execution-enabled session submits the exact validated creation specification to SDDC Manager.

## Operator runbook

### 1. Start in validation-only mode

```powershell
Set-Location C:\Script
pwsh -NoProfile -STA `
  -File .\VCF91-SingleSiteCompute-Deployment-v3.5.9-complete.ps1
```

### 2. Load the starter

Load `VCF91-SingleSiteCompute-Starter.json`. A saved work-in-progress or previously generated creation JSON can also be loaded when continuing a controlled test.

### 3. Connect and discover

Enter the SDDC Manager endpoint and credentials, then run discovery. Confirm that the intended domain, storage cluster, commissioned hosts, image, vCenter objects, and NSX objects appear.

### 4. General and image

Select and apply:

- Target workload domain
- New cluster name
- ESXi image or personality
- Target datacenter

### 5. Storage and topology

Select the existing storage server cluster, read its datastores, choose the remote vSAN datastore, and apply the applicable topology. Standard storage omits site-affinity fields. Stretched storage requires the intended topology and site mapping.

### 6. Host selection

Check only the intended unassigned usable hosts. The NIC builder can commit the currently checked rows automatically when `hostSpecs` is empty, but the checked rows remain the authoritative operator selection.

### 7. Distributed switch

Define the vDS name and MTU, set the number of uplinks, build the per-host NIC selectors, map unique physical NICs to uplinks, configure the Management, vMotion, and vSAN portgroups, and apply the switch.

### 8. NSX network profile

Select the applied vDS, addressing method, transport zones, and operational mode. Supported guided addressing paths are:

- None using `NO_IP`
- DHCP using an installed-version-verified value
- New static TEP pool

Apply the NSX configuration to update the local JSON.

### 9. Generate and preflight

Generate the creation specification, run local preflight, and review the popup plus saved report. A passing local preflight does not replace server-side validation.

### 10. Validate with SDDC Manager

Select the design-review acknowledgement and validate the exact editor contents. Preserve the returned validation JSON.

### 11. Enable execution deliberately

Close the validation-only session and relaunch:

```powershell
pwsh -NoProfile -STA `
  -File .\VCF91-SingleSiteCompute-Deployment-v3.5.9-complete.ps1 `
  -EnableDeployment
```

Reload the saved creation JSON, reconnect, rerun preflight, acknowledge the design, and rerun SDDC validation. Do not edit the JSON after successful validation.

### 12. Execute and monitor

When Execute becomes enabled, submit once and use the returned task information and SDDC Manager to monitor progress. Preserve the complete evidence folder.

## Creation specification contract

The root object contains:

- `deployWithoutLicenseKeys`
- `domainId`
- `computeSpec`

The guided workflow supports exactly one cluster specification in `computeSpec.clusterSpecs`.

## Host and NIC mapping contract

- Hosts are selected explicitly by checked grid rows.
- Each selected host must resolve exactly once in current discovered inventory.
- `hostSpecs` stores the commissioned host ID and FQDN.
- Each selected host receives `hostNetworkSpec.vmNics` mappings.
- Physical NIC choices come from the discovered `physicalNics.deviceName` collection.
- Requested uplink count cannot exceed discovered NIC availability.
- Existing matching mappings can be restored into the selectors.

## Storage and topology contract

- Exactly one remote datastore specification is supported.
- The selected datastore uses the discovered vSAN datastore UUID.
- `isStretched` describes the new compute client cluster.
- Standard storage omits topology and site-affinity fields.
- Stretched storage uses the selected topology and server-site mapping.
- The toolkit does not modify the storage server cluster.

## Distributed switch contract

- The guided builder creates a new vDS definition.
- vDS MTU is serialized as the switch setting.
- Management, vMotion, and vSAN portgroups use active and standby uplink lists.
- Traffic-specific MTU values are planning-only and are not serialized as portgroup MTU fields.
- Host NIC mappings reference the selected vDS and uplink names.

## NSX network-profile contract

### TEP None

`overlayVtepSpec.vtepType` is `NO_IP`. Network profiles, IP pools, uplink profiles, and stale host `networkProfileName` references are omitted.

### DHCP

DHCP requires the exact value supported by the installed VCF request schema. The operator acknowledgment indicates that the value was verified against the installed version.

### New static pool

The operator supplies a new pool name, CIDR, gateway, and range. Local checks validate basic shape and address formatting; SDDC Manager remains authoritative.

### Transport zones

At least one named VLAN or OVERLAY transport zone must be applied to the selected switch. The guided workflow does not infer operational suitability from discovery alone.

## Preflight and validation contract

### Local preflight

Checks include:

- Required root and cluster fields
- Exactly one cluster
- Host selection and uniqueness
- Remote datastore shape and UUID
- Topology consistency
- vDS names, MTU, and portgroups
- Per-host NIC mappings
- NSX structure and references
- TEP None omissions
- Root license-less deployment flag
- Existing local structural guards

A pass popup reports failures and warnings. The full result is saved as JSON.

### SDDC validation

The exact current editor JSON is posted to SDDC Manager validation. Success requires:

- `executionStatus = COMPLETED`
- `resultStatus = SUCCEEDED`
- No nested failed or incomplete validation check

The successful payload hash is retained in memory. Any editor change invalidates that state.

## Execution contract

Execution requires all of the following:

1. Script started with `-EnableDeployment`.
2. Current editor content passes local preflight.
3. Design-review acknowledgment is selected.
4. SDDC validation succeeds for the exact editor contents.
5. Current hash matches the validated hash.
6. Target endpoint matches the validated endpoint.
7. No submission has already occurred in the current session.

If any condition is false, Execute remains unavailable or the action is blocked.

## Evidence and auditing

### Primary evidence

- Generated `ClusterCreationSpec` JSON
- Local preflight JSON
- SDDC validation JSON
- Deployment log
- Discovery inventory JSON
- Raw NSX discovery responses
- Selected-cluster datastore responses

### Interpretation

- A generated JSON file proves local construction only.
- A passing local preflight proves local structural checks only.
- A successful SDDC validation proves server-side acceptance of the exact validated payload at that point in time.
- A creation submission response is required to prove execution was requested.
- SDDC task completion is required to prove cluster creation completed.

## Troubleshooting

### Execute is disabled after successful validation

Confirm that the script was launched with `-EnableDeployment`. A validation-only launch intentionally keeps Execute disabled. Relaunch execution-enabled, reload the saved JSON, reconnect, acknowledge the review, and validate again.

### Checked hosts are not saved

Return to Host Selection and confirm the intended rows remain checked. On Distributed Switch, select **Build per-host NIC dropdowns**. The builder commits checked rows when `hostSpecs` is empty and verifies the saved count before creating selectors.

### NIC dropdowns are empty

Review current host inventory for `physicalNics.deviceName`. Confirm the selected host ID resolves exactly once and that discovered NIC count is at least the requested uplink count.

### Local preflight passes with warnings

Review every warning in the preflight JSON. Traffic MTU is planning-only, and local checks do not certify reachability, capacity, compatibility, or production readiness.

### SDDC validation returns failure

Use the popup, saved validation JSON, and deployment log. Correct the exact returned error, rerun preflight, and submit a new validation request.

### Validation becomes stale

Any editor change, form apply action, host change, network change, or automatic required-field correction invalidates the prior validation state.

### Empty NSX profile responses

An empty discovered profile collection does not prove that no NSX profiles exist. Preserve the raw response and use only a guided path that passes installed-version SDDC validation.

## Change control

- Validate revisions in a lab before broader use.
- Retain the prior script and starter for rollback.
- Run a PowerShell parser check before release.
- Use PSScriptAnalyzer where organizational rules permit.
- Protect scripts, logs, and generated payloads as administrative artifacts.
- Do not store credentials in starter or creation JSON.
- Require peer review for changes to endpoint, validation, hash, and execution logic.
- Attach the exact script, starter, documentation, workflow image, and checksums to the controlled release.

## Release notes

### v3.5.9 complete

- Visible pass popups for local preflight and SDDC validation.
- Detailed validation failure reporting.
- Single starter JSON.
- Automatic checked-host commit when building NIC selectors.
- Per-host NIC selectors generated from current host inventory.
- Null-safe saved JSON loading.
- Final-review placement of manual preflight.
- TEP None reference handling.
- Required root `deployWithoutLicenseKeys` handling.
- Removed file-based NSX profile and pool import behavior.
- Exact-payload validation hash and execution gates retained.
