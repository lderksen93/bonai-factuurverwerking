# Bonai Factuurverwerking - Gedetailleerd Ontwikkelplan

## Inhoudsopgave
1. [Architectuur Overzicht](#1-architectuur-overzicht)
2. [Database Design](#2-database-design)
3. [Backend Development](#3-backend-development)
4. [Frontend Development](#4-frontend-development)
5. [AI Integratie (OpenRouter)](#5-ai-integratie-openrouter)
6. [Document Conversie Pipeline](#6-document-conversie-pipeline)
7. [Boekhoudpakket Integraties](#7-boekhoudpakket-integraties)
8. [Import/Export Functionaliteit](#8-importexport-functionaliteit)
9. [Security & Authentication](#9-security--authentication)
10. [Monitoring & Operations](#10-monitoring--operations)

---

## 1. Architectuur Overzicht

### 1.1 Technologie Stack

```
┌─────────────────────────────────────────────────────────────────┐
│                        FRONTEND                                  │
│  React/Next.js 14 + TypeScript + TailwindCSS + Shadcn/UI        │
│  PDF Viewer: react-pdf + PDF.js                                  │
│  State Management: Zustand + TanStack Query                      │
│  Real-time: Server-Sent Events (SSE)                             │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      API GATEWAY                                 │
│  Next.js API Routes (App Router)                                 │
│  Authentication: NextAuth.js v5                                  │
│  Rate Limiting: Upstash Ratelimit                                │
│  Validation: Zod                                                 │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                       BACKEND SERVICES                           │
│  Node.js + TypeScript                                            │
│  ORM: Prisma                                                     │
│  Queue: BullMQ (Redis)                                           │
│  Document Processing: Sharp, pdf-lib, mammoth, xlsx              │
└─────────────────────────────────────────────────────────────────┘
                              │
              ┌───────────────┼───────────────┐
              ▼               ▼               ▼
┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐
│   PostgreSQL     │ │     Redis        │ │   S3/MinIO       │
│   Primary DB     │ │   Cache/Queue    │ │   File Storage   │
└──────────────────┘ └──────────────────┘ └──────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    EXTERNAL SERVICES                             │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                   OPENROUTER.AI                          │    │
│  │  ┌─────────────────┐    ┌─────────────────────────────┐ │    │
│  │  │ Relation Model  │    │ Full Processing Model       │ │    │
│  │  │ (configurabel)  │    │ (configurabel)              │ │    │
│  │  │ bijv. flash     │    │ bijv. gemini-2.5-pro        │ │    │
│  │  └─────────────────┘    └─────────────────────────────┘ │    │
│  └─────────────────────────────────────────────────────────┘    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐   │
│  │ Exact Online │  │  Twinfield   │  │    E-Boekhouden      │   │
│  │     API      │  │     API      │  │        API           │   │
│  └──────────────┘  └──────────────┘  └──────────────────────┘   │
│  ┌──────────────┐  ┌──────────────┐                             │
│  │  KvK API     │  │  ECB Rates   │                             │
│  └──────────────┘  └──────────────┘                             │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 AI Processing Flow (OpenRouter)

```
┌─────────────────────────────────────────────────────────────────┐
│                    DOCUMENT UPLOAD                               │
│  Ondersteunde formaten: PDF, JPG, JPEG, PNG, DOCX, XLSX         │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│               DOCUMENT CONVERSIE PIPELINE                        │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌──────────┐  │
│  │    PDF     │  │   Images   │  │    DOCX    │  │   XLSX   │  │
│  │  (native)  │  │ (optimize) │  │ (→ PDF)    │  │ (→ PDF)  │  │
│  └────────────┘  └────────────┘  └────────────┘  └──────────┘  │
│                              │                                   │
│                              ▼                                   │
│                    ┌──────────────────┐                         │
│                    │  Unified Format  │                         │
│                    │  (PDF/Images)    │                         │
│                    └──────────────────┘                         │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│              STAP 1: RELATIE EXTRACTIE (Snel Model)             │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │ OpenRouter API → Configurabel Model                      │    │
│  │ Default: google/gemini-flash-1.5                         │    │
│  │ Admin kan wijzigen naar: gpt-4o-mini, claude-3-haiku    │    │
│  │                                                          │    │
│  │ Simpele prompt:                                          │    │
│  │ "Extraheer de naam van de verkoper/leverancier"          │    │
│  │                                                          │    │
│  │ Output: { "seller_name": "...", "confidence": 0-100 }    │    │
│  └─────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    RELATIE MATCHING                              │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │ 1. Exacte match op naam                                  │    │
│  │ 2. Fuzzy match (Jaro-Winkler ≥ 0.85)                    │    │
│  │ 3. Match op KVK/BTW nummer (indien in response)          │    │
│  │ 4. Match op IBAN (indien in response)                    │    │
│  │                                                          │    │
│  │ Resultaat: Relatie gevonden? → Laad relatie prompt       │    │
│  │           Geen match? → Nieuwe relatie aanmaken later    │    │
│  └─────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│           STAP 2: VOLLEDIGE VERWERKING (Krachtig Model)         │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │ OpenRouter API → Configurabel Model                      │    │
│  │ Default: google/gemini-2.5-pro-preview                   │    │
│  │ Admin kan wijzigen naar: gpt-4o, claude-3.5-sonnet      │    │
│  │                                                          │    │
│  │ ┌─────────────────────────────────────────────────────┐ │    │
│  │ │         PROMPT HIËRARCHIE (Samengevoegd)            │ │    │
│  │ │                                                     │ │    │
│  │ │ [SYSTEM INSTRUCTIES - BASIS]                        │ │    │
│  │ │ {system_prompt}  ← Admin only, bevat volledige      │ │    │
│  │ │                    boekhoudlogica en JSON schema    │ │    │
│  │ │                                                     │ │    │
│  │ │ [KLANT-SPECIFIEKE INSTRUCTIES]                      │ │    │
│  │ │ Prioriteit: Voorrang op system prompt               │ │    │
│  │ │ {tenant_prompt}                                     │ │    │
│  │ │                                                     │ │    │
│  │ │ [ADMINISTRATIE-SPECIFIEKE INSTRUCTIES]              │ │    │
│  │ │ Prioriteit: Voorrang op klant prompt                │ │    │
│  │ │ {administration_prompt}                             │ │    │
│  │ │                                                     │ │    │
│  │ │ [RELATIE-SPECIFIEKE INSTRUCTIES]                    │ │    │
│  │ │ Prioriteit: HOOGSTE - Voorrang op alle andere       │ │    │
│  │ │ {relation_prompt}  ← Alleen als relatie gevonden    │ │    │
│  │ └─────────────────────────────────────────────────────┘ │    │
│  │                                                          │    │
│  │ + Variabelen substitutie:                                │    │
│  │   {{admin_name}}, {{vat_codes}}, {{ledger_accounts}}     │    │
│  │   {{payment_conditions}}, {{noBTW}}, {{journal_name}}    │    │
│  └─────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│              BOEKINGSVOORSTEL (AI JSON Output)                   │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │ {                                                        │    │
│  │   "isInvoice": true,                                     │    │
│  │   "isRightJournal": true,                                │    │
│  │   "isReadable": true,                                    │    │
│  │   "seller_information": { name, address, kvk, iban },    │    │
│  │   "buyer_information": { ... },                          │    │
│  │   "invoice_details": { date, due_date, number, ... },    │    │
│  │   "financials": {                                        │    │
│  │     "currency": "EUR",                                   │    │
│  │     "total_net_amount": { value, confidence },           │    │
│  │     "total_vat_amount": { value, confidence },           │    │
│  │     "grand_total": { value, confidence },                │    │
│  │     "suggested_ledger_account": { code, desc, conf },    │    │
│  │     "invoice_lines": [                                   │    │
│  │       { description, net_amount, vat_amount,             │    │
│  │         vat_rate, suggested_vat_code,                    │    │
│  │         suggested_ledger_account, reasoning }            │    │
│  │     ]                                                    │    │
│  │   }                                                      │    │
│  │ }                                                        │    │
│  └─────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
                              │
                    ┌─────────┴─────────┐
                    ▼                   ▼
        ┌─────────────────┐   ┌─────────────────┐
        │  Lage Confidence│   │ Hoge Confidence │
        │  → Te Controleren│   │ → Concept       │
        └─────────────────┘   └─────────────────┘
                    │                   │
                    └─────────┬─────────┘
                              ▼
                 ┌─────────────────────┐
                 │ Gebruiker Review    │
                 │ (Boekingsscherm)    │
                 └─────────────────────┘
                              │
                              ▼
                 ┌─────────────────────┐
                 │  ML Feedback Loop   │
                 │  (Correcties opslaan│
                 │   voor toekomstige  │
                 │   verwerking)       │
                 └─────────────────────┘
```

---

## 2. Database Design

### 2.1 Core Entiteiten ERD

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              MULTI-TENANT STRUCTURE                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌───────────────┐       ┌──────────────┐       ┌──────────────┐            │
│  │   Tenant      │ 1───n │    User      │ n───m │    Role      │            │
│  │  (Klant/      │───────│              │───────│              │            │
│  │   Kantoor)    │       └──────────────┘       └──────────────┘            │
│  └───────────────┘                                                          │
│         │                                                                    │
│         │ 1                                                                  │
│         │                                                                    │
│         n                                                                    │
│  ┌───────────────┐       ┌──────────────────────────────────────┐           │
│  │Administration │       │          AI CONFIGURATION            │           │
│  │(Administratie)│──────▶│  - relationExtractionModel           │           │
│  └───────────────┘       │  - fullProcessingModel               │           │
│         │                │  - customPrompt                       │           │
│         │ 1              └──────────────────────────────────────┘           │
│         │                                                                    │
│    ┌────┴────┬────────────┬────────────┬────────────┐                       │
│    n         n            n            n            n                        │
│ ┌──────┐ ┌──────┐ ┌──────────┐ ┌──────────┐ ┌──────────────┐               │
│ │Relatie│ │Ledger│ │ TaxCode  │ │PaymentC. │ │ CostCenter   │               │
│ │(+prompt)│ │Account│ │          │ │          │ │              │               │
│ └──────┘ └──────┘ └──────────┘ └──────────┘ └──────────────┘               │
│    │                                                                         │
│    │ 1                                                                       │
│    n                                                                         │
│ ┌──────────────┐                                                            │
│ │  Document    │ ←─── Conversie metadata (original type, converted)         │
│ └──────────────┘                                                            │
│    │                                                                         │
│    │ 1                                                                       │
│    n                                                                         │
│ ┌──────────────┐        ┌──────────────┐                                    │
│ │   Booking    │ 1───n  │ BookingLine  │                                    │
│ │  (Boeking)   │────────│              │                                    │
│ └──────────────┘        └──────────────┘                                    │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 2.2 AI Configuration Model (NIEUW)

```prisma
model AIConfiguration {
  id                      String   @id @default(cuid())

  // Scope - één van deze is gevuld
  globalConfig            Boolean  @default(false)  // System-wide default
  tenantId                String?  @unique
  tenant                  Tenant?  @relation(fields: [tenantId], references: [id])

  // OpenRouter Settings
  openRouterApiKey        String?  @db.Text  // Encrypted, optional override

  // Model Configuratie
  relationExtractionModel String   @default("google/gemini-flash-1.5")
  fullProcessingModel     String   @default("google/gemini-2.5-pro-preview")

  // Fallback Models (bij rate limit of errors)
  fallbackModels          Json     @default("[]")

  // Rate Limiting
  maxRequestsPerMinute    Int      @default(60)
  maxTokensPerRequest     Int      @default(100000)

  // Cost Controls
  maxCostPerDocument      Decimal? @db.Decimal(10, 4)  // In USD
  monthlyBudget           Decimal? @db.Decimal(10, 2)

  createdAt               DateTime @default(now())
  updatedAt               DateTime @updatedAt
}
```

---

## 3. Backend Development

### FASE 1: Project Setup & Core Infrastructure

#### Subtaak 1.1: Project Initialisatie
```
□ 1.1.1  Maak nieuw Next.js 14 project met TypeScript
         Command: npx create-next-app@latest bonai --typescript --tailwind --eslint --app

□ 1.1.2  Configureer ESLint + Prettier met strikte regels
         Bestanden: .eslintrc.json, .prettierrc, .editorconfig

□ 1.1.3  Setup Husky pre-commit hooks
         - Lint-staged voor code formatting
         - Type checking voor commits

□ 1.1.4  Configureer path aliases in tsconfig.json
         @/components, @/lib, @/types, @/hooks, @/services

□ 1.1.5  Setup environment variabelen structuur
         .env.local, .env.development, .env.production

         Variabelen:
         DATABASE_URL=postgresql://...
         REDIS_URL=redis://...
         OPENROUTER_API_KEY=sk-or-...
         OPENROUTER_BASE_URL=https://openrouter.ai/api/v1
         S3_BUCKET=bonai-documents
         S3_REGION=eu-west-1
         S3_ACCESS_KEY=...
         S3_SECRET_KEY=...
         NEXTAUTH_SECRET=...
         NEXTAUTH_URL=http://localhost:3000

□ 1.1.6  Setup Docker Compose voor local development
         docker-compose.yml:
         - PostgreSQL 15
         - Redis 7
         - MinIO (S3-compatible)
```

#### Subtaak 1.2: Database Setup
```
□ 1.2.1  Installeer en configureer Prisma ORM
         npm install prisma @prisma/client

□ 1.2.2  Creëer initiële Prisma schema
         prisma/schema.prisma met basis modellen

□ 1.2.3  Configureer Prisma migrations
         npx prisma migrate dev --name init

□ 1.2.4  Setup database seeding script
         prisma/seed.ts met test data

□ 1.2.5  Configureer Prisma client extensions
         - Soft delete
         - Audit logging
         - Multi-tenant scoping
```

#### Subtaak 1.3: Authentication Setup
```
□ 1.3.1  Installeer NextAuth.js v5 (Auth.js)
         npm install next-auth@beta @auth/prisma-adapter

□ 1.3.2  Configureer credential provider voor email/password
         app/api/auth/[...nextauth]/route.ts

□ 1.3.3  Implementeer password hashing met argon2
         npm install argon2
         lib/auth/password.ts

□ 1.3.4  Creëer user registration endpoint
         app/api/auth/register/route.ts

□ 1.3.5  Setup JWT token strategie met tenant context
         Voeg tenantId, role, administrationIds toe aan session

□ 1.3.6  Creëer middleware voor route protection
         middleware.ts met auth checks
```

### FASE 2: Multi-Tenant Architecture

#### Subtaak 2.1: Tenant Model & Management
```
□ 2.1.1  Definieer Tenant Prisma model
         model Tenant {
           id                    String   @id @default(cuid())
           name                  String   // Klantnaam / Kantoornaam
           slug                  String   @unique

           // Prompts
           customPrompt          String?  @db.Text  // Klant-specifieke prompt

           // Branding (optioneel)
           logoUrl               String?
           primaryColor          String?  @default("#0066CC")

           // Settings
           settings              Json     @default("{}")
           isActive              Boolean  @default(true)

           createdAt             DateTime @default(now())
           updatedAt             DateTime @updatedAt

           users                 User[]
           administrations       Administration[]
           aiConfiguration       AIConfiguration?
         }

□ 2.1.2  Creëer TenantService class
         lib/services/tenant.service.ts
         - create(), update(), delete()
         - findById(), findBySlug()
         - getUsageStats()

□ 2.1.3  Implementeer tenant context provider
         lib/context/tenant-context.tsx
         - useTenant() hook
         - TenantProvider component

□ 2.1.4  Creëer API endpoints voor tenant management
         app/api/tenants/route.ts (GET, POST)
         app/api/tenants/[id]/route.ts (GET, PUT, DELETE)

□ 2.1.5  Voeg tenant-scoped queries toe aan Prisma
         lib/prisma/extensions/tenant-scope.ts
```

#### Subtaak 2.2: User & Role Management
```
□ 2.2.1  Definieer User Prisma model met tenant relatie
         model User {
           id                    String   @id @default(cuid())
           email                 String   @unique
           passwordHash          String
           firstName             String
           lastName              String
           avatar                String?

           role                  UserRole @default(USER)
           tenantId              String
           tenant                Tenant   @relation(...)

           // Preferences
           preferences           Json     @default("{}")

           // Security
           twoFactorEnabled      Boolean  @default(false)
           twoFactorSecret       String?

           lastLoginAt           DateTime?
           isActive              Boolean  @default(true)

           createdAt             DateTime @default(now())
           updatedAt             DateTime @updatedAt

           administrationAccess  AdministrationUser[]
           documents             Document[]
           bookings              Booking[]
         }

         enum UserRole {
           SUPER_ADMIN    // Bonai platform admin - kan system prompt beheren
           TENANT_ADMIN   // Kantoor admin - kan klant prompt beheren
           ADMIN          // Administratie admin - kan admin prompts beheren
           USER           // Standaard gebruiker - kan boeken
           VIEWER         // Alleen lezen
         }

□ 2.2.2  Creëer UserService class
         lib/services/user.service.ts

□ 2.2.3  Implementeer role-based access control (RBAC)
         lib/auth/rbac.ts

         Permissions per role:
         SUPER_ADMIN: *, system_prompt:write
         TENANT_ADMIN: tenant:*, tenant_prompt:write
         ADMIN: administration:*, admin_prompt:write, relation_prompt:write
         USER: documents:*, bookings:*
         VIEWER: documents:read, bookings:read

□ 2.2.4  Creëer user invitation systeem
         lib/services/invitation.service.ts
         - Invite email versturen
         - Activation link validatie
         - Role assignment

□ 2.2.5  API endpoints voor user management
         app/api/users/route.ts
         app/api/users/[id]/route.ts
         app/api/users/invite/route.ts
```

#### Subtaak 2.3: Administration (Administratie) Model
```
□ 2.3.1  Definieer Administration Prisma model
         model Administration {
           id                    String   @id @default(cuid())
           code                  String   // Administratie code (bijv. "001")
           name                  String   // Bedrijfsnaam
           tenantId              String
           tenant                Tenant   @relation(...)

           // AI Prompt configuratie
           customPrompt          String?  @db.Text  // Admin-specifieke prompt
           promptVariables       Json     @default("{}")

           // Boekhoudpakket koppeling
           accountingSystemType  AccountingSystemType?
           accountingSystemConfig Json?   // OAuth tokens, credentials (encrypted)
           lastSyncAt            DateTime?

           // Factuur instellingen
           noBTW                 Boolean  @default(false)  // Geen BTW administratie
           sbiCode               String?   // SBI code
           sbiDescription        String?   // SBI omschrijving
           defaultJournalId      String?
           defaultCurrency       String   @default("EUR")

           // Contact
           email                 String?
           phone                 String?
           website               String?

           // Adres
           addressLine1          String?
           addressLine2          String?
           postalCode            String?
           city                  String?
           countryCode           String?  @default("NL")

           // KvK/BTW
           kvkNumber             String?
           vatNumber             String?

           isActive              Boolean  @default(true)
           createdAt             DateTime @default(now())
           updatedAt             DateTime @updatedAt

           // Relaties
           relations             Relation[]
           ledgerAccounts        LedgerAccount[]
           taxCodes              TaxCode[]
           paymentConditions     PaymentCondition[]
           costCenters           CostCenter[]
           costUnits             CostUnit[]
           journals              Journal[]
           documents             Document[]
           bookings              Booking[]
           users                 AdministrationUser[]

           @@unique([tenantId, code])
         }

         enum AccountingSystemType {
           EXACT_ONLINE
           TWINFIELD
           E_BOEKHOUDEN
           SNELSTART
           YUKI
           MANUAL
         }

□ 2.3.2  Creëer AdministrationService class
         lib/services/administration.service.ts

□ 2.3.3  Implementeer administration-user koppeling
         model AdministrationUser {
           userId           String
           administrationId String
           role             AdminRole @default(USER)

           user             User         @relation(...)
           administration   Administration @relation(...)

           createdAt        DateTime @default(now())

           @@id([userId, administrationId])
         }

         enum AdminRole {
           ADMIN
           USER
           VIEWER
         }

□ 2.3.4  API endpoints voor administration management
         app/api/administrations/route.ts
         app/api/administrations/[id]/route.ts
         app/api/administrations/[id]/sync/route.ts
         app/api/administrations/[id]/prompt/route.ts

□ 2.3.5  Implementeer administration context switching
         lib/hooks/useAdministration.ts
         lib/context/administration-context.tsx
```

### FASE 3: Master Data Models

#### Subtaak 3.1: Relatie (Crediteur/Debiteur) Model
```
□ 3.1.1  Definieer Relation Prisma model
         model Relation {
           id                      String   @id @default(cuid())
           administrationId        String
           administration          Administration @relation(...)

           // Identificatie
           code                    String   // Relatiecode in boekhoudpakket
           externalId              String?  // ID in extern systeem
           type                    RelationType

           // Stamgegevens
           name                    String
           searchName              String?  // Lowercase, geen spaties voor matching
           legalName               String?  // Juridische naam indien anders

           addressLine1            String?
           addressLine2            String?
           postalCode              String?
           city                    String?
           countryCode             String?  @default("NL")

           // Contact
           email                   String?
           phone                   String?
           website                 String?
           contactPerson           String?

           // Identificatienummers
           kvkNumber               String?
           vatNumber               String?

           // Bank
           iban                    String?
           bic                     String?

           // Defaults voor boekingen
           defaultLedgerAccountId  String?
           defaultLedgerAccount    LedgerAccount? @relation(...)
           defaultTaxCodeId        String?
           defaultTaxCode          TaxCode?       @relation(...)
           defaultPaymentConditionId String?
           defaultPaymentCondition PaymentCondition? @relation(...)
           defaultCostCenterId     String?
           defaultCostUnitId       String?

           // *** AI PROMPT - ZEER BELANGRIJK ***
           customPrompt            String?  @db.Text
           // Voorbeeld: "Deze leverancier factureert altijd materiaalkosten.
           //            Boek altijd op grootboek 4100 (Inkoop materialen).
           //            BTW is altijd 21% binnenland."

           // Metadata
           isActive                Boolean  @default(true)
           isFavorite              Boolean  @default(false)
           notes                   String?  @db.Text

           createdAt               DateTime @default(now())
           updatedAt               DateTime @updatedAt

           documents               Document[]
           bookings                Booking[]

           @@unique([administrationId, code])
           @@index([administrationId, searchName])
           @@index([administrationId, kvkNumber])
           @@index([administrationId, vatNumber])
           @@index([administrationId, iban])
         }

         enum RelationType {
           CREDITOR    // Leverancier (we betalen hen)
           DEBTOR      // Klant (zij betalen ons)
           BOTH        // Beide
         }

□ 3.1.2  Creëer RelationService class
         lib/services/relation.service.ts
         - CRUD operaties
         - findByName() met fuzzy matching
         - findByIdentifier() (KVK, BTW, IBAN)
         - syncFromAccountingSystem()
         - generateSearchName()

□ 3.1.3  Implementeer relatie matching service
         lib/services/relation-matcher.service.ts

         Matching algoritme:
         1. Exact match op searchName
         2. Jaro-Winkler similarity ≥ 0.85
         3. Match op KVK nummer
         4. Match op BTW nummer
         5. Match op IBAN

         Return: { relation: Relation | null, confidence: number, matchType: string }

□ 3.1.4  Creëer KvK integratie voor auto-complete
         lib/integrations/kvk/kvk.service.ts
         - searchByName()
         - getByKvkNumber()
         - autoFillRelationFields()

□ 3.1.5  API endpoints voor relatie management
         app/api/relations/route.ts
         app/api/relations/[id]/route.ts
         app/api/relations/[id]/prompt/route.ts
         app/api/relations/search/route.ts
         app/api/relations/match/route.ts
         app/api/relations/kvk-lookup/route.ts
```

#### Subtaak 3.2: Grootboekrekeningen (Ledger Accounts)
```
□ 3.2.1  Definieer LedgerAccount Prisma model
         model LedgerAccount {
           id                String   @id @default(cuid())
           administrationId  String
           administration    Administration @relation(...)

           code              String   // "4500"
           description       String   // "Kantoorkosten"
           externalId        String?

           type              LedgerAccountType
           category          String?  // "Winst & Verlies", "Balans"
           subcategory       String?  // "Bedrijfskosten", "Omzet"

           isActive          Boolean  @default(true)
           canBeUsedInBooking Boolean @default(true)

           // AI hulpvelden
           keywords          String[] @default([])
           aiDescription     String?  // Extra context voor AI

           // Constraints
           requiresCostCenter Boolean @default(false)
           requiresCostUnit   Boolean @default(false)

           createdAt         DateTime @default(now())
           updatedAt         DateTime @updatedAt

           relations         Relation[]
           bookingLines      BookingLine[]

           @@unique([administrationId, code])
           @@index([administrationId, type])
         }

         enum LedgerAccountType {
           ASSET           // Activa (1xxx)
           LIABILITY       // Passiva (2xxx)
           EQUITY          // Eigen vermogen (0xxx)
           REVENUE         // Omzet (8xxx)
           EXPENSE         // Kosten (4xxx)
           COST_OF_GOODS   // Inkopen (7xxx)
           FINANCIAL       // Financieel (9xxx)
         }

□ 3.2.2  Creëer LedgerAccountService class
         lib/services/ledger-account.service.ts

□ 3.2.3  Implementeer sync met boekhoudpakket
         lib/services/ledger-sync.service.ts

□ 3.2.4  API endpoints
         app/api/ledger-accounts/route.ts
         app/api/ledger-accounts/[id]/route.ts
         app/api/ledger-accounts/sync/route.ts
```

#### Subtaak 3.3: BTW Codes (Tax Codes)
```
□ 3.3.1  Definieer TaxCode Prisma model
         model TaxCode {
           id                String   @id @default(cuid())
           administrationId  String
           administration    Administration @relation(...)

           code              String   // "HOOG_INK_21"
           description       String   // "BTW hoog, inkopen 21%"
           externalId        String?

           rate              Decimal  @db.Decimal(5, 4)  // 0.2100

           type              TaxCodeType
           isReverseCharge   Boolean  @default(false)

           // Voor specifieke scenario's
           countryCode       String?  // Voor land-specifieke codes (DE, BE)
           isDefault         Boolean  @default(false)

           isActive          Boolean  @default(true)

           createdAt         DateTime @default(now())
           updatedAt         DateTime @updatedAt

           relations         Relation[]
           bookingLines      BookingLine[]

           @@unique([administrationId, code])
         }

         enum TaxCodeType {
           PURCHASE          // Binnenlandse inkoop
           PURCHASE_EU       // EU inkoop (verlegd)
           PURCHASE_NON_EU   // Buiten EU inkoop
           PURCHASE_IMPORT   // Import met voorgeschoten BTW
           SALES             // Binnenlandse verkoop
           SALES_EU          // EU verkoop
           SALES_NON_EU      // Export
           EXEMPT            // Vrijgesteld
           NONE              // Geen BTW
         }

□ 3.3.2  Creëer TaxCodeService class
         lib/services/tax-code.service.ts

□ 3.3.3  Implementeer sync met boekhoudpakket

□ 3.3.4  API endpoints
         app/api/tax-codes/route.ts
         app/api/tax-codes/[id]/route.ts
```

#### Subtaak 3.4: Betalingscondities
```
□ 3.4.1  Definieer PaymentCondition Prisma model
         model PaymentCondition {
           id                String   @id @default(cuid())
           administrationId  String
           administration    Administration @relation(...)

           code              String   // "30"
           description       String   // "Binnen 30 dagen"
           days              Int      // 30
           externalId        String?

           isDefault         Boolean  @default(false)
           isActive          Boolean  @default(true)

           @@unique([administrationId, code])
         }

□ 3.4.2  Creëer PaymentConditionService class

□ 3.4.3  API endpoints
         app/api/payment-conditions/route.ts
```

#### Subtaak 3.5: Kostenplaatsen & Kostendragers
```
□ 3.5.1  Definieer CostCenter Prisma model
         model CostCenter {
           id                String   @id @default(cuid())
           administrationId  String
           administration    Administration @relation(...)

           code              String
           description       String
           externalId        String?

           isActive          Boolean  @default(true)

           @@unique([administrationId, code])
         }

□ 3.5.2  Definieer CostUnit Prisma model (identieke structuur)

□ 3.5.3  Creëer services en API endpoints
```

#### Subtaak 3.6: Journal (Dagboek) Model
```
□ 3.6.1  Definieer Journal Prisma model
         model Journal {
           id                String   @id @default(cuid())
           administrationId  String
           administration    Administration @relation(...)

           code              String   // "INK", "VRK"
           name              String   // "Inkoopboek", "Verkoopboek"
           type              JournalType
           externalId        String?

           // Nummerreeks
           lastBookingNumber Int      @default(0)
           numberPrefix      String?  // "INK"
           numberFormat      String   @default("{PREFIX}{YEAR}{NUMBER:5}")
           // Result: INK202500001

           isDefault         Boolean  @default(false)
           isActive          Boolean  @default(true)

           bookings          Booking[]

           @@unique([administrationId, code])
         }

         enum JournalType {
           PURCHASE          // Inkoop (crediteuren)
           SALES             // Verkoop (debiteuren)
           CASH              // Kas
           BANK              // Bank
           MEMORIAL          // Memoriaal
         }

□ 3.6.2  Creëer JournalService class
         lib/services/journal.service.ts
         - generateBookingNumber()

□ 3.6.3  API endpoints
         app/api/journals/route.ts
```

### FASE 4: Document Management

#### Subtaak 4.1: Document Model & Storage
```
□ 4.1.1  Definieer Document Prisma model
         model Document {
           id                    String   @id @default(cuid())
           administrationId      String
           administration        Administration @relation(...)

           // Origineel bestand
           originalFileName      String   // "factuur.pdf"
           originalMimeType      String   // "application/pdf"
           originalFileSize      Int      // bytes
           originalStorageKey    String   // S3 key

           // Geconverteerd bestand (voor AI processing)
           convertedStorageKey   String?  // S3 key van PDF/image versie
           convertedMimeType     String?
           conversionStatus      ConversionStatus @default(PENDING)
           conversionError       String?

           // Thumbnails
           thumbnailStorageKey   String?  // Eerste pagina thumbnail
           pageCount             Int?

           // Status
           status                DocumentStatus @default(UPLOADED)

           // AI Verwerking
           aiJobId               String?  // BullMQ job ID
           aiStartedAt           DateTime?
           aiCompletedAt         DateTime?
           aiResult              Json?    // Raw AI output
           aiConfidence          Float?   // Overall confidence 0-100
           aiModelUsed           String?  // "google/gemini-2.5-pro"
           aiCost                Decimal? @db.Decimal(10, 6)  // USD

           // Geëxtraheerde relatie
           extractedRelationName String?
           relationId            String?
           relation              Relation? @relation(...)
           relationMatchConfidence Float?

           // Bron
           source                DocumentSource @default(UPLOAD)
           sourceReference       String?  // Email ID, etc.

           // Split/Merge
           parentDocumentId      String?
           parentDocument        Document? @relation("DocumentSplit", ...)
           childDocuments        Document[] @relation("DocumentSplit")
           pageRange             String?  // "1-3" bij split

           // Metadata
           uploadedById          String
           uploadedBy            User     @relation(...)

           createdAt             DateTime @default(now())
           updatedAt             DateTime @updatedAt

           booking               Booking?
         }

         enum DocumentStatus {
           UPLOADED              // Net geupload
           CONVERTING            // Bezig met conversie
           CONVERSION_ERROR      // Conversie mislukt
           QUEUED                // Wacht op AI verwerking
           PROCESSING            // AI verwerkt
           PROCESSED             // AI klaar
           PROCESSING_ERROR      // AI fout
           TO_REVIEW             // Handmatige controle nodig (lage confidence)
           CONCEPT               // Concept boeking gemaakt
           IN_PROGRESS           // Gebruiker werkt eraan
           PENDING_AUTH          // Wacht op autorisatie
           AUTHORIZED            // Geautoriseerd
           REJECTED              // Afgekeurd
           TO_EXPORT             // Klaar voor export
           EXPORTED              // Geëxporteerd naar boekhoudpakket
           ARCHIVED              // In archief
           SPAM                  // Spam
           DELETED               // Verwijderd (soft delete)
         }

         enum ConversionStatus {
           PENDING
           PROCESSING
           COMPLETED
           FAILED
           NOT_NEEDED           // Al PDF of image
         }

         enum DocumentSource {
           UPLOAD                // Handmatig upload via UI
           EMAIL                 // Email inbox
           PEPPOL                // Peppol netwerk
           SCAN                  // Scanner
           IMPORT                // Geïmporteerd (migratie)
           API                   // Via public API
         }

□ 4.1.2  Setup S3/MinIO storage service
         lib/services/storage/storage.service.ts
         - uploadFile(buffer, key, contentType)
         - downloadFile(key)
         - getSignedUrl(key, expiresIn)
         - deleteFile(key)
         - copyFile(sourceKey, destKey)

□ 4.1.3  Implementeer file upload API
         app/api/documents/upload/route.ts
         - Multipart form handling
         - File type validation
         - Max size: 50MB
         - Ondersteund: PDF, JPG, JPEG, PNG, DOCX, XLSX

□ 4.1.4  API endpoints voor document management
         app/api/documents/route.ts (GET list)
         app/api/documents/[id]/route.ts
         app/api/documents/[id]/download/route.ts
         app/api/documents/[id]/thumbnail/route.ts
```

#### Subtaak 4.2: Document Inbox Management
```
□ 4.2.1  Creëer DocumentInboxService
         lib/services/document-inbox.service.ts
         - getInbox(filters, pagination)
         - moveToFolder(documentIds, folder)
         - markAsSpam(documentIds)
         - bulkDelete(documentIds)
         - bulkProcess(documentIds)

□ 4.2.2  Implementeer inbox folders/views
         Folders met filters:
         - Postvak IN: status IN (UPLOADED, CONVERTING, QUEUED)
         - Wacht op inlezen: status = QUEUED
         - Bezig: status = PROCESSING
         - Fout: status IN (CONVERSION_ERROR, PROCESSING_ERROR)
         - Spam: status = SPAM
         - Prullenbak: status = DELETED

□ 4.2.3  API endpoints voor inbox
         app/api/inbox/route.ts
         app/api/inbox/counts/route.ts
         app/api/inbox/process/route.ts
         app/api/inbox/bulk/route.ts
```

#### Subtaak 4.3: Document Split & Merge
```
□ 4.3.1  Implementeer PDF service
         lib/services/pdf/pdf.service.ts
         npm install pdf-lib sharp

         - extractPages(pdfBuffer, pageRange)
         - mergeDocuments(pdfBuffers[])
         - getPageCount(pdfBuffer)
         - generateThumbnail(pdfBuffer, page)
         - extractText(pdfBuffer)  // Voor search

□ 4.3.2  Creëer split service
         lib/services/document-split.service.ts
         - splitAtPage(documentId, pageNumber)
         - suggestSplitPoints(documentId)  // AI-based

□ 4.3.3  Creëer merge service
         lib/services/document-merge.service.ts
         - mergeDocuments(documentIds[])
         - reorderPages(documentId, newOrder[])

□ 4.3.4  API endpoints
         app/api/documents/[id]/split/route.ts
         app/api/documents/[id]/pages/route.ts
         app/api/documents/merge/route.ts
```

### FASE 5: Booking (Boeking) Management

#### Subtaak 5.1: Booking Model
```
□ 5.1.1  Definieer Booking Prisma model
         model Booking {
           id                    String   @id @default(cuid())
           administrationId      String
           administration        Administration @relation(...)
           documentId            String   @unique
           document              Document @relation(...)

           status                BookingStatus @default(CONCEPT)

           // Relatie
           relationId            String?
           relation              Relation? @relation(...)

           // Header
           journalId             String?
           journal               Journal? @relation(...)
           bookingNumber         String?  // Gegenereerd boekstuknummer

           invoiceDate           DateTime?
           dueDate               DateTime?
           invoiceNumber         String?
           description           String?

           // Bedragen (in EUR)
           currency              String   @default("EUR")
           originalCurrency      String?  // Als anders dan EUR
           exchangeRate          Decimal? @db.Decimal(12, 6)

           totalNetAmount        Decimal  @db.Decimal(12, 2)
           totalVatAmount        Decimal  @db.Decimal(12, 2)
           grandTotal            Decimal  @db.Decimal(12, 2)

           // Verschil check
           calculatedTotal       Decimal? @db.Decimal(12, 2)
           difference            Decimal? @db.Decimal(12, 2)

           paymentConditionId    String?
           paymentCondition      PaymentCondition? @relation(...)

           // AI Data
           aiSuggestions         Json?    // Volledige AI output
           aiConfidence          Float?

           // User corrections (voor ML feedback)
           userCorrections       Json?    // Wat gebruiker heeft aangepast

           // Audit
           createdById           String
           createdBy             User     @relation("BookingCreatedBy", ...)
           lastModifiedById      String?
           lastModifiedBy        User?    @relation("BookingModifiedBy", ...)

           submittedAt           DateTime?
           exportedAt            DateTime?
           exportReference       String?  // ID in boekhoudpakket

           createdAt             DateTime @default(now())
           updatedAt             DateTime @updatedAt

           lines                 BookingLine[]
           authorizations        BookingAuthorization[]
         }

         enum BookingStatus {
           CONCEPT               // Nieuw AI voorstel
           TO_REVIEW             // Lage confidence, check nodig
           IN_PROGRESS           // Gebruiker is bezig
           PENDING_AUTH          // Wacht op autorisatie
           AUTHORIZED            // Geautoriseerd
           REJECTED              // Afgekeurd door autorisator
           TO_EXPORT             // Klaar voor export
           EXPORTING             // Bezig met exporteren
           EXPORTED              // Succesvol geëxporteerd
           EXPORT_ERROR          // Export mislukt
         }

□ 5.1.2  Definieer BookingLine Prisma model
         model BookingLine {
           id                    String   @id @default(cuid())
           bookingId             String
           booking               Booking  @relation(...)

           lineNumber            Int      // Volgorde
           description           String?

           // Bedragen
           netAmount             Decimal  @db.Decimal(12, 2)
           vatAmount             Decimal  @db.Decimal(12, 2)
           grossAmount           Decimal  @db.Decimal(12, 2)

           // BTW
           taxCodeId             String?
           taxCode               TaxCode? @relation(...)
           vatRate               Decimal  @db.Decimal(5, 4)
           isReversedChargeVAT   Boolean  @default(false)

           // Grootboek
           ledgerAccountId       String?
           ledgerAccount         LedgerAccount? @relation(...)

           // Optioneel
           costCenterId          String?
           costCenter            CostCenter? @relation(...)
           costUnitId            String?
           costUnit              CostUnit? @relation(...)

           // Transitoria (accruals)
           isAccrual             Boolean  @default(false)
           accrualFromDate       DateTime?
           accrualTillDate       DateTime?

           // AI data
           aiReasoning           String?  @db.Text
           aiConfidence          Float?
           aiSuggestedAccount    String?  // Origineel AI voorstel
           aiSuggestedTaxCode    String?
           wasModified           Boolean  @default(false)

           @@index([bookingId, lineNumber])
         }
```

#### Subtaak 5.2: Booking Service
```
□ 5.2.1  Creëer BookingService class
         lib/services/booking.service.ts
         - createFromAIResult(documentId, aiResult)
         - update(bookingId, data)
         - validateTotals(booking)
         - calculateDifference(booking)
         - submit(bookingId)
         - reject(bookingId, reason)

□ 5.2.2  Implementeer booking validatie
         lib/services/booking-validator.service.ts

         Validatie regels:
         - Totaal check: sum(lines.grossAmount) === grandTotal (±0.02)
         - BTW check: sum(lines.vatAmount) === totalVatAmount (±0.02)
         - Alle regels hebben ledgerAccount
         - Alle regels hebben taxCode
         - Relatie is ingevuld
         - Factuurnummer is ingevuld
         - Datum is ingevuld

□ 5.2.3  Implementeer booking nummer generatie
         lib/services/booking-number.service.ts
         - generateNumber(journalId)
         - parseFormat(format, vars)

□ 5.2.4  API endpoints
         app/api/bookings/route.ts
         app/api/bookings/[id]/route.ts
         app/api/bookings/[id]/validate/route.ts
         app/api/bookings/[id]/submit/route.ts
         app/api/bookings/[id]/reject/route.ts
```

#### Subtaak 5.3: Authorization Flow
```
□ 5.3.1  Definieer BookingAuthorization model
         model BookingAuthorization {
           id            String   @id @default(cuid())
           bookingId     String
           booking       Booking  @relation(...)

           requestedById String
           requestedBy   User     @relation("AuthRequestedBy", ...)

           authorizedById String?
           authorizedBy  User?    @relation("AuthorizedBy", ...)

           status        AuthorizationStatus @default(PENDING)
           comment       String?

           requestedAt   DateTime @default(now())
           respondedAt   DateTime?
         }

         enum AuthorizationStatus {
           PENDING
           APPROVED
           REJECTED
         }

□ 5.3.2  Creëer AuthorizationService
         lib/services/authorization.service.ts
         - requestAuthorization(bookingId, authorizerId)
         - approve(authId, comment?)
         - reject(authId, comment)
         - getQueue(userId)

□ 5.3.3  Implementeer autorisatie regels
         lib/services/authorization-rules.service.ts

         Configureerbaar per administratie:
         - Drempelbedrag (bijv. > €1000)
         - Specifieke grootboekrekeningen
         - Specifieke relaties
         - Altijd autorisatie vereist

□ 5.3.4  Email notificaties
         lib/services/notification.service.ts
         - sendAuthorizationRequest()
         - sendAuthorizationApproved()
         - sendAuthorizationRejected()

□ 5.3.5  API endpoints
         app/api/authorizations/route.ts
         app/api/authorizations/[id]/approve/route.ts
         app/api/authorizations/[id]/reject/route.ts
```

---

## 4. Frontend Development

### FASE 6: Core UI Components

#### Subtaak 6.1: Layout & Navigation
```
□ 6.1.1  Installeer UI dependencies
         npm install @radix-ui/react-* class-variance-authority clsx tailwind-merge
         npm install lucide-react
         npx shadcn-ui@latest init

□ 6.1.2  Creëer basis layout component
         components/layout/main-layout.tsx
         - Header met navigatie
         - Main content area
         - Footer

□ 6.1.3  Implementeer top navigation bar
         components/layout/navbar.tsx

         Layout:
         ┌────────────────────────────────────────────────────────────┐
         │ [Logo]  Dashboard  Inbox  Boekingen  Autorisatie  Archief │
         │                                    [Beheer ▼]             │
         │                          [🔍 Zoek...]  [Admin ▼]  [👤 ▼]  │
         └────────────────────────────────────────────────────────────┘

□ 6.1.4  Creëer administratie-kiezer component
         components/administration-selector.tsx
         - Dropdown met zoekfunctie
         - Toon recente administraties
         - Toon favorieten

□ 6.1.5  Implementeer global search (CMD+K)
         components/global-search.tsx
         npm install cmdk
         - Zoek in documenten, boekingen, relaties
         - Keyboard navigatie
         - Recent searches
```

#### Subtaak 6.2: Common UI Components
```
□ 6.2.1  Setup Shadcn/UI components
         npx shadcn-ui@latest add button card dialog dropdown-menu
         npx shadcn-ui@latest add input label select table tabs
         npx shadcn-ui@latest add toast popover command badge
         npx shadcn-ui@latest add form sheet separator skeleton

□ 6.2.2  Creëer data table component
         components/ui/data-table.tsx
         npm install @tanstack/react-table
         - Sorting, Filtering, Pagination
         - Row selection
         - Column visibility
         - Resizable columns

□ 6.2.3  Creëer form components
         components/ui/form-field.tsx
         components/ui/autocomplete.tsx
         components/ui/date-picker.tsx
         components/ui/currency-input.tsx
         components/ui/percentage-input.tsx

□ 6.2.4  Creëer status badge component
         components/ui/status-badge.tsx
         - Document status met kleuren
         - Booking status met kleuren

□ 6.2.5  Creëer KPI tile component
         components/ui/kpi-tile.tsx
         - Gekleurde achtergrond
         - Icon
         - Teller
         - Trend indicator
         - Clickable
```

### FASE 7: Dashboard Page

#### Subtaak 7.1: Dashboard Implementation
```
□ 7.1.1  Creëer dashboard page
         app/(dashboard)/page.tsx

□ 7.1.2  Implementeer KPI tegels
         components/dashboard/kpi-section.tsx

         ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
         │ 📥 IN TE     │ │ 📋 BOEKINGS- │ │ ✅ TE        │ │ 📤 TE        │
         │    LEZEN     │ │   VOORSTELLEN│ │  AUTORISEREN │ │  EXPORTEREN  │
         │              │ │              │ │              │ │              │
         │     23       │ │     156      │ │     12       │ │     45       │
         │   (Groen)    │ │   (Groen)    │ │   (Oranje)   │ │   (Grijs)    │
         └──────────────┘ └──────────────┘ └──────────────┘ └──────────────┘

□ 7.1.3  Creëer KPI data fetching
         hooks/useDashboardKPIs.ts
         - TanStack Query met polling (30s)
         - Optimistic updates

□ 7.1.4  Implementeer administratie overzicht tabel
         components/dashboard/administration-overview.tsx

         Kolommen:
         | Code | Naam           | Inbox | Fouten | Boekingen | Te controleren |
         |------|----------------|-------|--------|-----------|----------------|
         | 001  | Bakkerij Jan   | 5     | 0      | 12        | 3              |
         | 002  | Garage Peters  | 2     | 1      | 8         | 0              |

□ 7.1.5  API endpoint voor dashboard data
         app/api/dashboard/route.ts
         app/api/dashboard/kpis/route.ts
```

### FASE 8: Inbox Page

#### Subtaak 8.1: Inbox Layout
```
□ 8.1.1  Creëer inbox page
         app/(dashboard)/inbox/page.tsx

□ 8.1.2  Implementeer inbox sidebar
         components/inbox/inbox-sidebar.tsx

         Folders:
         📥 Postvak IN        (23)
         ⏳ Wacht op inlezen  (5)
         ❌ Fout bij inlezen  (2)
         📁 Archief
         🗑️ Spam
         🗑️ Prullenbak

         ───────────────────
         Kanalen:
         📧 E-mail           (10)
         📱 App              (8)
         🔗 Peppol           (5)

□ 8.1.3  Creëer inbox list view
         components/inbox/inbox-list.tsx

         | ☐ | 📎 | Datum      | Afzender      | Onderwerp    | Grootte |
         |---|----|-----------:|---------------|--------------|---------|
         | ☐ | 📄 | 28-01-2026 | Stiho BV      | Factuur      | 2 pag   |
         | ☐ | 🖼️ | 28-01-2026 | -             | foto.jpg     | 1.2 MB  |
```

#### Subtaak 8.2: Document Upload
```
□ 8.2.1  Implementeer drag & drop upload
         components/inbox/upload-dropzone.tsx
         npm install react-dropzone

         - Drag & drop zone
         - Meerdere bestanden tegelijk
         - Progress per bestand
         - Preview thumbnails

□ 8.2.2  Creëer upload button
         components/inbox/upload-button.tsx
         - Accept: .pdf,.jpg,.jpeg,.png,.docx,.xlsx

□ 8.2.3  Implementeer upload hook
         hooks/useFileUpload.ts
         - Upload queue
         - Concurrent uploads (max 3)
         - Retry logic
         - Progress tracking
```

#### Subtaak 8.3: Split & Merge
```
□ 8.3.1  Creëer document storyboard
         components/inbox/document-storyboard.tsx

         Toont alle pagina's als thumbnails:
         ┌─────┐  ┌─────┐  ┌─────┐  ┌─────┐
         │  1  │✂️│  2  │➕│  3  │✂️│  4  │
         └─────┘  └─────┘  └─────┘  └─────┘

         ✂️ = Klik om te splitsen
         ➕ = Klik om samen te voegen

□ 8.3.2  Implementeer split/merge controls
         components/inbox/split-merge-controls.tsx
         - AI suggested split points (highlighted)
         - Manual split/merge

□ 8.3.3  API integratie
         hooks/useDocumentSplit.ts
         hooks/useDocumentMerge.ts
```

#### Subtaak 8.4: Inbox Actions
```
□ 8.4.1  Implementeer actie balk
         components/inbox/inbox-actions.tsx

         [📥 Inlezen] [🗑️ Verwijderen] [✂️ Splitsen/Samenvoegen]

         - Bulk selectie
         - Keyboard shortcuts

□ 8.4.2  Creëer process documents flow
         hooks/useProcessDocuments.ts
         - Start AI processing
         - Track progress via SSE
         - Handle errors
```

### FASE 9: Bookings Page (Core Processor)

#### Subtaak 9.1: Split-Screen Layout
```
□ 9.1.1  Creëer bookings page
         app/(dashboard)/bookings/page.tsx

□ 9.1.2  Implementeer resizable split pane
         components/bookings/split-pane.tsx
         npm install react-resizable-panels

         ┌─────────────────────────────┬─────────────────────────────┐
         │                             │                             │
         │      BOOKING FORM           │       PDF VIEWER            │
         │      (40-60%)               │       (40-60%)              │
         │                             │                             │
         │                             │                             │
         └─────────────────────────────┴─────────────────────────────┘

         - Draggable divider
         - Collapse buttons
         - Remember preference

□ 9.1.3  Creëer bookings sidebar
         components/bookings/bookings-sidebar.tsx

         Filter tabs:
         [Te controleren (12)] [Concepten (45)] [In behandeling (3)]

         Document list met mini preview
```

#### Subtaak 9.2: PDF Viewer
```
□ 9.2.1  Installeer PDF viewer
         npm install react-pdf pdfjs-dist

□ 9.2.2  Creëer PDF viewer component
         components/bookings/pdf-viewer.tsx
         - Page navigation
         - Zoom (fit width, fit page, custom)
         - Rotate
         - Download

□ 9.2.3  Implementeer click-to-copy
         components/bookings/pdf-text-layer.tsx

         Klik op tekst in PDF → kopieert naar actief veld
         - Text selectie highlighting
         - Cursor change on hover

□ 9.2.4  Creëer PDF search
         components/bookings/pdf-search.tsx
         - Search in document
         - Highlight matches
         - Navigate matches
```

#### Subtaak 9.3: Totaal Check Header
```
□ 9.3.1  Implementeer totaal check balk
         components/bookings/totals-bar.tsx

         ┌────────────────────────────────────────────────────────────┐
         │ Excl. BTW: €1.234,56  │  BTW: €259,26  │  Incl: €1.493,82 │
         │                       │                │                   │
         │ Verschil: €0,00 ✅    │  (of: -€5,00 ❌)                   │
         └────────────────────────────────────────────────────────────┘

□ 9.3.2  Real-time berekening
         hooks/useBookingTotals.ts
         - Sum regels
         - BTW berekening
         - Verschil detectie
         - Highlighting bij verschil
```

#### Subtaak 9.4: Booking Form
```
□ 9.4.1  Creëer booking form container
         components/bookings/booking-form.tsx
         npm install react-hook-form @hookform/resolvers zod
         - Form state management
         - Validation
         - Auto-save (debounced)

□ 9.4.2  Implementeer header velden
         components/bookings/header-fields.tsx

         Velden:
         - Administratie (read-only)
         - Dagboek (dropdown)
         - Relatie (autocomplete + "+" button)
         - Factuurnummer
         - Factuurdatum (datepicker)
         - Vervaldatum (datepicker, auto-berekend)
         - Betalingsconditie (dropdown)
         - Omschrijving
         - Valuta

□ 9.4.3  Implementeer relatie autocomplete
         components/bookings/relation-field.tsx
         - Search terwijl je typt
         - Toon KVK/BTW in dropdown
         - "+" voor nieuwe relatie
         - Recent used relations

□ 9.4.4  Implementeer invoice lines
         components/bookings/invoice-lines.tsx
         npm install @dnd-kit/core @dnd-kit/sortable

         Per regel:
         | Grootboek ▼ | Omschrijving | Bedrag | BTW ▼ | BTW bedrag | [×] |

         - Add/remove regels
         - Drag & drop reorder
         - Auto BTW berekening

□ 9.4.5  Implementeer AI suggestions
         components/bookings/ai-suggestions.tsx
         - Confidence indicator per veld
         - Click to accept suggestion
         - Highlight gewijzigde velden
```

#### Subtaak 9.5: Booking Actions
```
□ 9.5.1  Implementeer actie knoppen
         components/bookings/booking-actions.tsx

         [Opslaan] [Opslaan & Goedkeuren ✓] [Afwijzen ✗] [◀ Vorige] [Volgende ▶]

         - "Opslaan & Goedkeuren" disabled als verschil ≠ 0

□ 9.5.2  Implementeer submit flow
         hooks/useBookingSubmit.ts
         - Validatie
         - API call
         - Navigate naar volgende

□ 9.5.3  Implementeer keyboard shortcuts
         hooks/useBookingShortcuts.ts
         - Ctrl+S: Opslaan
         - Ctrl+Enter: Opslaan & Goedkeuren
         - Ctrl+→: Volgende
         - Ctrl+←: Vorige
```

### FASE 10: Relation Management

#### Subtaak 10.1: Relation Modal
```
□ 10.1.1 Creëer relatie modal
         components/relations/relation-modal.tsx

         Tabs:
         [Stamgegevens] [Instellingen] [AI Prompt]

□ 10.1.2 Implementeer Tab 1: Stamgegevens
         components/relations/relation-master-data.tsx

         - Naam, Code
         - KvK zoek (auto-fill)
         - Adres velden
         - Contact velden
         - Bank velden

□ 10.1.3 Implementeer Tab 2: Instellingen
         components/relations/relation-settings.tsx

         - Default grootboek
         - Default BTW code
         - Default betalingsconditie

□ 10.1.4 Implementeer Tab 3: AI Prompt (CRUCIAAL)
         components/relations/relation-prompt-tab.tsx

         ┌──────────────────────────────────────────────────────────┐
         │ AI Instructies voor deze relatie:                        │
         │ ┌──────────────────────────────────────────────────────┐ │
         │ │ Deze leverancier factureert altijd elektra kosten.   │ │
         │ │ Boek op grootboek 4310 (Energie).                    │ │
         │ │ BTW is altijd 21% binnenland.                        │ │
         │ └──────────────────────────────────────────────────────┘ │
         │                                                          │
         │ Beschikbare variabelen: [?]                              │
         │ {{relation_name}} {{admin_name}} ...                     │
         │                                                          │
         │ [Preview volledige prompt]                               │
         └──────────────────────────────────────────────────────────┘
```

### FASE 11: Prompt Management System

#### Subtaak 11.1: System Prompt (Admin Only)
```
□ 11.1.1 Creëer system prompt pagina
         app/(admin)/settings/system-prompt/page.tsx
         ALLEEN voor SUPER_ADMIN

□ 11.1.2 Implementeer system prompt editor
         components/admin/system-prompt-editor.tsx
         npm install @monaco-editor/react

         - Monaco editor
         - Syntax highlighting
         - Variable autocomplete
         - Version history
         - Test functie

□ 11.1.3 Definieer systeem variabelen
         lib/prompts/system-variables.ts

         Verplichte variabelen:
         {{admin_name}}           - Naam administratie
         {{vat_codes}}            - BTW codes JSON array
         {{ledger_accounts}}      - Grootboekrekeningen JSON array
         {{payment_conditions}}   - Betalingscondities JSON array
         {{noBTW}}               - "true" of "false"
         {{sbi_description}}      - SBI omschrijving
         {{journal_name}}         - Dagboek naam
```

#### Subtaak 11.2: Tenant & Admin Prompts
```
□ 11.2.1 Tenant prompt editor
         app/(dashboard)/settings/tenant-prompt/page.tsx
         Voor TENANT_ADMIN

         Uitleg:
         "Deze prompt wordt toegevoegd aan de system prompt.
          Bij conflicten heeft deze prompt voorrang."

□ 11.2.2 Administration prompt editor
         app/(dashboard)/administrations/[id]/settings/prompt/page.tsx
         Voor ADMIN

         Uitleg:
         "Deze prompt heeft voorrang op klant en system prompts."

□ 11.2.3 Prompt preview component
         components/prompts/prompt-preview.tsx

         Toont de volledige gecombineerde prompt met highlighting
         per sectie (system, tenant, admin, relatie)
```

#### Subtaak 11.3: Prompt Composition Engine
```
□ 11.3.1 Creëer prompt composer service
         lib/services/prompt-composer.service.ts

         async composePrompt(params: {
           administrationId: string
           relationId?: string
         }): Promise<string>

         Output format:
         """
         [SYSTEM INSTRUCTIES - BASIS]
         {system_prompt}

         [KLANT-SPECIFIEKE INSTRUCTIES]
         Prioriteit: Deze instructies hebben voorrang op de basis instructies
                    bij tegenstrijdigheid.
         {tenant_prompt}

         [ADMINISTRATIE-SPECIFIEKE INSTRUCTIES]
         Prioriteit: Deze instructies hebben voorrang op klant-instructies
                    bij tegenstrijdigheid.
         {administration_prompt}

         [RELATIE-SPECIFIEKE INSTRUCTIES]
         Prioriteit: HOOGSTE - Deze instructies hebben absolute voorrang
                    bij tegenstrijdigheid.
         {relation_prompt}
         """

□ 11.3.2 Implementeer variabelen substitutie
         lib/services/prompt-variables.service.ts
         - Parse {{variable}} syntax
         - Replace met actual waarden
         - Warning bij ontbrekende variabelen

□ 11.3.3 Unit tests
         tests/services/prompt-composer.test.ts
```

### FASE 12: Authorization & Archive Pages

#### Subtaak 12.1: Authorization Page
```
□ 12.1.1 Creëer autorisatie pagina
         app/(dashboard)/authorizations/page.tsx

□ 12.1.2 Implementeer queue lijst
         components/authorizations/auth-queue.tsx

         | Datum | Relatie | Bedrag | Aanvrager | [Bekijk] [✓] [✗] |

□ 12.1.3 Implementeer detail view
         components/authorizations/auth-detail.tsx
         - Booking preview
         - PDF viewer
         - Approve/Reject met comment

□ 12.1.4 Bulk autorisatie
         - Multi-select
         - Bulk approve/reject
```

#### Subtaak 12.2: Archive Page
```
□ 12.2.1 Creëer archief pagina
         app/(dashboard)/archive/page.tsx

□ 12.2.2 Implementeer zoek/filter
         components/archive/archive-filters.tsx
         - Datum range
         - Relatie
         - Bedrag range
         - Factuurnummer
         - Full-text search

□ 12.2.3 Implementeer lijst
         components/archive/archive-list.tsx
         - Paginated
         - Sorteerbaar
         - Quick view

□ 12.2.4 Detail view
         components/archive/archive-detail.tsx
         - Booking info
         - PDF viewer
         - Audit trail
         - Download
```

### FASE 13: Administration (Beheer) Pages

#### Subtaak 13.1: Master Data Management
```
□ 13.1.1 Beheer menu
         components/layout/admin-menu.tsx

         Beheer ▼
         ├── Grootboekrekeningen
         ├── BTW-codes
         ├── Kostenplaatsen
         ├── Kostendragers
         ├── Betalingscondities
         ├── Dagboeken
         ├── Relaties
         └── Instellingen

□ 13.1.2 CRUD pagina's voor master data
         app/(dashboard)/admin/ledger-accounts/page.tsx
         app/(dashboard)/admin/tax-codes/page.tsx
         app/(dashboard)/admin/cost-centers/page.tsx
         app/(dashboard)/admin/payment-conditions/page.tsx
         app/(dashboard)/admin/journals/page.tsx
         app/(dashboard)/admin/relations/page.tsx

         Elk met:
         - Data table
         - Add/Edit modal
         - Delete confirmation
         - Sync met boekhoudpakket
         - Import/Export CSV
```

---

## 5. AI Integratie (OpenRouter)

### FASE 14: OpenRouter Service

#### Subtaak 14.1: OpenRouter Client Setup
```
□ 14.1.1 Creëer OpenRouter client
         lib/services/ai/openrouter-client.ts

         class OpenRouterClient {
           private apiKey: string
           private baseUrl = 'https://openrouter.ai/api/v1'

           async chat(params: {
             model: string
             messages: Message[]
             images?: string[]  // base64 encoded
             maxTokens?: number
             temperature?: number
           }): Promise<ChatResponse>

           async getModelInfo(modelId: string): Promise<ModelInfo>
           async listModels(): Promise<Model[]>
         }

□ 14.1.2 Implementeer error handling
         lib/services/ai/openrouter-errors.ts
         - Rate limit handling (429)
         - Model unavailable (503)
         - Invalid response
         - Timeout handling

□ 14.1.3 Implementeer retry logic
         lib/services/ai/retry.ts
         - Exponential backoff
         - Fallback naar andere modellen
         - Max retries configureerbaar

□ 14.1.4 Implementeer cost tracking
         lib/services/ai/cost-tracker.ts
         - Track tokens per request
         - Calculate cost per model
         - Store in database
         - Budget alerts
```

#### Subtaak 14.2: AI Configuration Management
```
□ 14.2.1 Creëer AI config service
         lib/services/ai/ai-config.service.ts

         async getConfig(tenantId?: string): Promise<AIConfiguration>
         async updateConfig(tenantId: string, config: Partial<AIConfiguration>)

         Hierarchy:
         1. Tenant-specific config (indien aanwezig)
         2. Global config (fallback)

□ 14.2.2 Creëer AI settings pagina
         app/(admin)/settings/ai/page.tsx (SUPER_ADMIN)
         app/(dashboard)/settings/ai/page.tsx (TENANT_ADMIN)

         ┌──────────────────────────────────────────────────────────┐
         │ AI Model Configuratie                                    │
         │                                                          │
         │ Relatie Extractie Model:                                 │
         │ [google/gemini-flash-1.5           ▼]                    │
         │ Snel en goedkoop voor simpele extractie                  │
         │                                                          │
         │ Volledige Verwerking Model:                              │
         │ [google/gemini-2.5-pro-preview     ▼]                    │
         │ Krachtig model voor complexe factuurverwerking           │
         │                                                          │
         │ ─────────────────────────────────────────────────────    │
         │ Beschikbare modellen:                                    │
         │ • google/gemini-2.5-pro-preview (vision, beste kwaliteit)│
         │ • google/gemini-flash-1.5 (vision, snel & goedkoop)      │
         │ • anthropic/claude-3.5-sonnet (vision, zeer accuraat)    │
         │ • openai/gpt-4o (vision, all-round)                      │
         │ • openai/gpt-4o-mini (vision, budget optie)              │
         │                                                          │
         │ [Opslaan]                                                 │
         └──────────────────────────────────────────────────────────┘

□ 14.2.3 Model info component
         components/ai/model-selector.tsx
         - Dropdown met model opties
         - Toon pricing per model
         - Toon capabilities (vision, context length)
```

#### Subtaak 14.3: Relation Extraction (Step 1)
```
□ 14.3.1 Creëer relation extractor service
         lib/services/ai/relation-extractor.service.ts

         async extractRelation(params: {
           documentBuffer: Buffer
           mimeType: string
           modelId?: string  // Override, anders config
         }): Promise<{
           sellerName: string | null
           confidence: number
           kvkNumber?: string
           vatNumber?: string
           iban?: string
         }>

□ 14.3.2 Definieer extraction prompt
         lib/prompts/relation-extraction-prompt.ts

         """
         Analyseer dit document en extraheer de informatie van de VERKOPER/LEVERANCIER.

         Geef ALLEEN de volgende JSON terug, zonder andere tekst:
         {
           "seller_name": "Naam van de verkoper/leverancier of null",
           "confidence": 0-100,
           "kvk_number": "KvK nummer indien zichtbaar of null",
           "vat_number": "BTW nummer indien zichtbaar of null",
           "iban": "IBAN indien zichtbaar of null"
         }

         Let op:
         - De VERKOPER is degene die de factuur stuurt
         - Niet de KOPER (degene aan wie gefactureerd wordt)
         - Normaliseer de naam (verwijder vestigingsplaats, bijv. "Action Arnhem" → "Action")
         """

□ 14.3.3 Implementeer relation matching
         lib/services/ai/relation-matcher.service.ts

         async matchRelation(params: {
           administrationId: string
           extractedData: ExtractedRelationData
         }): Promise<{
           relation: Relation | null
           matchType: 'exact' | 'fuzzy' | 'kvk' | 'vat' | 'iban' | 'none'
           confidence: number
         }>
```

#### Subtaak 14.4: Full Document Processing (Step 2)
```
□ 14.4.1 Creëer full processor service
         lib/services/ai/document-processor.service.ts

         async processDocument(params: {
           documentId: string
           modelId?: string
         }): Promise<AIProcessingResult>

□ 14.4.2 Implementeer processing pipeline
         lib/services/ai/processing-pipeline.ts

         Pipeline:
         1. Load document from storage
         2. Convert to processable format (zie Fase 15)
         3. Step 1: Extract relation (snel model)
         4. Match relation in database
         5. Compose full prompt (met hiërarchie)
         6. Step 2: Full processing (krachtig model)
         7. Validate response
         8. Map to booking
         9. Save results

□ 14.4.3 Implementeer response validator
         lib/services/ai/response-validator.ts
         - JSON schema validation
         - Required fields check
         - Totals consistency
         - VAT code validation

□ 14.4.4 Implementeer response mapper
         lib/services/ai/response-mapper.ts
         - Map AI response → Booking entity
         - Map relation data → Relation entity
         - Map line items → BookingLine entities
```

#### Subtaak 14.5: Background Job Processing
```
□ 14.5.1 Setup BullMQ
         npm install bullmq ioredis
         lib/queue/queue.ts

□ 14.5.2 Creëer document processing job
         lib/jobs/process-document.job.ts

         interface ProcessDocumentJob {
           documentId: string
           priority?: 'high' | 'normal' | 'low'
           retryCount?: number
         }

□ 14.5.3 Creëer job worker
         lib/workers/document-processor.worker.ts
         - Concurrency: 5 (configureerbaar)
         - Job progress updates
         - Error handling

□ 14.5.4 Implementeer real-time status
         lib/services/job-status.service.ts
         - SSE endpoint voor status updates
         - Progress percentage
         - Error messages

□ 14.5.5 API endpoints
         app/api/jobs/[id]/route.ts
         app/api/jobs/[id]/status/route.ts (SSE)
```

---

## 6. Document Conversie Pipeline

### FASE 15: File Conversion

#### Subtaak 15.1: Conversion Service Setup
```
□ 15.1.1 Creëer conversion service
         lib/services/conversion/conversion.service.ts

         async convertToProcessableFormat(params: {
           buffer: Buffer
           mimeType: string
           originalName: string
         }): Promise<{
           buffer: Buffer
           mimeType: string
           pageCount: number
         }>

□ 15.1.2 Installeer dependencies
         npm install sharp          # Image processing
         npm install pdf-lib        # PDF manipulation
         npm install mammoth        # DOCX to HTML
         npm install xlsx           # Excel parsing
         npm install puppeteer      # HTML to PDF (voor DOCX)

□ 15.1.3 Creëer conversion factory
         lib/services/conversion/conversion-factory.ts

         getConverter(mimeType: string): DocumentConverter

         Supported:
         - application/pdf → PDFConverter
         - image/jpeg, image/png → ImageConverter
         - application/vnd.openxmlformats-officedocument.wordprocessingml.document → DocxConverter
         - application/vnd.openxmlformats-officedocument.spreadsheetml.sheet → XlsxConverter
```

#### Subtaak 15.2: PDF Converter
```
□ 15.2.1 Implementeer PDF converter
         lib/services/conversion/converters/pdf.converter.ts

         class PDFConverter implements DocumentConverter {
           async convert(buffer: Buffer): Promise<ConversionResult> {
             // PDF is al in juiste formaat
             // Alleen validatie en page count
             const pdfDoc = await PDFDocument.load(buffer)
             return {
               buffer,
               mimeType: 'application/pdf',
               pageCount: pdfDoc.getPageCount()
             }
           }

           async toBase64Images(buffer: Buffer): Promise<string[]> {
             // Convert elke pagina naar PNG voor vision API
             // Gebruik pdf-to-img of pdf.js
           }
         }
```

#### Subtaak 15.3: Image Converter
```
□ 15.3.1 Implementeer Image converter
         lib/services/conversion/converters/image.converter.ts

         class ImageConverter implements DocumentConverter {
           async convert(buffer: Buffer): Promise<ConversionResult> {
             // Optimaliseer afbeelding met Sharp
             const optimized = await sharp(buffer)
               .resize(2000, 2000, { fit: 'inside', withoutEnlargement: true })
               .jpeg({ quality: 85 })
               .toBuffer()

             return {
               buffer: optimized,
               mimeType: 'image/jpeg',
               pageCount: 1
             }
           }

           async toBase64Images(buffer: Buffer): Promise<string[]> {
             const base64 = buffer.toString('base64')
             return [`data:image/jpeg;base64,${base64}`]
           }
         }
```

#### Subtaak 15.4: DOCX Converter
```
□ 15.4.1 Implementeer DOCX converter
         lib/services/conversion/converters/docx.converter.ts

         class DocxConverter implements DocumentConverter {
           async convert(buffer: Buffer): Promise<ConversionResult> {
             // 1. DOCX → HTML via mammoth
             const result = await mammoth.convertToHtml({ buffer })
             const html = result.value

             // 2. HTML → PDF via Puppeteer
             const browser = await puppeteer.launch({ headless: true })
             const page = await browser.newPage()
             await page.setContent(html)
             const pdfBuffer = await page.pdf({ format: 'A4' })
             await browser.close()

             // 3. Return PDF
             const pdfDoc = await PDFDocument.load(pdfBuffer)
             return {
               buffer: pdfBuffer,
               mimeType: 'application/pdf',
               pageCount: pdfDoc.getPageCount()
             }
           }
         }

□ 15.4.2 Setup Puppeteer voor serverless
         lib/services/conversion/puppeteer-setup.ts
         - Chrome/Chromium binary
         - Sandbox configuratie
```

#### Subtaak 15.5: XLSX Converter
```
□ 15.5.1 Implementeer XLSX converter
         lib/services/conversion/converters/xlsx.converter.ts

         class XlsxConverter implements DocumentConverter {
           async convert(buffer: Buffer): Promise<ConversionResult> {
             // 1. Parse Excel
             const workbook = XLSX.read(buffer, { type: 'buffer' })

             // 2. Convert to HTML table
             const html = this.workbookToHtml(workbook)

             // 3. HTML → PDF via Puppeteer
             // (zelfde als DOCX)

             return {
               buffer: pdfBuffer,
               mimeType: 'application/pdf',
               pageCount: 1
             }
           }

           private workbookToHtml(workbook: XLSX.WorkBook): string {
             // Convert eerste sheet naar HTML tabel
             // Styling voor readability
           }
         }
```

#### Subtaak 15.6: Conversion Queue
```
□ 15.6.1 Creëer conversion job
         lib/jobs/convert-document.job.ts

         interface ConvertDocumentJob {
           documentId: string
         }

□ 15.6.2 Creëer conversion worker
         lib/workers/conversion.worker.ts
         - Process conversions
         - Update document status
         - Store converted file

□ 15.6.3 Pipeline integratie
         Upload → Conversion Queue → AI Processing Queue
```

---

## 7. Boekhoudpakket Integraties

### FASE 16: Integration Framework

#### Subtaak 16.1: Integration Base
```
□ 16.1.1 Creëer integration interface
         lib/integrations/accounting-system.interface.ts

         interface AccountingSystemIntegration {
           // Connection
           testConnection(): Promise<boolean>

           // Auth
           getAuthorizationUrl(): string
           handleCallback(code: string): Promise<Tokens>
           refreshTokens(): Promise<Tokens>

           // Sync
           syncAdministrations(): Promise<SyncResult<Administration>>
           syncLedgerAccounts(adminId: string): Promise<SyncResult<LedgerAccount>>
           syncTaxCodes(adminId: string): Promise<SyncResult<TaxCode>>
           syncPaymentConditions(adminId: string): Promise<SyncResult<PaymentCondition>>
           syncRelations(adminId: string): Promise<SyncResult<Relation>>

           // Export
           exportBooking(booking: Booking): Promise<ExportResult>
           exportDocument(documentId: string, bookingRef: string): Promise<void>
         }

□ 16.1.2 Creëer integration factory
         lib/integrations/integration-factory.ts

□ 16.1.3 Creëer OAuth helper
         lib/integrations/oauth.service.ts
         - Token encryption
         - Auto refresh
```

#### Subtaak 16.2: Exact Online
```
□ 16.2.1 Implementeer Exact client
         lib/integrations/exact/exact-client.ts

□ 16.2.2 OAuth flow
         lib/integrations/exact/exact-auth.ts
         app/api/integrations/exact/authorize/route.ts
         app/api/integrations/exact/callback/route.ts

□ 16.2.3 Data sync
         lib/integrations/exact/exact-sync.service.ts

□ 16.2.4 Booking export
         lib/integrations/exact/exact-export.service.ts
```

#### Subtaak 16.3: Twinfield
```
□ 16.3.1 Implementeer Twinfield client
         lib/integrations/twinfield/twinfield-client.ts

□ 16.3.2 OAuth flow
□ 16.3.3 Data sync
□ 16.3.4 Booking export
```

#### Subtaak 16.4: E-Boekhouden
```
□ 16.4.1 Implementeer E-Boekhouden client
         lib/integrations/eboekhouden/eboekhouden-client.ts

□ 16.4.2 API key authentication
□ 16.4.3 Data sync
□ 16.4.4 Booking export
```

#### Subtaak 16.5: Integration UI
```
□ 16.5.1 Connection wizard
         components/integrations/connection-wizard.tsx

□ 16.5.2 Sync status dashboard
         components/integrations/sync-status.tsx

□ 16.5.3 Settings pagina
         app/(dashboard)/settings/integrations/page.tsx
```

---

## 8. Import/Export Functionaliteit

### FASE 17: Data Import

#### Subtaak 17.1: Import Framework
```
□ 17.1.1 Creëer import service
         lib/services/import/import.service.ts

□ 17.1.2 Import job voor async
         lib/jobs/import.job.ts
```

#### Subtaak 17.2: Source-Specific Importers
```
□ 17.2.1 Zenvoices import
         lib/services/import/zenvoices/

□ 17.2.2 Basecone import
         lib/services/import/basecone/

□ 17.2.3 Exact Online export import
         lib/services/import/exact-export/

□ 17.2.4 Yuki import
         lib/services/import/yuki/

□ 17.2.5 Generic CSV/Excel import
         lib/services/import/csv/
         - Column mapping UI
         - Preview
```

#### Subtaak 17.3: Document Archive Import
```
□ 17.3.1 Bulk PDF import
         lib/services/import/pdf-archive/
         - ZIP upload
         - Match met booking data

□ 17.3.2 Import wizard UI
         components/import/import-wizard.tsx
```

### FASE 18: Data Export

#### Subtaak 18.1: Export Services
```
□ 18.1.1 PDF/ZIP export
         lib/services/export/document-export.ts

□ 18.1.2 Excel/CSV export
         lib/services/export/data-export.ts

□ 18.1.3 Accounting export
         lib/services/export/accounting-export.ts
```

---

## 9. Security & Authentication

### FASE 19: Security Implementation

#### Subtaak 19.1: Authentication
```
□ 19.1.1 Two-factor authentication
         lib/auth/2fa.service.ts

□ 19.1.2 Password policies
         lib/auth/password-policy.ts

□ 19.1.3 Session management
         lib/auth/session.service.ts
```

#### Subtaak 19.2: Authorization
```
□ 19.2.1 Permission system
         lib/auth/permissions.ts

□ 19.2.2 Row-level security
         lib/prisma/extensions/rls.ts
```

#### Subtaak 19.3: Audit & Compliance
```
□ 19.3.1 Audit logging
         lib/services/audit.service.ts

□ 19.3.2 GDPR compliance
         lib/services/gdpr.service.ts

□ 19.3.3 Data retention
         lib/services/data-retention.service.ts
```

---

## 10. Monitoring & Operations

### FASE 20: Observability

#### Subtaak 20.1: Logging & Monitoring
```
□ 20.1.1 Structured logging
         npm install pino pino-pretty
         lib/logger.ts

□ 20.1.2 Error tracking
         npm install @sentry/nextjs
         sentry.client.config.ts
         sentry.server.config.ts

□ 20.1.3 Performance monitoring
         - API response times
         - AI processing times
         - Queue metrics

□ 20.1.4 Health checks
         app/api/health/route.ts
         - Database connectivity
         - Redis connectivity
         - S3 connectivity
         - OpenRouter connectivity
```

#### Subtaak 20.2: Analytics Dashboard
```
□ 20.2.1 Usage statistics
         - Documents processed
         - AI costs per tenant
         - Error rates

□ 20.2.2 Admin dashboard
         app/(admin)/analytics/page.tsx
```

---

## Samenvatting: Totaal Aantal Subtaken

| Fase | Beschrijving | Subtaken |
|------|--------------|----------|
| 1 | Project Setup | 17 |
| 2 | Multi-Tenant Architecture | 15 |
| 3 | Master Data Models | 20 |
| 4 | Document Management | 14 |
| 5 | Booking Management | 15 |
| 6 | Core UI Components | 10 |
| 7 | Dashboard Page | 5 |
| 8 | Inbox Page | 12 |
| 9 | Bookings Page | 18 |
| 10 | Relation Management | 4 |
| 11 | Prompt Management | 9 |
| 12 | Authorization & Archive | 8 |
| 13 | Administration Pages | 2 |
| 14 | OpenRouter AI Service | 17 |
| 15 | Document Conversion | 11 |
| 16 | Boekhoudpakket Integraties | 15 |
| 17 | Data Import | 8 |
| 18 | Data Export | 3 |
| 19 | Security | 9 |
| 20 | Monitoring | 6 |
| **TOTAAL** | | **~258 subtaken** |

---

## Prioritering & Volgorde

### Sprint 1: Foundation (Week 1-2)
- Fase 1: Project Setup
- Fase 2: Multi-Tenant basics
- Fase 6: Core UI Components

### Sprint 2: Data Models (Week 3-4)
- Fase 3: Master Data Models
- Fase 5: Booking Model (basis)

### Sprint 3: Document Pipeline (Week 5-6)
- Fase 4: Document Management
- Fase 15: Document Conversion
- Fase 7-8: Dashboard & Inbox

### Sprint 4: AI Integration (Week 7-8)
- Fase 14: OpenRouter AI Service (compleet)
- Fase 11: Prompt Management

### Sprint 5: Core Flow (Week 9-10)
- Fase 9: Bookings Page
- Fase 10: Relation Management
- Fase 5: Booking Service (compleet)

### Sprint 6: Authorization & Archive (Week 11-12)
- Fase 12: Authorization & Archive
- Fase 13: Administration Pages

### Sprint 7: Integrations (Week 13-14)
- Fase 16: Boekhoudpakket Integraties

### Sprint 8: Import/Export (Week 15-16)
- Fase 17: Data Import
- Fase 18: Data Export

### Sprint 9: Security & Polish (Week 17-18)
- Fase 19: Security
- Fase 20: Monitoring
- Testing & bug fixes

---

## Technische Beslissingen

### Waarom OpenRouter?
1. **Eén API, meerdere modellen** - Admin kan makkelijk switchen
2. **Fallback support** - Automatisch naar ander model bij errors
3. **Cost tracking** - Centrale plek voor usage/kosten
4. **Nieuwste modellen** - Snel toegang tot nieuwe releases

### Waarom aparte modellen voor extraction vs processing?
1. **Kosten optimalisatie** - Simpele taak = goedkoop model
2. **Snelheid** - Extraction moet snel voor UX
3. **Flexibiliteit** - Verschillende use cases

### Waarom document conversie?
1. **Uniformiteit** - Alle AI krijgt zelfde format
2. **Vision support** - Niet alle modellen supporten alle formats
3. **Kwaliteit** - Geoptimaliseerde images = betere OCR

---

*Dit plan is ontworpen voor implementatie door AI-modellen. Elke subtaak is concreet, afgebakend en onafhankelijk uitvoerbaar.*
