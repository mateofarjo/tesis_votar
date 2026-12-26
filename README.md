# Vot.Ar Blockchain

Sistema de voto electrónico con **voto anónimo verificable**: la identidad del votante se valida con biometría, pero el voto se registra en un contrato inteligente de Ethereum sin ningún dato que lo vincule a la persona. Proyecto de tesis de la Licenciatura en Sistemas de Información.

🔗 **Demo:** [votar-blockchain.vercel.app](https://votar-blockchain.vercel.app) · 🇬🇧 [English version](README.en.md)

## El problema

Un sistema de voto digital tiene que resolver dos cosas que chocan entre sí: saber **quién** vota (para que cada persona vote una sola vez) y no saber **qué** votó cada uno. Vot.Ar separa las dos partes:

1. **Identidad:** el votante se registra con DNI y verificación biométrica (KYC + prueba de vida). En la base solo se guardan hashes SHA-256, nunca el DNI en claro.
2. **Voto:** el sistema le entrega un token firmado con **firma ciega RSA**, así la autoridad firma el token sin poder ver su contenido. El contrato verifica la firma on-chain y marca el token como usado, lo que impide el doble voto sin saber de quién es.

## Cómo funciona

```
Votante ──► /registro ──► Veriff o Didit (DNI + biometría) ──► webhook ──► PostgreSQL (solo hashes)
   │
   ├──► /api/generar-token ──► token de un solo uso firmado con firma ciega RSA
   │
   └──► /votar ──► /api/voto ──► VotacionContract (Sepolia)
                                   ├─ verifica la firma RSA (precompile modexp)
                                   ├─ rechaza tokens repetidos
                                   └─ suma el voto y emite VotoEmitido

Autoridad electoral ──► /admin ──► abrir y cerrar la urna on-chain
Cualquiera ──► /resultados ──► resultados leídos del contrato
```

## Funcionalidades

- Registro con verificación de identidad y prueba de vida, con dos proveedores intercambiables (**Veriff** o **Didit**) detrás de un adaptador común.
- Tokens de voto de un solo uso con vencimiento configurable y firma ciega RSA de 2048 bits.
- Contrato `VotacionContract` en Solidity: urna con estados (cerrada, abierta, finalizada), control de doble voto y verificación de firma sin exponer identidad.
- Panel de la autoridad electoral para abrir y cerrar la urna.
- Resultados en tiempo real leídos de la blockchain.
- Registro de auditoría, límite de intentos por IP y sesiones con roles (votante y autoridad).

## Stack

| Capa | Tecnologías |
|---|---|
| Frontend y API | Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS |
| Autenticación | NextAuth.js |
| Base de datos | PostgreSQL, Prisma |
| Blockchain | Solidity 0.8.20, Hardhat, OpenZeppelin, ethers.js v6, red de pruebas Sepolia |
| Identidad | Veriff / Didit (KYC y liveness) |
| Criptografía | Firma ciega RSA (`blind-signatures`), SHA-256 |
| Tests | Hardhat (contrato), Jest (firma ciega) |

## Estructura

```
app/                 páginas (registro, votar, resultados, admin) y rutas de API
contracts/           contrato VotacionContract.sol y script de deploy
lib/                 firma ciega, conexión al contrato, auth, auditoría, rate limit
lib/identity-verification/   adaptadores de Veriff y Didit
prisma/              esquema y migraciones
test/                tests del contrato
deployments/         direcciones de los contratos desplegados (local y Sepolia)
```

## Cómo correrlo en local

Requisitos: Node.js 18+, npm y Docker.

**Opción rápida (Windows, sin cuentas externas):** el script levanta PostgreSQL con Docker, genera las claves RSA, escribe `.env.local`, corre las migraciones, inicia un nodo Hardhat y despliega el contrato.

```bash
npm install
npm run setup:local
npm run dev
```

**Opción manual:**

```bash
npm install
cp .env.example .env.local      # completar los valores
docker compose up -d            # PostgreSQL
npm run generate:keys           # claves RSA para la firma ciega
npx prisma migrate deploy
npx hardhat node                # en otra terminal
npm run deploy:local
npm run dev
```

La app queda en http://localhost:3000. En local se puede simular la respuesta del proveedor de identidad con `POST /api/test/trigger-veriff`.

### Tests

```bash
npm run test:contracts   # contrato inteligente
npm run test:unit        # firma ciega
```

## Autores

Mateo Farjo y [JuliErre](https://github.com/JuliErre).
