# Testing Guide

This guide covers everything you need to write, run, and extend tests for the
`@veritix/contract-sdk`. It is structured around the two test tiers used in
this project—**unit tests** (fast, fully mocked, no network) and **integration
tests** (live Stellar testnet)—and explains the shared utilities that make both
tiers easy to write.

---

## Table of Contents

1. [Test Layout](#1-test-layout)
2. [Running Tests](#2-running-tests)
3. [Unit Test Setup](#3-unit-test-setup)
   - [3.1 createMockServer](#31-createmockserver)
   - [3.2 createMockConfig](#32-createmockconfig)
   - [3.3 createMockClient](#33-createmockclient)
   - [3.4 createMockKeypair](#34-createmockkeypair)
   - [3.5 Complete unit test example](#35-complete-unit-test-example)
4. [Mocking Soroban RPC with jest.spyOn](#4-mocking-soroban-rpc-with-jestspyon)
5. [XDR Fixture Pattern](#5-xdr-fixture-pattern)
   - [5.1 Why fixtures?](#51-why-fixtures)
   - [5.2 Anatomy of a fixture file](#52-anatomy-of-a-fixture-file)
   - [5.3 Using fixtures in a test](#53-using-fixtures-in-a-test)
   - [5.4 Capturing new fixtures from the network](#54-capturing-new-fixtures-from-the-network)
6. [Integration Test Setup](#6-integration-test-setup)
   - [6.1 Required environment variables](#61-required-environment-variables)
   - [6.2 Funding test accounts with Friendbot](#62-funding-test-accounts-with-friendbot)
   - [6.3 Writing an integration test](#63-writing-an-integration-test)
   - [6.4 Graceful skip when env is missing](#64-graceful-skip-when-env-is-missing)
7. [Coverage Thresholds](#7-coverage-thresholds)
8. [Troubleshooting](#8-troubleshooting)

---

## 1. Test Layout

```
tests/
├── helpers/
│   ├── mocks.ts          # Factory helpers: createMockClient, createMockServer, etc.
│   └── env.ts            # requireEnv() — safe env var reader used by integration tests
├── fixtures/
│   ├── escrow.xdr.ts     # ScVal fixtures for EscrowRecord parser tests
│   └── dispute.xdr.ts    # ScVal fixtures for DisputeRecord, SplitRecord, RecurringRecord
├── integration/
│   ├── ticket-purchase.integration.test.ts
│   └── dispute-flow.integration.test.ts
├── utils/
│   ├── errors.test.ts
│   ├── format.test.ts
│   ├── network.test.ts
│   ├── parsers.test.ts
│   ├── scval.test.ts
│   └── transaction.test.ts
├── client.test.ts
├── escrow.test.ts
├── dispute.test.ts
├── token.test.ts
├── splitter.test.ts
├── recurring.test.ts
├── batch.test.ts
└── admin.test.ts
```

Jest is configured in two separate config files:

| Config file | Matches | Purpose |
|---|---|---|
| `jest.config.ts` | `**/*.test.ts` | Unit tests — fast, no network |
| `jest.integration.config.ts` | `**/*.integration.test.ts` | Integration tests — live testnet |

---

## 2. Running Tests

```bash
# Run all unit tests
npm test

# Run only unit tests (explicit pattern, same result)
npm run test:unit

# Run integration tests (requires env vars — see section 6)
npm run test:integration

# Run unit tests with coverage report
npm test -- --coverage

# Run a single test file
npm test -- tests/escrow.test.ts

# Run tests matching a name pattern
npm test -- --testNamePattern="createEscrow"

# Watch mode during development
npm test -- --watch
```

> **Note:** Both `npm test` and `npm run test:unit` use `--runInBand` (serial
> execution). This is intentional — many tests share module-level mock state
> and parallelisation causes flaky results.

---

## 3. Unit Test Setup

All unit test helpers live in `tests/helpers/mocks.ts`. Import from there
instead of hand-rolling mocks in individual files — this keeps tests short and
ensures mock behaviour is consistent across the suite.

```ts
import {
  createMockClient,
  createMockServer,
  createMockConfig,
  createMockKeypair,
} from '../helpers/mocks';
```

### 3.1 createMockServer

```ts
export function createMockServer(
  overrides: Record<string, jest.Mock> = {}
): jest.Mocked<any>
```

Returns a plain object whose keys mirror the `SorobanRpc.Server` methods used
by the SDK. Each method is a `jest.fn()` pre-configured with a sensible
resolved value:

| Method | Default resolved value |
|---|---|
| `getLatestLedger` | `{ sequence: 1000 }` |
| `simulateTransaction` | `{ result: null }` |
| `sendTransaction` | `{ hash: 'mock-hash', status: 'PENDING' }` |
| `getTransaction` | `{ status: 'SUCCESS', ledger: 1000 }` |

Pass `overrides` to replace any of these defaults:

```ts
const mockServer = createMockServer({
  simulateTransaction: jest.fn().mockResolvedValue({
    result: { retval: myScVal },
  }),
});
```

Because the return value is a plain object (not a real `SorobanRpc.Server`
instance), you can attach it directly to a client via `(client as any).server`.

### 3.2 createMockConfig

```ts
export function createMockConfig(
  overrides: Partial<NetworkConfig> = {}
): NetworkConfig
```

Returns a `NetworkConfig` pointing at Stellar testnet with a deterministic
fake contract ID (`CAAAA…SC4`). Use `overrides` to swap individual fields:

```ts
const config = createMockConfig({ network: 'mainnet' });
```

### 3.3 createMockClient

```ts
export function createMockClient(
  overrides: Record<string, jest.Mock> = {}
): VeriTixClient
```

The most commonly used helper. Returns a fully constructed `VeriTixClient`
with:

- its internal `server` replaced by a `createMockServer(overrides)` instance,
- `connected` set to `true`, and
- `ledgerCache` pre-populated with `{ sequence: 1000, fetchedAt: Date.now() }`.

This means you can call any module method on the returned client without
needing to call `connect()` first, and no real network requests will be made.

```ts
const client = createMockClient();

// Override one method while keeping the rest as defaults
const client = createMockClient({
  simulateTransaction: jest.fn().mockResolvedValue({
    result: { retval: myScVal },
  }),
});
```

To assert on mock calls after the fact, grab the server reference:

```ts
const client = createMockClient();
const server = (client as any).server as jest.Mocked<any>;

await client.escrow.getEscrow(1n);

expect(server.simulateTransaction).toHaveBeenCalledTimes(1);
```

### 3.4 createMockKeypair

```ts
export function createMockKeypair(): Keypair
```

Returns a `Keypair` derived from a fixed test secret. The public key is always
identical across test runs, so you can hard-code assertions against it:

```ts
const keypair = createMockKeypair();
console.log(keypair.publicKey()); // always the same G… address
```

> **Warning:** This keypair is committed to the repository and must **never**
> be funded or used on a real network.

### 3.5 Complete unit test example

```ts
// tests/escrow.test.ts (excerpt)
import { xdr, nativeToScVal } from '@stellar/stellar-sdk';
import { createMockClient } from './helpers/mocks';
import { makeEscrowScVal } from './fixtures/escrow.xdr';

afterEach(() => {
  jest.restoreAllMocks();
});

describe('EscrowModule.getEscrow', () => {
  it('returns a parsed EscrowRecord on success', async () => {
    const escrowScVal = makeEscrowScVal({ id: 42n, amount: 5_000_000n });

    const client = createMockClient({
      simulateTransaction: jest.fn().mockResolvedValue({
        result: { retval: escrowScVal },
      }),
    });

    const record = await client.escrow.getEscrow(42n);

    expect(record).not.toBeNull();
    expect(record!.id).toBe(42n);
    expect(record!.amount).toBe(5_000_000n);
  });

  it('returns null when the contract returns void', async () => {
    const client = createMockClient({
      simulateTransaction: jest.fn().mockResolvedValue({
        result: { retval: xdr.ScVal.scvVoid() },
      }),
    });

    const record = await client.escrow.getEscrow(99n);
    expect(record).toBeNull();
  });
});
```

---
