# Bonai Factuurverwerking - Gedetailleerd Ontwikkelplan

## Inhoudsopgave
1. [Architectuur Overzicht](#1-architectuur-overzicht)
2. [Database Design](#2-database-design)
3. [Backend Development](#3-backend-development)
4. [Frontend Development](#4-frontend-development)
5. [AI Integratie](#5-ai-integratie)
6. [Boekhoudpakket Integraties](#6-boekhoudpakket-integraties)
7. [Import/Export Functionaliteit](#7-importexport-functionaliteit)
8. [Security & Authentication](#8-security--authentication)

---

## 1. Architectuur Overzicht

### 1.1 Technologie Stack

```
┌─────────────────────────────────────────────────────────────────┐
│                        FRONTEND                                  │
│  React/Next.js 14 + TypeScript + TailwindCSS + Shadcn/UI        │
│  PDF Viewer: react-pdf + PDF.js                                  │
│  State Management: Zustand/TanStack Query                        │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      API GATEWAY                                 │
│  Next.js API Routes / Express.js                                 │
│  Authentication: NextAuth.js / Clerk                             │
│  Rate Limiting & Validation                                      │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                       BACKEND                                    │
│  Node.js + TypeScript / .NET Core (indien ASP.NET preferred)    │
│  ORM: Prisma / Entity Framework                                  │
│  Queue: Bull/BullMQ (Redis) voor async processing               │
└─────────────────────────────────────────────────────────────────┘
                              │
              ┌───────────────┼───────────────┐
              ▼               ▼               ▼
┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐
│   PostgreSQL     │ │     Redis        │ │   Blob Storage   │
│   Primary DB     │ │   Cache/Queue    │ │   S3/Azure Blob  │
└──────────────────┘ └──────────────────┘ └──────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    EXTERNAL SERVICES                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐   │
│  │ OpenRouter/  │  │ Exact Online │  │ Twinfield / E-Boekh. │   │
│  │ Gemini API   │  │     API      │  │        API           │   │
│  └──────────────┘  └──────────────┘  └──────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 Data Flow Diagram

```
┌─────────────┐     ┌─────────────┐     ┌─────────────────────┐
│   Upload    │────▶│  Document   │────▶│ AI Step 1:          │
│  (PDF/IMG)  │     │   Storage   │     │ Relatie Extractie   │
└─────────────┘     └─────────────┘     │ (simpel model)      │
                                        └──────────┬──────────┘
                                                   │
                    ┌──────────────────────────────┘
                    ▼
┌─────────────────────────────────────────────────────────────────┐
│                 AI Step 2: Volledige Verwerking                 │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │ Prompt Hiërarchie (samengevoegd):                         │  │
│  │ 1. System Prompt (admin only)                             │  │
│  │ 2. + Klant Prompt (per tenant/klant)                      │  │
│  │ 3. + Administratie Prompt (per administratie)             │  │
│  │ 4. + Relatie Prompt (per crediteur/debiteur)              │  │
│  │                                                           │  │
│  │ Prioriteit bij conflict: Relatie > Admin > Klant > System │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                                        │
                                        ▼
┌─────────────────────────────────────────────────────────────────┐
│              Boekingsvoorstel (AI JSON Output)                   │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │ - seller_information                                      │  │
│  │ - buyer_information                                       │  │
│  │ - invoice_details                                         │  │
│  │ - financials (regels, btw, grootboek)                     │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                                        │
                    ┌───────────────────┴───────────────────┐
                    ▼                                       ▼
        ┌─────────────────────┐                 ┌─────────────────────┐
        │ Te Controleren      │                 │ Concept (hoge conf.)│
        │ (lage confidence)   │                 │ Auto-goedkeuring?   │
        └─────────────────────┘                 └─────────────────────┘
                    │                                       │
                    └───────────────────┬───────────────────┘
                                        ▼
                            ┌─────────────────────┐
                            │   Autorisatie Flow  │
                            └─────────────────────┘
                                        │
                                        ▼
                            ┌─────────────────────┐
                            │    Export naar      │
                            │   Boekhoudpakket    │
                            └─────────────────────┘
                                        │
                                        ▼
                            ┌─────────────────────┐
                            │      Archief        │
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
│  ┌──────────────┐         ┌──────────────┐         ┌──────────────┐         │
│  │   Tenant     │ 1───n   │    User      │ n───m   │    Role      │         │
│  │  (Klant)     │─────────│              │─────────│              │         │
│  └──────────────┘         └──────────────┘         └──────────────┘         │
│         │                                                                    │
│         │ 1                                                                  │
│         │                                                                    │
│         n                                                                    │
│  ┌──────────────┐                                                           │
│  │Administration│ (Administratie per Klant)                                 │
│  └──────────────┘                                                           │
│         │                                                                    │
│         │ 1                                                                  │
│         │                                                                    │
│    ┌────┴────┬────────────┬────────────┬────────────┐                       │
│    n         n            n            n            n                        │
│ ┌──────┐ ┌──────┐ ┌──────────┐ ┌──────────┐ ┌──────────────┐               │
│ │Relatie│ │Ledger│ │ TaxCode  │ │PaymentC. │ │ CostCenter   │               │
│ └──────┘ └──────┘ └──────────┘ └──────────┘ └──────────────┘               │
│    │                                                                         │
│    │ 1                                                                       │
│    n                                                                         │
│ ┌──────────────┐                                                            │
│ │  Document    │                                                            │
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
         Variabelen: DATABASE_URL, REDIS_URL, AI_API_KEY, etc.
```

#### Subtaak 1.2: Database Setup
```
□ 1.2.1  Installeer en configureer Prisma ORM
         Command: npm install prisma @prisma/client

□ 1.2.2  Setup PostgreSQL database (lokaal + Docker)
         docker-compose.yml met postgres + redis services

□ 1.2.3  Creëer initiële Prisma schema met basis modellen
         schema.prisma: User, Tenant, Administration

□ 1.2.4  Configureer Prisma migrations
         npx prisma migrate dev --name init

□ 1.2.5  Setup database seeding script
         prisma/seed.ts met test data
```

#### Subtaak 1.3: Authentication Setup
```
□ 1.3.1  Installeer NextAuth.js v5 (Auth.js)
         npm install next-auth@beta

□ 1.3.2  Configureer credential provider voor email/password
         app/api/auth/[...nextauth]/route.ts

□ 1.3.3  Implementeer password hashing met bcrypt
         lib/auth/password.ts

□ 1.3.4  Creëer user registration endpoint
         app/api/auth/register/route.ts

□ 1.3.5  Setup JWT token strategie met tenant context
         Voeg tenantId en role toe aan session

□ 1.3.6  Creëer middleware voor route protection
         middleware.ts met auth checks
```

### FASE 2: Multi-Tenant Architecture

#### Subtaak 2.1: Tenant Model & Management
```
□ 2.1.1  Definieer Tenant Prisma model
         model Tenant {
           id            String   @id @default(cuid())
           name          String
           slug          String   @unique
           systemPrompt  String?  @db.Text  // Admin-only system prompt override
           customPrompt  String?  @db.Text  // Klant-specifieke prompt
           settings      Json     @default("{}")
           createdAt     DateTime @default(now())
           updatedAt     DateTime @updatedAt

           users         User[]
           administrations Administration[]
         }

□ 2.1.2  Creëer TenantService class
         lib/services/tenant.service.ts
         - create(), update(), delete(), findById(), findBySlug()

□ 2.1.3  Implementeer tenant context provider
         lib/context/tenant-context.tsx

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
           id            String   @id @default(cuid())
           email         String   @unique
           passwordHash  String
           firstName     String
           lastName      String
           role          UserRole @default(USER)
           tenantId      String
           tenant        Tenant   @relation(fields: [tenantId], references: [id])

           administrationAccess AdministrationUser[]
         }

         enum UserRole {
           SUPER_ADMIN    // Kan system prompt beheren
           TENANT_ADMIN   // Kan klant prompt beheren
           ADMIN          // Kan administratie prompts beheren
           USER           // Standaard gebruiker
           VIEWER         // Alleen lezen
         }

□ 2.2.2  Creëer UserService class
         lib/services/user.service.ts

□ 2.2.3  Implementeer role-based access control (RBAC)
         lib/auth/rbac.ts met permission checks

□ 2.2.4  Creëer user invitation systeem
         - Invite email versturen
         - Activation link validatie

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
           code                  String   // Administratie code
           name                  String
           tenantId              String
           tenant                Tenant   @relation(fields: [tenantId], references: [id])

           // Prompt configuratie
           customPrompt          String?  @db.Text
           promptVariables       Json     @default("{}")

           // Boekhoudpakket koppeling
           accountingSystemType  AccountingSystemType?
           accountingSystemConfig Json?   // OAuth tokens, credentials, etc.

           // Instellingen
           noBTW                 Boolean  @default(false)
           sbiDescription        String?
           defaultJournalId      String?

           // Relaties
           relations             Relation[]
           ledgerAccounts        LedgerAccount[]
           taxCodes              TaxCode[]
           paymentConditions     PaymentCondition[]
           documents             Document[]
           bookings              Booking[]

           users                 AdministrationUser[]
         }

         enum AccountingSystemType {
           EXACT_ONLINE
           TWINFIELD
           E_BOEKHOUDEN
           MANUAL
         }

□ 2.3.2  Creëer AdministrationService class
         lib/services/administration.service.ts

□ 2.3.3  Implementeer administration-user koppeling
         model AdministrationUser {
           userId           String
           administrationId String
           role             AdminRole @default(USER)
           user             User      @relation(...)
           administration   Administration @relation(...)

           @@id([userId, administrationId])
         }

□ 2.3.4  API endpoints voor administration management
         app/api/administrations/route.ts
         app/api/administrations/[id]/route.ts
         app/api/administrations/[id]/sync/route.ts (sync met boekhoudpakket)

□ 2.3.5  Implementeer administration context switching
         lib/hooks/useAdministration.ts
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
           code                    String   // Relatiecode
           externalId              String?  // ID in boekhoudpakket
           type                    RelationType

           // Stamgegevens
           name                    String
           searchName              String?  // Genormaliseerde zoekterm
           addressLine1            String?
           addressLine2            String?
           postalCode              String?
           city                    String?
           countryCode             String?  @default("NL")

           // Contact
           email                   String?
           phone                   String?

           // Identificatienummers
           kvkNumber               String?
           vatNumber               String?

           // Bank
           iban                    String?
           bic                     String?

           // Standaard instellingen
           defaultLedgerAccountId  String?
           defaultTaxCodeId        String?
           defaultPaymentConditionId String?

           // AI Prompt (BELANGRIJK)
           customPrompt            String?  @db.Text

           // Metadata
           isActive                Boolean  @default(true)
           createdAt               DateTime @default(now())
           updatedAt               DateTime @updatedAt

           // Relaties
           documents               Document[]
           bookings                Booking[]

           @@unique([administrationId, code])
           @@index([administrationId, searchName])
         }

         enum RelationType {
           CREDITOR    // Leverancier
           DEBTOR      // Klant
           BOTH
         }

□ 3.1.2  Creëer RelationService class
         lib/services/relation.service.ts
         - CRUD operaties
         - findByName() met fuzzy matching
         - syncFromAccountingSystem()

□ 3.1.3  Implementeer relatie deduplicatie logica
         lib/services/relation-matcher.ts
         - Jaro-Winkler similarity
         - IBAN/KVK matching

□ 3.1.4  Creëer KvK integratie voor auto-complete
         lib/integrations/kvk.service.ts
         - Zoek bedrijf op naam
         - Haal gegevens op KvK nummer

□ 3.1.5  API endpoints voor relatie management
         app/api/relations/route.ts
         app/api/relations/[id]/route.ts
         app/api/relations/search/route.ts
         app/api/relations/kvk-lookup/route.ts
```

#### Subtaak 3.2: Grootboekrekeningen (Ledger Accounts)
```
□ 3.2.1  Definieer LedgerAccount Prisma model
         model LedgerAccount {
           id                String   @id @default(cuid())
           administrationId  String
           administration    Administration @relation(...)

           code              String   // Bijv. "4500"
           description       String   // Bijv. "Kantoorkosten"
           externalId        String?  // ID in boekhoudpakket

           type              LedgerAccountType
           category          String?  // W&V, Balans, etc.

           isActive          Boolean  @default(true)
           canBeUsedInBooking Boolean @default(true)

           // Voor AI selectie
           keywords          String[] @default([])  // Hulpwoorden voor AI matching

           @@unique([administrationId, code])
         }

         enum LedgerAccountType {
           ASSET           // Activa
           LIABILITY       // Passiva
           EQUITY          // Eigen vermogen
           REVENUE         // Omzet
           EXPENSE         // Kosten
           COST_OF_GOODS   // Inkopen
         }

□ 3.2.2  Creëer LedgerAccountService class
         lib/services/ledger-account.service.ts

□ 3.2.3  Implementeer sync met boekhoudpakket
         - Pull grootboekrekeningen
         - Map naar lokaal model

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

           code              String   // Bijv. "HOOG_INK_21"
           description       String   // Bijv. "BTW hoog, inkopen 21%"
           externalId        String?

           rate              Decimal  @db.Decimal(5, 4)  // 0.21 voor 21%
           type              TaxCodeType

           isReverseCharge   Boolean  @default(false)
           isActive          Boolean  @default(true)

           @@unique([administrationId, code])
         }

         enum TaxCodeType {
           PURCHASE          // Inkoop
           SALES             // Verkoop
           PURCHASE_EU       // EU inkoop (verlegd)
           PURCHASE_NON_EU   // Buiten EU (verlegd)
           EXEMPT            // Vrijgesteld
         }

□ 3.3.2  Creëer TaxCodeService class
         lib/services/tax-code.service.ts

□ 3.3.3  Implementeer sync met boekhoudpakket

□ 3.3.4  API endpoints
         app/api/tax-codes/route.ts
         app/api/tax-codes/[id]/route.ts
```

#### Subtaak 3.4: Betalingscondities (Payment Conditions)
```
□ 3.4.1  Definieer PaymentCondition Prisma model
         model PaymentCondition {
           id                String   @id @default(cuid())
           administrationId  String
           administration    Administration @relation(...)

           code              String   // Bijv. "30"
           description       String   // Bijv. "Binnen 30 dagen"
           days              Int      // Aantal dagen
           externalId        String?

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

□ 3.5.2  Definieer CostUnit Prisma model (zelfde structuur)

□ 3.5.3  Creëer services en API endpoints
```

### FASE 4: Document Management

#### Subtaak 4.1: Document Model & Storage
```
□ 4.1.1  Definieer Document Prisma model
         model Document {
           id                String   @id @default(cuid())
           administrationId  String
           administration    Administration @relation(...)

           // Bestand info
           fileName          String
           originalFileName  String
           mimeType          String
           fileSize          Int
           storageUrl        String   // S3/Azure Blob URL

           // Status
           status            DocumentStatus @default(UPLOADED)

           // AI Verwerking
           aiProcessingId    String?  // Externe job ID
           aiResult          Json?    // Raw AI output
           aiConfidence      Float?   // Overall confidence

           // Relatie (optioneel, gevuld na AI extractie)
           relationId        String?
           relation          Relation? @relation(...)

           // Bron
           source            DocumentSource @default(UPLOAD)
           sourceReference   String?  // Email ID, Peppol ID, etc.

           // Splits/Merge
           parentDocumentId  String?  // Bij split
           pageNumbers       Int[]    // Welke pagina's

           // Metadata
           uploadedById      String
           uploadedBy        User     @relation(...)
           createdAt         DateTime @default(now())
           updatedAt         DateTime @updatedAt

           booking           Booking?
         }

         enum DocumentStatus {
           UPLOADED          // Net geupload
           QUEUED            // In wachtrij voor AI
           PROCESSING        // AI verwerkt
           PROCESSED         // AI klaar
           ERROR             // Fout bij verwerking
           TO_REVIEW         // Handmatige controle nodig
           CONCEPT           // Concept boeking
           AUTHORIZED        // Goedgekeurd
           EXPORTED          // Geexporteerd
           ARCHIVED          // In archief
           SPAM              // Spam
           DELETED           // Verwijderd
         }

         enum DocumentSource {
           UPLOAD            // Handmatig upload
           EMAIL             // Email inbox
           PEPPOL            // Peppol netwerk
           IMPORT            // Geimporteerd
           API               // Via API
         }

□ 4.1.2  Setup file storage service
         lib/services/storage.service.ts
         - uploadFile()
         - getSignedUrl()
         - deleteFile()
         - Ondersteund: PDF, JPG, PNG, DOCX, XLSX

□ 4.1.3  Implementeer file upload API
         app/api/documents/upload/route.ts
         - Multipart form handling
         - File type validation
         - Virus scanning (optioneel)

□ 4.1.4  Implementeer document conversie
         lib/services/document-converter.ts
         - DOCX/XLSX naar PDF conversie
         - Image optimization
         - PDF page extraction

□ 4.1.5  API endpoints voor document management
         app/api/documents/route.ts (GET list)
         app/api/documents/[id]/route.ts
         app/api/documents/[id]/download/route.ts
         app/api/documents/[id]/preview/route.ts
```

#### Subtaak 4.2: Document Inbox Management
```
□ 4.2.1  Creëer DocumentInboxService
         lib/services/document-inbox.service.ts
         - getInbox() met filters
         - moveToFolder()
         - markAsSpam()
         - bulkProcess()

□ 4.2.2  Implementeer inbox folders/status filtering
         - Postvak IN (UPLOADED, QUEUED, PROCESSING)
         - Wacht op inlezen (QUEUED)
         - Fout bij inlezen (ERROR)
         - Archief (ARCHIVED)
         - Spam (SPAM)
         - Prullenbak (DELETED)

□ 4.2.3  API endpoints voor inbox
         app/api/inbox/route.ts
         app/api/inbox/process/route.ts (start AI verwerking)
         app/api/inbox/bulk/route.ts (bulk acties)
```

#### Subtaak 4.3: Document Split & Merge
```
□ 4.3.1  Implementeer PDF page extraction
         lib/services/pdf.service.ts
         - extractPages()
         - getPageCount()
         - generateThumbnails()

□ 4.3.2  Creëer split functionaliteit
         lib/services/document-split.service.ts
         - splitAtPage()
         - AI-suggested splits

□ 4.3.3  Creëer merge functionaliteit
         lib/services/document-merge.service.ts
         - mergeDocuments()
         - reorderPages()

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

           // Status
           status                BookingStatus @default(CONCEPT)

           // Relatie
           relationId            String?
           relation              Relation? @relation(...)

           // Header gegevens
           journalId             String?
           journal               Journal? @relation(...)
           bookingNumber         String?  // Boekstuknummer

           invoiceDate           DateTime?
           dueDate               DateTime?
           invoiceNumber         String?
           description           String?

           // Bedragen
           currency              String   @default("EUR")
           totalNetAmount        Decimal  @db.Decimal(12, 2)
           totalVatAmount        Decimal  @db.Decimal(12, 2)
           grandTotal            Decimal  @db.Decimal(12, 2)

           // Payment condition
           paymentConditionId    String?
           paymentCondition      PaymentCondition? @relation(...)

           // AI Data
           aiSuggestions         Json?    // Volledige AI output
           aiConfidence          Float?

           // Audit
           createdById           String
           createdBy             User     @relation(...)
           lastModifiedById      String?
           exportedAt            DateTime?

           createdAt             DateTime @default(now())
           updatedAt             DateTime @updatedAt

           lines                 BookingLine[]
           authorizations        BookingAuthorization[]
         }

         enum BookingStatus {
           CONCEPT               // Nieuw concept
           TO_REVIEW             // Controle nodig
           IN_PROGRESS           // In behandeling
           PENDING_AUTH          // Wacht op autorisatie
           AUTHORIZED            // Geautoriseerd
           REJECTED              // Afgekeurd
           TO_EXPORT             // Klaar voor export
           EXPORTED              // Geexporteerd
           ERROR                 // Export fout
         }

□ 5.1.2  Definieer BookingLine Prisma model
         model BookingLine {
           id                    String   @id @default(cuid())
           bookingId             String
           booking               Booking  @relation(...)

           lineNumber            Int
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
           costUnitId            String?

           // Transitoria
           isAccrual             Boolean  @default(false)
           accrualFromDate       DateTime?
           accrualTillDate       DateTime?

           // AI Reasoning
           aiReasoning           String?
           aiConfidence          Float?

           @@index([bookingId, lineNumber])
         }
```

#### Subtaak 5.2: Booking Service
```
□ 5.2.1  Creëer BookingService class
         lib/services/booking.service.ts
         - createFromAIResult()
         - update()
         - validate()
         - calculateTotals()
         - submit()

□ 5.2.2  Implementeer booking validatie
         lib/services/booking-validator.ts
         - Totaal check (verschil = 0)
         - BTW consistentie
         - Verplichte velden
         - Grootboek/BTW code match

□ 5.2.3  Implementeer booking nummer generatie
         lib/services/booking-number.service.ts
         - Per dagboek nummerreeks
         - Format configureerbaar

□ 5.2.4  API endpoints
         app/api/bookings/route.ts
         app/api/bookings/[id]/route.ts
         app/api/bookings/[id]/submit/route.ts
         app/api/bookings/[id]/reject/route.ts
```

#### Subtaak 5.3: Authorization (Autorisatie) Flow
```
□ 5.3.1  Definieer BookingAuthorization model
         model BookingAuthorization {
           id            String   @id @default(cuid())
           bookingId     String
           booking       Booking  @relation(...)

           userId        String
           user          User     @relation(...)

           status        AuthorizationStatus
           comment       String?

           createdAt     DateTime @default(now())
         }

         enum AuthorizationStatus {
           PENDING
           APPROVED
           REJECTED
         }

□ 5.3.2  Creëer AuthorizationService
         lib/services/authorization.service.ts
         - requestAuthorization()
         - approve()
         - reject()
         - getAuthorizationQueue()

□ 5.3.3  Implementeer autorisatie workflow regels
         lib/services/authorization-rules.service.ts
         - Bedrag drempels
         - Bepaalde grootboekrekeningen
         - Relatie specifiek

□ 5.3.4  Email notificaties voor autorisatie
         lib/services/notification.service.ts

□ 5.3.5  API endpoints
         app/api/authorizations/route.ts
         app/api/authorizations/[id]/approve/route.ts
         app/api/authorizations/[id]/reject/route.ts
```

### FASE 6: Journal (Dagboek) Management

#### Subtaak 6.1: Journal Model
```
□ 6.1.1  Definieer Journal Prisma model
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
           numberFormat      String   @default("{YEAR}{NUMBER:5}")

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

□ 6.1.2  Creëer JournalService
         lib/services/journal.service.ts

□ 6.1.3  API endpoints
         app/api/journals/route.ts
```

---

## 4. Frontend Development

### FASE 7: Core UI Components

#### Subtaak 7.1: Layout & Navigation
```
□ 7.1.1  Installeer UI dependencies
         npm install @radix-ui/react-* class-variance-authority clsx tailwind-merge
         npm install lucide-react
         npx shadcn-ui@latest init

□ 7.1.2  Creëer basis layout component
         components/layout/main-layout.tsx
         - Header met navigatie
         - Sidebar (optioneel)
         - Main content area

□ 7.1.3  Implementeer top navigation bar
         components/layout/navbar.tsx
         - Logo (link naar dashboard)
         - Hoofdmenu items:
           * Dashboard
           * Uploaden & inlezen
           * Boekingen
           * Autorisatie
           * Archief
           * Beheer (dropdown)
         - Rechterkant:
           * Global search
           * Administratie-kiezer (dropdown)
           * User profile dropdown

□ 7.1.4  Creëer administratie-kiezer component
         components/administration-selector.tsx
         - Dropdown met alle administraties
         - Search/filter functie
         - Recent visited administraties

□ 7.1.5  Implementeer global search
         components/global-search.tsx
         - Command palette (CMD+K)
         - Zoek in documenten, boekingen, relaties
         - Recent searches
```

#### Subtaak 7.2: Common UI Components
```
□ 7.2.1  Setup Shadcn/UI components
         npx shadcn-ui@latest add button card dialog dropdown-menu
         npx shadcn-ui@latest add input label select table tabs
         npx shadcn-ui@latest add toast popover command badge

□ 7.2.2  Creëer data table component
         components/ui/data-table.tsx
         - Sorting
         - Filtering
         - Pagination
         - Row selection
         - Column visibility

□ 7.2.3  Creëer form components
         components/ui/form-field.tsx
         components/ui/autocomplete.tsx
         components/ui/date-picker.tsx
         components/ui/currency-input.tsx

□ 7.2.4  Creëer status badge component
         components/ui/status-badge.tsx
         - Document status
         - Booking status
         - Color coding

□ 7.2.5  Creëer KPI tile component
         components/ui/kpi-tile.tsx
         - Gekleurde tegel
         - Icon
         - Teller
         - Clickable
```

### FASE 8: Dashboard Page

#### Subtaak 8.1: Dashboard Implementation
```
□ 8.1.1  Creëer dashboard page
         app/(dashboard)/page.tsx

□ 8.1.2  Implementeer KPI tegels sectie
         components/dashboard/kpi-section.tsx
         - In te lezen documenten (Groen)
         - Boekingsvoorstellen (Groen)
         - Te autoriseren boekingen (Oranje)
         - Te exporteren boekingen (Grijs)

□ 8.1.3  Creëer KPI data fetching hook
         hooks/useDashboardKPIs.ts
         - Fetch counts per status
         - Real-time updates (polling/websocket)

□ 8.1.4  Implementeer administratie overzicht tabel
         components/dashboard/administration-overview.tsx
         - Kolommen: Code, Naam, Uploaden stats, Boekingen stats
         - Subkolommen voor status counts
         - Clickable rows

□ 8.1.5  API endpoint voor dashboard data
         app/api/dashboard/route.ts
         - Aggregated counts
         - Per-administration breakdown
```

### FASE 9: Upload & Inbox Page

#### Subtaak 9.1: Inbox Layout
```
□ 9.1.1  Creëer inbox page layout
         app/(dashboard)/inbox/page.tsx
         - Sidebar links
         - Hoofdvenster rechts

□ 9.1.2  Implementeer inbox sidebar
         components/inbox/inbox-sidebar.tsx
         - Folders met tellers:
           * Postvak IN
           * Wacht op inlezen
           * Fout bij inlezen
           * Archief
           * Spam
           * Prullenbak
         - Kanalen sectie (filter op bron):
           * E-mail
           * App/Upload
           * Peppol

□ 9.1.3  Creëer inbox list view
         components/inbox/inbox-list.tsx
         - Checkbox selectie
         - Paperclip icon (bestandtype)
         - Datum
         - Afzender (indien herkend)
         - Bestemming/Onderwerp
         - Grootte/Pagina's
```

#### Subtaak 9.2: Document Upload
```
□ 9.2.1  Implementeer drag & drop upload zone
         components/inbox/upload-dropzone.tsx
         - Drag & drop area
         - File type icons
         - Progress indicator
         - Multiple file support

□ 9.2.2  Creëer upload button component
         components/inbox/upload-button.tsx
         - File picker dialog
         - Accept: PDF, JPG, PNG, DOCX, XLSX

□ 9.2.3  Implementeer upload progress tracking
         hooks/useFileUpload.ts
         - Upload queue
         - Progress per file
         - Error handling
         - Retry logic
```

#### Subtaak 9.3: Split & Merge Interface
```
□ 9.3.1  Creëer document storyboard view
         components/inbox/document-storyboard.tsx
         - Thumbnail preview per pagina
         - Page numbers
         - Zoom controls

□ 9.3.2  Implementeer split controls
         components/inbox/split-controls.tsx
         - Schaartje icoon tussen pagina's
         - Click to split at position
         - AI suggested split points (highlighted)

□ 9.3.3  Implementeer merge controls
         components/inbox/merge-controls.tsx
         - Plusje icoon tussen pagina's
         - Multi-document merge
         - Drag & drop reorder

□ 9.3.4  API integratie voor split/merge
         hooks/useDocumentSplit.ts
         hooks/useDocumentMerge.ts
```

#### Subtaak 9.4: Inbox Actions
```
□ 9.4.1  Implementeer actie balk
         components/inbox/inbox-actions.tsx
         - "Inlezen" button (start AI processing)
         - "Verwijderen" button
         - "Samenvoegen/Splitsen" button
         - Bulk selection actions

□ 9.4.2  Creëer process documents flow
         hooks/useProcessDocuments.ts
         - Select documents
         - Start AI processing
         - Track progress
         - Handle errors
```

### FASE 10: Bookings Page (Core Processor)

#### Subtaak 10.1: Split-Screen Layout
```
□ 10.1.1 Creëer bookings page layout
         app/(dashboard)/bookings/page.tsx
         - Split-screen: links form, rechts PDF
         - Resizable panels
         - Mobile responsive

□ 10.1.2 Implementeer resizable split pane
         components/bookings/split-pane.tsx
         - Draggable divider
         - Min/max widths
         - Collapse buttons

□ 10.1.3 Creëer bookings list sidebar
         components/bookings/bookings-sidebar.tsx
         - Filters: Te controleren, Concepten, In behandeling, etc.
         - Document list met preview
```

#### Subtaak 10.2: PDF Viewer
```
□ 10.2.1 Installeer PDF viewer dependencies
         npm install react-pdf pdfjs-dist

□ 10.2.2 Creëer PDF viewer component
         components/bookings/pdf-viewer.tsx
         - Page navigation
         - Zoom controls
         - Rotate
         - Download button

□ 10.2.3 Implementeer text selection & click-to-copy
         components/bookings/pdf-text-layer.tsx
         - Text selectie
         - Click on text -> copy naar actief veld
         - Highlight geselecteerde tekst

□ 10.2.4 Creëer PDF search functionaliteit
         components/bookings/pdf-search.tsx
         - Search in document
         - Highlight matches
         - Navigate between matches
```

#### Subtaak 10.3: Totaal Check Header
```
□ 10.3.1 Implementeer totaal check balk
         components/bookings/totals-bar.tsx
         - Totaal excl. btw (berekend)
         - Totaal btw (berekend)
         - Totaal incl. btw (totaal)
         - Verschil indicator (rood/groen)

□ 10.3.2 Real-time totaal berekening
         hooks/useBookingTotals.ts
         - Sum van regels
         - BTW berekening
         - Verschil detectie
```

#### Subtaak 10.4: Booking Form - Header Fields
```
□ 10.4.1 Creëer booking form container
         components/bookings/booking-form.tsx
         - Form state management
         - Validation
         - Auto-save

□ 10.4.2 Implementeer kopgegevens sectie
         components/bookings/header-fields.tsx
         Velden:
         - Administratie (read-only of dropdown)
         - Dagboek (dropdown)
         - Bedrag incl. btw (numeriek, read-only uit AI)
         - Datum (datepicker)
         - Boekjaar / Periode (auto-berekend, aanpasbaar)

□ 10.4.3 Implementeer relatie veld met autocomplete
         components/bookings/relation-field.tsx
         - Autocomplete dropdown
         - Search op naam, code, KVK
         - + button voor nieuwe relatie (modal)
         - Toon matched relatie info

□ 10.4.4 Implementeer overige header velden
         - Vervaldatum (datepicker, berekend)
         - Factuurnummer (tekst)
         - Betalingsconditie (dropdown)
         - Omschrijving (tekst)
         - Valuta (dropdown)
```

#### Subtaak 10.5: Booking Form - Invoice Lines
```
□ 10.5.1 Creëer invoice lines component
         components/bookings/invoice-lines.tsx
         - Dynamische lijst van regels
         - Add/remove regels
         - Drag & drop reorder

□ 10.5.2 Implementeer invoice line row
         components/bookings/invoice-line-row.tsx
         Velden per regel:
         - Grootboekrekening (dropdown/search)
         - Omschrijving (tekst)
         - Bedrag excl. BTW (numeriek)
         - Btw-code (dropdown)
         - Btw-bedrag (numeriek, berekend)
         - Kostenplaats (optioneel dropdown)
         - Kostendrager (optioneel dropdown)
         - Verwijder button

□ 10.5.3 Implementeer rule suggestions
         components/bookings/line-suggestions.tsx
         - AI suggestions highlighting
         - Confidence indicators
         - One-click accept

□ 10.5.4 Implementeer btw auto-berekening
         hooks/useVatCalculation.ts
         - Bereken btw o.b.v. code en bedrag
         - Update bij wijziging
```

#### Subtaak 10.6: Booking Actions
```
□ 10.6.1 Implementeer actie knoppen
         components/bookings/booking-actions.tsx
         - "Opslaan & goedkeuren" (disabled als verschil != 0)
         - "Opslaan als concept"
         - "Afwijzen/Overslaan"
         - "Volgende" / "Vorige" document

□ 10.6.2 Implementeer submit flow
         hooks/useBookingSubmit.ts
         - Validatie
         - Save to API
         - Status update
         - Navigate to next

□ 10.6.3 Implementeer keyboard shortcuts
         hooks/useBookingShortcuts.ts
         - Ctrl+S: Save
         - Ctrl+Enter: Submit
         - Arrow keys: Navigate regels
```

### FASE 11: Relation Management Modal

#### Subtaak 11.1: Relation Modal Structure
```
□ 11.1.1 Creëer relatie modal component
         components/relations/relation-modal.tsx
         - Tabs: Stamgegevens, Instellingen, Boekingsvoorstellen
         - Create/Edit mode

□ 11.1.2 Implementeer Tab 1: Stamgegevens
         components/relations/relation-master-data.tsx
         Velden:
         - Code (tekst)
         - Naam (verplicht)
         - KvK zoekbalk (auto-complete)
         - Adresregel 1 & 2
         - Postcode & Plaats
         - Land (dropdown)
         - E-mail, Telefoon
         - KvK-nummer, Btw-nummer
         - IBAN, BIC
         - Valuta, Betalingsconditie

□ 11.1.3 Implementeer KvK lookup integratie
         components/relations/kvk-lookup.tsx
         - Search field
         - Results dropdown
         - Auto-fill form fields

□ 11.1.4 Implementeer Tab 2: Instellingen
         components/relations/relation-settings.tsx
         - Scan en herken opties
         - Default grootboek
         - Default btw-code
```

#### Subtaak 11.2: Relation Prompt Tab (CRUCIAAL)
```
□ 11.2.1 Implementeer Tab 3: AI Prompt configuratie
         components/relations/relation-prompt.tsx

         Dit is CRUCIAAL voor de applicatie!

         Interface:
         - Tekst editor voor custom prompt
         - Variabelen helper panel
         - Preview van volledige prompt (incl. hiërarchie)
         - Test functie

□ 11.2.2 Creëer variabelen helper
         components/prompts/variables-helper.tsx
         Beschikbare variabelen:
         - {{relation_name}}
         - {{relation_code}}
         - {{relation_kvk}}
         - {{relation_vat}}
         - {{relation_iban}}
         - {{admin_name}}
         - {{ledger_accounts}} (lijst)
         - {{tax_codes}} (lijst)
         - {{payment_conditions}} (lijst)

□ 11.2.3 Implementeer prompt preview
         components/prompts/prompt-preview.tsx
         - Toon gecombineerde prompt
         - Highlight relatie-specifieke deel
         - Toon prioriteit indicatie
```

### FASE 12: Prompt Management System

#### Subtaak 12.1: System Prompt (Admin Only)
```
□ 12.1.1 Creëer system prompt beheer pagina
         app/(admin)/settings/system-prompt/page.tsx
         ALLEEN toegankelijk voor SUPER_ADMIN

□ 12.1.2 Implementeer system prompt editor
         components/admin/system-prompt-editor.tsx
         - Monaco editor voor grote prompt
         - Syntax highlighting
         - Variabelen autocomplete
         - Version history

□ 12.1.3 Definieer standaard variabelen
         lib/prompts/system-variables.ts
         Verplichte variabelen die ingevuld worden:
         - {{admin_name}} - Naam administratie
         - {{vat_codes}} - BTW codes JSON
         - {{ledger_accounts}} - Grootboekrekeningen JSON
         - {{payment_conditions}} - Betalingscondities JSON
         - {{noBTW}} - true/false
         - {{sbi_description}} - SBI omschrijving
         - {{journal_name}} - Dagboek naam
```

#### Subtaak 12.2: Klant (Tenant) Prompt
```
□ 12.2.1 Creëer tenant prompt beheer pagina
         app/(dashboard)/settings/tenant-prompt/page.tsx
         Toegankelijk voor TENANT_ADMIN

□ 12.2.2 Implementeer tenant prompt editor
         components/settings/tenant-prompt-editor.tsx
         - Eenvoudiger editor dan system prompt
         - Variabelen helper
         - Instructies over prioriteit

         Tekst uitleg:
         "Deze prompt wordt toegevoegd aan de system prompt.
          Bij conflicten heeft deze prompt voorrang op de system prompt,
          maar administratie- en relatie-prompts hebben weer voorrang op deze prompt."
```

#### Subtaak 12.3: Administratie Prompt
```
□ 12.3.1 Voeg prompt tab toe aan administratie settings
         app/(dashboard)/administrations/[id]/settings/page.tsx

□ 12.3.2 Implementeer administratie prompt editor
         components/administrations/admin-prompt-editor.tsx
         - Prompt tekst veld
         - Variabelen helper
         - Preview met hiërarchie

□ 12.3.3 Documenteer prioriteit
         "Deze prompt heeft voorrang op de klant prompt en system prompt.
          Alleen relatie-specifieke prompts hebben voorrang op deze prompt."
```

#### Subtaak 12.4: Prompt Composition Engine
```
□ 12.4.1 Creëer prompt composer service
         lib/services/prompt-composer.service.ts

         Logica:
         1. Start met system prompt
         2. Voeg klant prompt toe (met prioriteit marker)
         3. Voeg administratie prompt toe (met prioriteit marker)
         4. Voeg relatie prompt toe (indien gevonden, met prioriteit marker)
         5. Vul alle variabelen in

□ 12.4.2 Implementeer variabelen substitutie
         lib/services/prompt-variables.service.ts
         - Parse {{variable}} syntax
         - Replace met actual waarden
         - Handle missing variables

□ 12.4.3 Implementeer prioriteit documentatie in prompt
         De samengestelde prompt moet bevatten:

         """
         [SYSTEM INSTRUCTIES - BASIS]
         {system_prompt}

         [KLANT-SPECIFIEKE INSTRUCTIES]
         Prioriteit: Deze instructies hebben voorrang op de basis instructies
                    wanneer er sprake is van tegenstrijdigheid.
         {tenant_prompt}

         [ADMINISTRATIE-SPECIFIEKE INSTRUCTIES]
         Prioriteit: Deze instructies hebben voorrang op de klant-instructies
                    wanneer er sprake is van tegenstrijdigheid.
         {administration_prompt}

         [RELATIE-SPECIFIEKE INSTRUCTIES]
         Prioriteit: HOOGSTE - Deze instructies hebben voorrang op alle andere
                    instructies wanneer er sprake is van tegenstrijdigheid.
         {relation_prompt}
         """

□ 12.4.4 Unit tests voor prompt composition
         tests/services/prompt-composer.test.ts
```

### FASE 13: Authorization Page

#### Subtaak 13.1: Authorization Queue
```
□ 13.1.1 Creëer autorisatie pagina
         app/(dashboard)/authorizations/page.tsx

□ 13.1.2 Implementeer autorisatie queue lijst
         components/authorizations/auth-queue.tsx
         - Filter op status
         - Sorteer op datum, bedrag
         - Toon key info: relatie, bedrag, aanvrager

□ 13.1.3 Implementeer autorisatie detail view
         components/authorizations/auth-detail.tsx
         - Booking preview
         - PDF viewer
         - Approve/Reject buttons
         - Comment veld

□ 13.1.4 Implementeer bulk autorisatie
         components/authorizations/bulk-auth.tsx
         - Select multiple
         - Bulk approve
         - Bulk reject with comment
```

### FASE 14: Archive Page

#### Subtaak 14.1: Archive Implementation
```
□ 14.1.1 Creëer archief pagina
         app/(dashboard)/archive/page.tsx

□ 14.1.2 Implementeer archief zoek/filter
         components/archive/archive-filters.tsx
         - Datum range
         - Relatie
         - Bedrag range
         - Status
         - Factuurnummer
         - Full-text search

□ 14.1.3 Implementeer archief lijst
         components/archive/archive-list.tsx
         - Paginated results
         - Sorteerbaar
         - Quick view on hover

□ 14.1.4 Implementeer document detail view
         components/archive/archive-detail.tsx
         - Volledige booking info
         - PDF viewer
         - Audit trail
         - Download options
```

### FASE 15: Administration (Beheer) Pages

#### Subtaak 15.1: Master Data Management
```
□ 15.1.1 Creëer beheer dropdown menu
         components/layout/admin-menu.tsx
         Items:
         - Grootboekrekeningen
         - BTW-codes
         - Kostenplaatsen
         - Kostendragers
         - Valuta
         - Betalingscondities
         - Relaties
         - Dagboeken

□ 15.1.2 Creëer grootboekrekeningen beheer
         app/(dashboard)/admin/ledger-accounts/page.tsx
         - CRUD tabel
         - Import/sync van boekhoudpakket
         - Bulk edit

□ 15.1.3 Creëer btw-codes beheer
         app/(dashboard)/admin/tax-codes/page.tsx

□ 15.1.4 Creëer kostenplaatsen beheer
         app/(dashboard)/admin/cost-centers/page.tsx

□ 15.1.5 Creëer betalingscondities beheer
         app/(dashboard)/admin/payment-conditions/page.tsx

□ 15.1.6 Creëer relaties beheer
         app/(dashboard)/admin/relations/page.tsx
         - Uitgebreide lijst
         - Bulk import/export
         - Merge duplicates
```

---

## 5. AI Integratie

### FASE 16: AI Service Implementation

#### Subtaak 16.1: AI Service Setup
```
□ 16.1.1 Creëer AI service base class
         lib/services/ai/ai-service.ts
         - Abstract interface
         - Provider agnostic

□ 16.1.2 Implementeer OpenRouter provider
         lib/services/ai/providers/openrouter.provider.ts
         - API client setup
         - Authentication
         - Error handling
         - Rate limiting

□ 16.1.3 Implementeer Google Gemini provider
         lib/services/ai/providers/gemini.provider.ts
         - Gemini 2.5 Pro configuratie
         - Vision capabilities voor afbeeldingen
         - PDF verwerking

□ 16.1.4 Creëer provider factory
         lib/services/ai/ai-provider-factory.ts
         - Select provider based on config
         - Fallback strategy
```

#### Subtaak 16.2: Document Processing Pipeline

```
□ 16.2.1 Creëer document processing service
         lib/services/ai/document-processor.service.ts

         Pipeline stappen:
         1. Document ophalen van storage
         2. Converteren naar base64 (voor vision API)
         3. Stap 1: Relatie extractie (simpel model)
         4. Relatie lookup in database
         5. Prompt samenstellen met hiërarchie
         6. Stap 2: Volledige verwerking (Gemini 2.5 Pro)
         7. Response validatie
         8. Opslaan resultaat

□ 16.2.2 Implementeer Step 1: Relation Extraction
         lib/services/ai/relation-extractor.service.ts

         Simpele prompt:
         "Analyseer dit document en extraheer ALLEEN de naam van de verkoper/leverancier.
          Geef het antwoord in JSON format: { "seller_name": "..." }"

         Gebruik goedkoop/snel model (bijv. gemini-1.5-flash)

□ 16.2.3 Implementeer relation matching
         lib/services/ai/relation-matcher.service.ts
         - Fuzzy match op naam
         - Match op KVK/BTW indien aanwezig
         - Return matched relation of null

□ 16.2.4 Implementeer Step 2: Full Processing
         lib/services/ai/full-processor.service.ts
         - Bouw volledige prompt (met hiërarchie)
         - Stuur naar Gemini 2.5 Pro
         - Parse JSON response
         - Valideer tegen schema
```

#### Subtaak 16.3: AI Response Handling
```
□ 16.3.1 Definieer AI response types
         types/ai-response.ts
         - Match JSON_SCHEMA uit system prompt
         - TypeScript interfaces

□ 16.3.2 Implementeer response validator
         lib/services/ai/response-validator.service.ts
         - JSON schema validation
         - Business rules validation
         - Totals check

□ 16.3.3 Implementeer response mapper
         lib/services/ai/response-mapper.service.ts
         - Map AI response naar Booking model
         - Map relatie naar database entity
         - Map grootboek/btw codes naar entities

□ 16.3.4 Error handling & retry logic
         lib/services/ai/error-handler.service.ts
         - Parse errors
         - Validation errors
         - Retry with adjusted prompt
```

#### Subtaak 16.4: Background Job Processing
```
□ 16.4.1 Setup BullMQ voor job queue
         npm install bullmq ioredis

□ 16.4.2 Creëer document processing job
         lib/jobs/process-document.job.ts
         - Add to queue on upload
         - Process in background
         - Update document status

□ 16.4.3 Creëer job worker
         lib/workers/document-processor.worker.ts
         - Consume jobs from queue
         - Concurrency control
         - Error handling

□ 16.4.4 Implementeer job status tracking
         lib/services/job-status.service.ts
         - Real-time status updates
         - WebSocket notifications

□ 16.4.5 API endpoints voor job status
         app/api/jobs/[id]/route.ts
         app/api/jobs/[id]/status/route.ts
```

---

## 6. Boekhoudpakket Integraties

### FASE 17: Integration Framework

#### Subtaak 17.1: Integration Base
```
□ 17.1.1 Creëer integration interface
         lib/integrations/accounting-system.interface.ts

         interface AccountingSystemIntegration {
           // Authentication
           authenticate(): Promise<AuthResult>
           refreshToken(): Promise<AuthResult>

           // Master Data Sync
           syncAdministrations(): Promise<Administration[]>
           syncLedgerAccounts(adminId: string): Promise<LedgerAccount[]>
           syncTaxCodes(adminId: string): Promise<TaxCode[]>
           syncPaymentConditions(adminId: string): Promise<PaymentCondition[]>
           syncRelations(adminId: string): Promise<Relation[]>

           // Export
           exportBooking(booking: Booking): Promise<ExportResult>

           // Status
           getConnectionStatus(): Promise<ConnectionStatus>
         }

□ 17.1.2 Creëer integration factory
         lib/integrations/integration-factory.ts
         - Return correct provider based on type

□ 17.1.3 Creëer OAuth helper service
         lib/integrations/oauth.service.ts
         - OAuth 2.0 flow
         - Token storage (encrypted)
         - Token refresh
```

#### Subtaak 17.2: Exact Online Integration
```
□ 17.2.1 Implementeer Exact Online client
         lib/integrations/exact/exact-client.ts
         - API base URL
         - Authentication headers
         - Request helpers

□ 17.2.2 Implementeer Exact OAuth flow
         lib/integrations/exact/exact-auth.ts
         - Authorization URL
         - Token exchange
         - Refresh token flow

         OAuth endpoints:
         - /api/integrations/exact/authorize
         - /api/integrations/exact/callback

□ 17.2.3 Implementeer master data sync
         lib/integrations/exact/exact-sync.service.ts

         Endpoints:
         - GET /api/v1/{division}/crm/Accounts (Relaties)
         - GET /api/v1/{division}/financial/GLAccounts (Grootboek)
         - GET /api/v1/{division}/vat/VATCodes (BTW codes)
         - GET /api/v1/{division}/settings/Divisions (Administraties)

□ 17.2.4 Implementeer booking export
         lib/integrations/exact/exact-export.service.ts

         POST /api/v1/{division}/salesentry/SalesEntries
         POST /api/v1/{division}/purchaseentry/PurchaseEntries

□ 17.2.5 Creëer Exact-specifieke field mappings
         lib/integrations/exact/exact-mappings.ts
```

#### Subtaak 17.3: Twinfield Integration
```
□ 17.3.1 Implementeer Twinfield client
         lib/integrations/twinfield/twinfield-client.ts
         - SOAP/REST client
         - Authentication

□ 17.3.2 Implementeer Twinfield OAuth
         lib/integrations/twinfield/twinfield-auth.ts

□ 17.3.3 Implementeer master data sync
         lib/integrations/twinfield/twinfield-sync.service.ts

□ 17.3.4 Implementeer booking export
         lib/integrations/twinfield/twinfield-export.service.ts

□ 17.3.5 API endpoints
         app/api/integrations/twinfield/authorize/route.ts
         app/api/integrations/twinfield/callback/route.ts
         app/api/integrations/twinfield/sync/route.ts
```

#### Subtaak 17.4: E-Boekhouden Integration
```
□ 17.4.1 Implementeer E-Boekhouden client
         lib/integrations/eboekhouden/eboekhouden-client.ts

□ 17.4.2 Implementeer authenticatie
         lib/integrations/eboekhouden/eboekhouden-auth.ts
         - API key based

□ 17.4.3 Implementeer master data sync
         lib/integrations/eboekhouden/eboekhouden-sync.service.ts

□ 17.4.4 Implementeer booking export
         lib/integrations/eboekhouden/eboekhouden-export.service.ts

□ 17.4.5 API endpoints
         app/api/integrations/eboekhouden/connect/route.ts
         app/api/integrations/eboekhouden/sync/route.ts
```

#### Subtaak 17.5: Integration UI
```
□ 17.5.1 Creëer integratie settings pagina
         app/(dashboard)/settings/integrations/page.tsx

□ 17.5.2 Implementeer connection wizard
         components/integrations/connection-wizard.tsx
         - Select accounting system
         - OAuth flow
         - Test connection
         - Initial sync

□ 17.5.3 Implementeer sync status dashboard
         components/integrations/sync-status.tsx
         - Last sync time
         - Sync errors
         - Manual sync button

□ 17.5.4 Implementeer sync scheduling
         lib/services/sync-scheduler.service.ts
         - Automatic daily sync
         - Configurable schedule
```

---

## 7. Import/Export Functionaliteit

### FASE 18: Data Import

#### Subtaak 18.1: Import Framework
```
□ 18.1.1 Creëer import service base
         lib/services/import/import.service.ts

         interface ImportService {
           validateFile(file: File): Promise<ValidationResult>
           parseFile(file: File): Promise<ParsedData>
           mapToEntities(data: ParsedData): Promise<MappedEntities>
           import(entities: MappedEntities): Promise<ImportResult>
         }

□ 18.1.2 Creëer import job voor async verwerking
         lib/jobs/import.job.ts
```

#### Subtaak 18.2: Zenvoices Import
```
□ 18.2.1 Analyseer Zenvoices export format
         - XML/JSON structuur
         - Veld mappings

□ 18.2.2 Implementeer Zenvoices parser
         lib/services/import/zenvoices-parser.ts

□ 18.2.3 Implementeer Zenvoices mapper
         lib/services/import/zenvoices-mapper.ts
         - Map naar Document model
         - Map naar Booking model
         - Map naar Relation model

□ 18.2.4 Creëer Zenvoices import wizard
         components/import/zenvoices-import.tsx
```

#### Subtaak 18.3: Basecone Import
```
□ 18.3.1 Analyseer Basecone export format

□ 18.3.2 Implementeer Basecone parser
         lib/services/import/basecone-parser.ts

□ 18.3.3 Implementeer Basecone mapper
         lib/services/import/basecone-mapper.ts

□ 18.3.4 Creëer Basecone import wizard
         components/import/basecone-import.tsx
```

#### Subtaak 18.4: Generic CSV/Excel Import
```
□ 18.4.1 Implementeer CSV parser
         lib/services/import/csv-parser.ts
         npm install papaparse

□ 18.4.2 Implementeer Excel parser
         lib/services/import/excel-parser.ts
         npm install xlsx

□ 18.4.3 Creëer column mapping interface
         components/import/column-mapper.tsx
         - Auto-detect columns
         - Manual mapping
         - Preview data

□ 18.4.4 Creëer generic import wizard
         components/import/generic-import.tsx
```

#### Subtaak 18.5: Document Archive Import
```
□ 18.5.1 Implementeer bulk PDF import
         lib/services/import/pdf-bulk-import.ts
         - ZIP file upload
         - Extract PDFs
         - Match met booking data

□ 18.5.2 Creëer PDF archive import wizard
         components/import/pdf-archive-import.tsx
         - Upload ZIP
         - Mapping rules
         - Preview matches
```

#### Subtaak 18.6: Import UI
```
□ 18.6.1 Creëer import pagina
         app/(dashboard)/import/page.tsx

□ 18.6.2 Implementeer import source selector
         components/import/source-selector.tsx
         - Zenvoices
         - Basecone
         - Exact Online export
         - Yuki
         - Generic CSV/Excel

□ 18.6.3 Implementeer import progress tracker
         components/import/import-progress.tsx
         - Progress bar
         - Errors/warnings
         - Summary

□ 18.6.4 API endpoints
         app/api/import/upload/route.ts
         app/api/import/[jobId]/status/route.ts
         app/api/import/[jobId]/confirm/route.ts
```

### FASE 19: Data Export

#### Subtaak 19.1: Export Service
```
□ 19.1.1 Creëer export service
         lib/services/export/export.service.ts

□ 19.1.2 Implementeer PDF export
         lib/services/export/pdf-export.ts
         - Single document download
         - Bulk download (ZIP)

□ 19.1.3 Implementeer Excel export
         lib/services/export/excel-export.ts
         - Bookings export
         - Archive export

□ 19.1.4 Implementeer CSV export
         lib/services/export/csv-export.ts
```

#### Subtaak 19.2: Accounting Export
```
□ 19.2.1 Implementeer accounting export service
         lib/services/export/accounting-export.service.ts
         - Queue bookings for export
         - Send to accounting system
         - Handle errors
         - Update status

□ 19.2.2 Implementeer export scheduler
         lib/jobs/accounting-export.job.ts
         - Batch export
         - Retry failed exports

□ 19.2.3 API endpoints
         app/api/export/accounting/route.ts
         app/api/export/accounting/[id]/retry/route.ts
```

---

## 8. Security & Authentication

### FASE 20: Security Implementation

#### Subtaak 20.1: Authentication Enhancements
```
□ 20.1.1 Implementeer two-factor authentication
         lib/auth/2fa.service.ts
         - TOTP (Google Authenticator)
         - SMS backup (optioneel)

□ 20.1.2 Implementeer password policies
         lib/auth/password-policy.ts
         - Minimum length
         - Complexity requirements
         - Password history

□ 20.1.3 Implementeer session management
         lib/auth/session.service.ts
         - Active sessions list
         - Remote logout
         - Session timeout
```

#### Subtaak 20.2: Authorization & Access Control
```
□ 20.2.1 Implementeer permission system
         lib/auth/permissions.ts

         Permissions:
         - documents:read, documents:write, documents:delete
         - bookings:read, bookings:write, bookings:approve
         - relations:read, relations:write
         - settings:read, settings:write
         - admin:system_prompt (SUPER_ADMIN only)

□ 20.2.2 Implementeer permission middleware
         middleware/permission.middleware.ts

□ 20.2.3 Implementeer row-level security
         lib/prisma/extensions/rls.ts
         - Tenant isolation
         - Administration isolation
```

#### Subtaak 20.3: Audit Logging
```
□ 20.3.1 Creëer audit log model
         model AuditLog {
           id            String   @id @default(cuid())
           userId        String
           action        String   // CREATE, UPDATE, DELETE, VIEW
           entityType    String   // Document, Booking, Relation
           entityId      String
           changes       Json?    // Before/after values
           ipAddress     String?
           userAgent     String?
           createdAt     DateTime @default(now())
         }

□ 20.3.2 Implementeer audit service
         lib/services/audit.service.ts
         - Log all data changes
         - Log sensitive actions

□ 20.3.3 Creëer audit log viewer
         components/admin/audit-log-viewer.tsx
```

#### Subtaak 20.4: Data Protection
```
□ 20.4.1 Implementeer encryption at rest
         lib/security/encryption.ts
         - Encrypt sensitive fields
         - Key management

□ 20.4.2 Implementeer data retention policies
         lib/services/data-retention.service.ts
         - Auto-delete old documents
         - Archive policies

□ 20.4.3 Implementeer GDPR compliance features
         lib/services/gdpr.service.ts
         - Data export
         - Data deletion
         - Consent management
```

---

## Samenvatting: Totaal Aantal Subtaken

| Fase | Beschrijving | Aantal Subtaken |
|------|--------------|-----------------|
| 1 | Project Setup | 15 |
| 2 | Multi-Tenant Architecture | 15 |
| 3 | Master Data Models | 17 |
| 4 | Document Management | 14 |
| 5 | Booking Management | 13 |
| 6 | Journal Management | 3 |
| 7 | Core UI Components | 10 |
| 8 | Dashboard Page | 5 |
| 9 | Upload & Inbox Page | 12 |
| 10 | Bookings Page | 20 |
| 11 | Relation Management | 6 |
| 12 | Prompt Management | 12 |
| 13 | Authorization Page | 4 |
| 14 | Archive Page | 4 |
| 15 | Administration Pages | 6 |
| 16 | AI Service Implementation | 17 |
| 17 | Integration Framework | 20 |
| 18 | Data Import | 18 |
| 19 | Data Export | 7 |
| 20 | Security | 12 |
| **TOTAAL** | | **~230 subtaken** |

---

## Prioritering & Volgorde

### Sprint 1: Foundation (Week 1-2)
- Fase 1: Project Setup
- Fase 2.1-2.2: Tenant & User models
- Fase 7.1-7.2: Layout & UI components

### Sprint 2: Core Data Models (Week 3-4)
- Fase 2.3: Administration model
- Fase 3: All master data models
- Fase 6: Journal model

### Sprint 3: Document Processing (Week 5-6)
- Fase 4: Document management
- Fase 8: Dashboard
- Fase 9: Inbox page

### Sprint 4: AI Integration (Week 7-8)
- Fase 16: Complete AI service
- Fase 12: Prompt management system

### Sprint 5: Booking Flow (Week 9-10)
- Fase 5: Booking management
- Fase 10: Bookings page (split-screen)
- Fase 11: Relation modal

### Sprint 6: Authorization & Archive (Week 11-12)
- Fase 13: Authorization page
- Fase 14: Archive page

### Sprint 7: Integrations (Week 13-14)
- Fase 17: Accounting system integrations

### Sprint 8: Import/Export & Polish (Week 15-16)
- Fase 18: Import functionality
- Fase 19: Export functionality
- Fase 15: Administration pages

### Sprint 9: Security & Launch (Week 17-18)
- Fase 20: Security implementation
- Testing & bug fixes
- Documentation

---

## Technische Notities

### Database Indexering
Zorg voor indexes op:
- `Document.administrationId, status`
- `Booking.administrationId, status`
- `Relation.administrationId, searchName`
- `AuditLog.createdAt, entityType`

### Caching Strategie
- Redis voor session data
- Redis voor job queue
- React Query voor client-side caching
- CDN voor statische assets

### Error Handling
- Sentry voor error tracking
- Structured logging
- User-friendly error messages

### Testing Strategy
- Unit tests: Jest
- Integration tests: Playwright
- API tests: Supertest
- E2E tests: Cypress

---

*Dit plan is ontworpen om door kleinere AI-modellen stap voor stap uitgevoerd te worden. Elke subtaak is concreet, afgebakend en onafhankelijk uitvoerbaar.*
