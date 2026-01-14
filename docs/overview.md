# Homelab Infrastructure Overview

## Purpose
This repository documents my personal homelab environment. 
The goal is to learn, experiment, and manage enterprise-like infrastructure at home.

## Objectives
- Build a reliable home virtualization environment using Proxmox VE
- Run isolated Docker containers for testing services
- Implement network segmentation and Pi-hole ad-blocking
- Experiment with Linux servers, automation, and monitoring
- Prepare a foundation for cloud-related learning (AWS, CI/CD)

## High-Level Architecture
- Proxmox VE hypervisor running multiple VMs
- Linux server VM for hosting general-purpose services
- Docker containers for small apps and experiments
- VLAN-based network segmentation with Pi-hole for DNS and ad-blocking

## Repository Contents
- `docs/` – Documentation on Proxmox, Docker, networking, and decisions
- `diagrams/` – Architecture diagrams and network layouts
- `configs/` – Configuration files for Docker and Linux services
- `scripts/` – Helper scripts for backups, monitoring, and automation

## Current Status
- Infrastructure is operational and partially documented
- Some diagrams and scripts are in progress
- Updates will be made as I expand the homelab
