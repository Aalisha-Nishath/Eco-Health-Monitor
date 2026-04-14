# AquaGuard - Sustainable Water Management System

## Overview

A sustainable water management platform for environmental scientists, conservation teams, and municipal water authorities. Features ecosystem health monitoring, pollution detection, and waste object classification.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)
- **Frontend**: React + Vite + Tailwind CSS + shadcn/ui + Recharts + Wouter

## Features

- **Dashboard**: Overview of ecosystem health, pollution stats, recent activity, ecosystem trends
- **Water Bodies**: Manage rivers, lakes, ponds, reservoirs, streams, wetlands with health scores
- **Ecosystem Health**: Monitor pH, dissolved oxygen, turbidity, temperature, conductivity, biodiversity
- **Pollution Tracker**: Report and track pollution incidents with severity levels
- **Waste Classification**: Classify detected objects (plastic bottles, cans, bags, tires, electronics, organic waste, chemicals)

## Database Tables

- `water_bodies` - Monitored water bodies with location, type, and health score
- `ecosystem_readings` - Environmental sensor readings with computed health scores
- `pollution_incidents` - Pollution events with severity and status tracking
- `waste_classifications` - Classified waste objects linked to incidents

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally
- `pnpm --filter @workspace/scripts run seed` — seed database with sample data

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
