# Azure Networking Field Guide

Real-world Azure networking troubleshooting guides, failure patterns, validation steps, and automation examples.

## Overview

This repository is a practical reference for troubleshooting Azure networking issues in real environments.

It is focused on:
- common failure modes
- validation workflows
- known-good troubleshooting sequences
- concise explanations of how Azure networking components behave
- reusable automation and helper scripts over time

This is not meant to be a beginner training course or a theory-heavy Azure encyclopedia. The goal is to provide clean, usable guidance for diagnosing and resolving issues efficiently.

## Scope

Current and planned content includes:
- Private Endpoint troubleshooting
- Azure DNS and name resolution paths
- VNet peering issues
- VPN and ExpressRoute connectivity problems
- routing and asymmetric path issues
- Load Balancer behavior and failure patterns
- NSG and firewall validation
- Python and Terraform helpers for repeatable checks

## Repository Layout

/index
- entry points by symptom, service, and layer

/networking
- service-specific troubleshooting articles and runbooks

/patterns
- architectural and failure-pattern references

/tools
- command references, packet capture tips, and validation helpers

/automation
- Python, Terraform, and other reusable scripts

/templates
- reusable troubleshooting article templates

## Principles

Content in this repository should be:
- technically accurate
- concise
- operationally useful
- based on public product behavior and public documentation
- free of internal-only or customer-specific information

Each troubleshooting article should aim to answer:
1. What is the symptom?
2. What are the most likely causes?
3. How do I validate each cause?
4. How do I fix it?
5. What edge cases or misleading signals should I watch for?

## Start Here

Planned navigation:
- By Symptom
- By Service
- By Layer

Initial focus areas:
- Private Endpoint DNS resolution
- routing validation
- VNet peering failures
- hybrid name resolution
- intermittent connectivity patterns

## Intended Audience

This repository is primarily for:
- cloud engineers
- network engineers
- support engineers
- administrators troubleshooting Azure networking behavior
- technically capable learners who want practical Azure issue references

## Notes

All content in this repository is intended to be based on public-facing Azure behavior, public documentation, and original writeups. No internal-only procedures, customer-specific details, or confidential material should be published here.

## License

This repository is licensed under the Apache License 2.0. See the LICENSE file for details.
