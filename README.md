<div align="center">

# PowerTurnos — Gym Booking & Token System

**ES:** Plataforma web de gestión de turnos, clases recurrentes y créditos por tokens para gimnasios.<br />
**EN:** Full-stack gym class booking, recurring schedule, and token-credit management platform.

<p>
  <img src="https://img.shields.io/badge/Next.js_15-TypeScript-00f0ff?style=for-the-badge&logo=nextdotjs&logoColor=00f0ff&labelColor=0a0a0f" alt="Next.js 15 & TypeScript" />
  <img src="https://img.shields.io/badge/Prisma-PostgreSQL-a855f7?style=for-the-badge&logo=prisma&logoColor=a855f7&labelColor=0a0a0f" alt="Prisma & PostgreSQL" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-UI-00ff88?style=for-the-badge&logo=tailwindcss&logoColor=00ff88&labelColor=0a0a0f" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Auth-JWT_%2B_RBAC-ff6b35?style=for-the-badge&labelColor=0a0a0f" alt="JWT + RBAC" />
</p>

</div>

---

## `// overview · descripción`

- **ES:** Sistema multi-rol en producción para gimnasios que gestiona sedes, salas, plantillas horarias recurrentes, reservas de alumnos mediante tokens/créditos y auditoría completa de operaciones.
- **EN:** Production multi-role platform for gyms handling locations, rooms, recurring class templates, student bookings via token credits, and full operation auditing.

## `// key features · funcionalidades`

- **Role-Based Access (RBAC) / Roles diferenciados:**
  - **Admin:** Multi-gym & user management, token credit assignment, system stats, and full audit trail.
  - **Profesor / Professor:** Weekly schedule dashboard, recurring class templates, one-off classes, room/class-type setup, and student lists.
  - **Alumno / Student:** Book classes using tokens, view booking/attendance history, and track credit balance & transactions.
- **Traceability & Security / Trazabilidad y Seguridad:** JWT authentication, `bcryptjs` password hashing, Zod validation, and structured audit logging.

## `// tech stack`

- **Frontend:** Next.js 15 (App Router), React 18, TypeScript, Tailwind CSS
- **Backend & Data:** Next.js API Routes, Prisma ORM, PostgreSQL, `date-fns`, Zod
- **Auth:** `jsonwebtoken`, `bcryptjs`

## `// quick start · instalación`

```bash
# 1. Clone and install dependencies
git clone https://github.com/jzepol/PowerTurnos.git
cd PowerTurnos
npm install

# 2. Configure environment variables
cp env.example .env

# 3. Run database migrations & seed
npm run db:generate
npm run db:migrate
npm run db:seed

# 4. Start development server
npm run dev
```

### Scripts

```bash
npm run dev          # Development server
npm run build        # Production build
npm run start        # Start production server
npm run lint         # ESLint
npm run db:studio    # Open Prisma Studio
```

---

<div align="center">
  <sub>Built by <a href="https://jzepoldev.com">Juan Manuel López Garcias</a> · <a href="https://jzepoldev.com">jzepoldev.com</a></sub>
</div>
