# NERSC Infrastructure IRI Metadata

This directory contains JSON documents describing NERSC infrastructure resources using the DOE IRI (Integrated Research Infrastructure) metadata format.

## Overview

The JSON documents follow the IRI Resource Definition schema as documented in the `iri-facility-api-docs/registry` directory. Each document describes a specific infrastructure resource at NERSC using standardized URN identifiers and HAL-style linking.

## Resource Files

### Compute Resources

- **nersc-perlmutter-compute.json** - Perlmutter HPC System overview
  - HPE Cray EX supercomputer
  - 4,608 total nodes (1,792 GPU + 3,072 CPU + 40 login)
  - 89.4 PFLOPS aggregate peak FP64 performance
  - HPE Slingshot 11 interconnect with dragonfly topology

- **nersc-perlmutter-gpu-node.json** - GPU compute node specification
  - 1x AMD EPYC 7763 (64 cores)
  - 4x NVIDIA A100 GPUs (40GB or 80GB)
  - 256 GB DDR4 memory
  - 4x HPE Slingshot 11 NICs (200 Gb/s each)

- **nersc-perlmutter-cpu-node.json** - CPU compute node specification
  - 2x AMD EPYC 7763 (128 cores total)
  - 512 GB DDR4 memory
  - 1x HPE Slingshot 11 NIC (200 Gb/s)

- **nersc-perlmutter-a100-gpu.json** - NVIDIA A100 GPU specification
  - 40GB HBM2 memory
  - 1555 GB/s memory bandwidth
  - NVLink Gen 3 interconnect
  - Performance: 9.7 TF FP64, 19.5 TF FP32, 155.9 TF TF32

### Storage Resources

- **nersc-perlmutter-scratch-storage.json** - Perlmutter scratch storage system
  - 44 PB all-flash Lustre storage
  - 7.8 TB/s read, 6.6 TB/s write bandwidth
  - 4 million IOPS (4 KiB random)
  - 16 metadata servers, 370 OSTs

- **nersc-perlmutter-scratch-filesystem.json** - Scratch filesystem
  - High-performance temporary storage
  - 8-week purge policy based on atime
  - Mounted at /pscratch ($PSCRATCH)

- **nersc-global-home-filesystem.json** - User home directories
  - Permanent storage for dotfiles and source code
  - 7-day snapshot capability
  - Mounted at /global/homes ($HOME)
  - DVS protocol for compute node access

- **nersc-community-filesystem.json** - Community File System (CFS)
  - Project-based permanent storage
  - Snapshot capability
  - Mounted at /global/cfs/cdirs ($CFS)
  - Supports up to 10 directories per project

- **nersc-global-common-filesystem.json** - Software installation platform
  - For software stacks and conda environments
  - Read-only on compute nodes
  - Mounted at /global/common

- **nersc-hpss-archive.json** - HPSS tape archive
  - Long-term archival storage
  - Tape-based system (in use since 1998)
  - Accessed via hsi and htar tools

### Service Resources

- **nersc-dtn-service.json** - Data Transfer Node service
  - 4 interactive DTN nodes (dtn01-04.nersc.gov)
  - 2x 100 Gb/s internet links
  - 2x 100 Gb/s internal storage links
  - Globus, GridFTP, SSH/SCP support
  - Access to all NERSC filesystems

## Index File

- **nersc-resources-index.json** - Master index of all resource files with resource types

## Resource Type Hierarchy

Resources are classified using DOE IRI URN identifiers:

```
urn:doe-iri:resource:compute:system       - Compute systems
urn:doe-iri:resource:compute:node         - Compute nodes
urn:doe-iri:resource:compute:gpu          - GPUs
urn:doe-iri:resource:storage:system       - Storage systems
urn:doe-iri:resource:storage:filesystem   - Filesystems
urn:doe-iri:resource:storage:object       - Object/archive storage
urn:doe-iri:resource:service:dtn          - Data transfer services
```

## Relationships

Resources are linked using HAL-style `_links` with IRI relation types:

- `iri:located-at` - Physical location at NERSC site
- `iri:has-node` - System contains nodes
- `iri:has-cpu` - Node contains CPUs
- `iri:has-gpu` - Node contains GPUs
- `iri:provides-filesystem` - Storage system provides filesystem
- `iri:accesses-mount` - Service accesses filesystem mount

## Data Sources

These documents were created from:
- NERSC public documentation at nersc.gitlab.io
- Perlmutter architecture specifications
- Filesystem and storage system documentation
- DTN and HPSS service documentation

## Schema Version

All documents use schema version 1.0.0 of the IRI Resource Definition format.

## Notes

- URIs use example `api.nersc.gov` endpoints (not actual production URLs)
- Some resource-specific attributes extend beyond the base IRI schema
- Resource status timestamps use ISO 8601 format
- All capacity values use binary (GiB, TiB, PiB) not decimal units
