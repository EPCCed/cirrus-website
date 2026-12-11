---
layout: single
title: Cirrus NCR for CCE proposals
summary: 
---

## Description

This page provides basic information for potential submissions to the [UKRI Community Centre (CCE) of Excellence call](https://www.ukri.org/opportunity/uk-compute-roadmap-community-centres-of-excellence/).


The Cirrus NCR team are also happy to arrange individual meetings with potential CCE submission teams to discuss specifics of how the CCE could work with the service and what the service can offer the CCE. If you wish to arrange such a meeting, please contact [support@cirrus.ac.uk](mailto:support@cirrus.ac.uk) to arrange a convenient time.  

## Hardware/OS 

- 640 Compute nodes, each: 
   - 2x AMD EPYC 9825 (Zen5) 144-core, 2.2 GHz 
   - 768/1536 GB DDR5 (64 nodes high memory) 
- Interconnect: 
   - Slingshot 11 
- Storage: 
   - CephFS (login nodes, VM) – no backup 
   - VAST (login nodes, compute nodes) – no backup 
- Operating System: 
   - RHEL 9 

## Functionality 

- Access: 
   - SSH login 
   - Open OnDemand web interface 
   - VM (root access) with direct access to submit jobs via Slurm REST API 
   - (Potential direct link to [Elementary inference service](https://inference.eidf.ac.uk/) to submit jobs.) 
- Data transfer: 
   - scp/sftp/rsync/rclone  
   - Globus Online 
   - Object store (S3) direct from compute nodes (local and remote S3) 
- Scheduler: 
   - Slurm 
   - [Current QoS setup](https://docs.cirrus.ac.uk/user-guide/batch/#quality-of-service-qos) (potential for other features to be implemented if required subject to funding and effort, see below) 
- Base software 
   - HPE CPE/SUPS provided: 
      - Cray Compiler Environment (CCE) 
      - Gnu Compiler Collection (GCC) 
      - AMD Optimising Compiler Collection (AOCC) 
      - Intel OneAPI 
      - HPE Cray MPICH 
      - (OpenMPI 5, in future SUPS release) 
- EPCC provided: 
   - Apptainer 
   - Spack (integrated with CPE/SUPS) 
   - Research software: see [Cirrus documentation](https://docs.cirrus.ac.uk/)
   - (Planned for 2027: [EESSI software stack](https://www.eessi.io/) ) 

Additional information available from the [Cirrus documentation](https://docs.cirrus.ac.uk/).

## Collaboration and RSE/RIE support 

Please discuss any collaboration or specialised RSE/RIE support over the standard support included for all Cirrus users (described below) before submitting the bid ([support@cirrus.ac.uk](mailto:support@cirrus.ac.uk)) :


Standard CCE support: 
- Named contact withing Cirrus service for each CCE
- Standard query support via service desk 
- CCE-specific support if time/effort allows 

Activities funded within core Cirrus NCR RSE/RIE effort: 
- System management 
- Project/account management 
- Documentation and website 
- Service desk 
- Core research software installation and management 
- Level 2 RSE support: porting, optimisation, issue resolution 

## Training 

The Cirrus service provides training to users where appropriate. This includes self-service courses, webinars, driving test courses, hybrid and in-person training courses. Current plans include a small number of online, self-service courses introducing HPC (based on [HPC Carpentry: hpc-intro lesson](https://hpc-carpentry.github.io/hpc-intro/)), Introduction to MPI and Introduction to OpenMP.  

## Allocations

CCE allocations are decided by UKRI. Cirrus UKRI capacity: 1,227,128,832 coreh/annum (approx. 20% of ARCHER2 core-for-core) 

## Governance and Trusted Research 

Terms and Conditions of Access and Acceptable Use Policies: 
- All users will agree to these via access portals when they gain access to Cirrus: [Cirrus policies](https://www.cirrus.ac.uk/about/policies/) 
- UKRI are developing NCR Acceptable Use Policies that will compliment local policies 
