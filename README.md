# COMP3000 Computing Project 
# SealGrant DAO

Confidential research funding platform with milestone-based escrow, credentialed access, and bonded challenges.

## Structure
- `src/apps/contracts/`: Solidity contracts (Foundry)
- `src/apps/web/`: Next.js frontend (React + TypeScript)
- `Documents/`, `Research/`, `Sprints/`, `Report/`, `Data/`:  Report deliverables

## Local development

Terminal 1 (local chain):
    cd src/apps/contracts && anvil

Terminal 2 (web app):
    npm run dev:web
