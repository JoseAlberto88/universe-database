# 🌌 Celestial Bodies Database

This repository contains the `universe.sql` file for the **freeCodeCamp Relational Database Certification** project: **Celestial Bodies Database**.

The goal of the project is to design and build a PostgreSQL database that models galaxies, stars, planets, moons, and related attributes. After completing all tests in the freeCodeCamp virtual machine, the database is exported into this SQL dump.

---

## 📁 Contents

### `universe.sql`
A full PostgreSQL dump that includes:

- Database creation (`CREATE DATABASE universe`)
- Table definitions:
  - `galaxy`
  - `star`
  - `planet`
  - `moon`
  - `planet_type` (extra table to satisfy project requirements)
- Primary keys with auto-incrementing IDs
- Foreign key relationships:
  - stars → galaxies  
  - planets → stars  
  - moons → planets
- Constraints:
  - `UNIQUE` columns
  - `NOT NULL` fields
  - Correct data types (`VARCHAR`, `INT`, `NUMERIC`, `BOOLEAN`, `TEXT`)
- Sample data:
  - 6+ galaxies  
  - 6+ stars  
  - 12+ planets  
  - 20+ moons  
  - 3+ planet types  

This file can fully recreate the database.

---

## 🛠️ How to Restore the Database

To rebuild the database from the dump:

```bash
psql -U postgres < universe.sql
