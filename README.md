# Pulseway → GLPI Integration (Python)

Small integration project that connects Pulseway monitoring alerts with GLPI ITSM, creating and updating tickets automatically.

## Features

- Receives or pulls alerts from Pulseway
- Creates GLPI tickets via API (with proper category, impact and urgency)
- Updates tickets when alerts are resolved
- Can be extended with n8n workflows or additional automation

## Tech Stack

- Python (requests)
- Pulseway API
- GLPI REST API
- JSON

## Status

This repository contains a simplified version of the integration logic used in production environments.  
Real-world deployments also include authentication hardening, logging and environment-specific tweaks.
