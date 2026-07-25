# Deprecated Symbols

This document is the canonical registry of deprecated symbols in the
`@veritix/contract-sdk`. Each entry explains what was deprecated, why, its
replacement, and the version in which it will be removed.

> See [CHANGELOG.md](../CHANGELOG.md) for the full release history.

---

## Summary table

| Symbol | Kind | File | Deprecated since | Replacement | Target removal |
|--------|------|------|-----------------|-------------|---------------|
| `estimateFee` | function | `src/utils/transaction.ts` | 0.1.x | `VeriTixClient.simulate()` | **0.2.0** |
| `server` param of `buildContractCall` | parameter | `src/utils/transaction.ts` | 0.1.x | _(remove from call-sites)_ | **0.2.0** |
| `BurnParams` | interface | `src/modules/token.ts` | 0.1.x | Pass `bigint` directly to `burn()` | **0.2.0** |
| `allowance()` inline RPC logic | internal pattern | `src/modules/token.ts` | 0.1.x | `simulateRead()` helper | **0.2.0** |

---

## Detailed entries

### `estimateFee` — `src/utils/transaction.ts`

**Kind:** exported function  
**Deprecated since:** 0.1.x  
**Target removal:** 0.2.0

#### Why

`estimateFee` contains a bug: `server.simulateTransaction(tx)` is called before
the local variable `tx` is assigned (i.e. before `buildContractCall` is
awaited). This causes a `ReferenceError` at runtime on any JavaScript engine
that performs a temporal dead zone check on `const`/`let` bindings.

#### Migration

Use `VeriTixClient.simulate()` to obtain a fee estimate without submitting a
transaction. `simulate()` uses the same Soroban RPC path but does not have the
ordering bug.

```ts
// ❌ Old — do NOT use (runtime ReferenceError):
import { estimateFee } from '@veritix/contract-sdk/utils/transaction';

const estimate = await estimateFee(
  server,
  contractId,
  networkPassphrase,
  'transfer',
  [fromScVal, toScVal, amountScVal],
);
console.log(`Estimated fee: ${estimate.feeXLM} XLM`);

// ✅ New — use VeriTixClient.simulate():
const result = await client.simulate('transfer', [fromScVal, toScVal, amountScVal]);
console.log(`Estimated fee: ${result.estimatedFee} stroops`);
```

---

### `server` parameter of `buildContractCall` — `src/utils/transaction.ts`

**Kind:** function parameter  
**Deprecated since:** 0.1.x  
**Target removal:** 0.2.0

#### Why

The `server` parameter of `buildContractCall` is immediately discarded inside
the function body with `void server;`. The server instance is not needed at
transaction build time — the caller is responsible for loading the source
account before calling this function. Keeping the unused parameter in the
public signature is misleading and generates lint warnings.

In 0.2.0 the parameter will be removed entirely, shortening the call signature
to:

```ts
buildContractCall(
  sourceAccount: Account,
  contractId: string,
  method: string,
  args: xdr.ScVal[],
  networkPassphrase: string,
): Promise<Transaction>
```

#### Migration

No behavioural change is required now — the parameter is silently ignored.
Update call-sites ahead of 0.2.0 by removing the `server` argument:

```ts
// ❌ Old (server is silently ignored but will be a compile error in 0.2.0):
const tx = await buildContractCall(
  server,
  sourceAccount,
  contractId,
  'transfer',
  args,
  networkPassphrase,
);

// ✅ New (0.2.0 signature — start updating call-sites now):
// const tx = await buildContractCall(
//   sourceAccount,
//   contractId,
//   'transfer',
//   args,
//   networkPassphrase,
// );
```

---

### `BurnParams` interface — `src/modules/token.ts`

**Kind:** exported interface  
**Deprecated since:** 0.1.x  
**Target removal:** 0.2.0

#### Why

The `burn()` method signature was refactored to accept a plain `bigint` amount
directly rather than a `{ amount: bigint }` wrapper object. The `BurnParams`
interface no longer corresponds to any parameter accepted by `burn()` and is
kept only to avoid a breaking import for the 0.1.x series.

#### Migration

```ts
// ❌ Old — BurnParams wrapper (no longer accepted by burn()):
import type { BurnParams } from '@veritix/contract-sdk';

const params: BurnParams = { amount: 5_000_000n };
// burn() does not accept BurnParams — this was always a type-only construct.

// ✅ New — pass bigint directly:
await client.token.burn(5_000_000n); // burn 0.5 XLM
```

---

### `allowance()` inline RPC logic — `src/modules/token.ts`

**Kind:** internal implementation pattern  
**Deprecated since:** 0.1.x  
**Target removal:** 0.2.0

#### Why

The `allowance()` method duplicates the RPC round-trip logic that the private
`simulateRead()` helper was introduced to centralise. It manually creates a
`sourceAccount`, calls `buildContractCall`, then calls
`server.simulateTransaction` a second time on the already-assembled transaction.
This is inconsistent with every other read method in `TokenModule` and makes
the implementation harder to maintain.

The method's **public API is not changing** — only the internal implementation
will be refactored in 0.2.0 to delegate to `simulateRead()`.

#### Migration

No action required for SDK consumers — this is an internal implementation note.
Contributors should not replicate the inline pattern when adding new read
methods; use the `simulateRead()` private helper instead.

```ts
// ❌ Internal pattern being retired (inline manual RPC — do not copy):
const sourceAccount = new Account(DUMMY_PUBLIC_KEY, '0');
const tx = await buildContractCall(this.server, sourceAccount, …);
const { transaction } = await simulateTransaction(this.server, tx);
const raw = await this.server.simulateTransaction(transaction);
// … manual retval extraction …

// ✅ Correct internal pattern (use simulateRead):
const result = await this.simulateRead('allowance', [ownerScVal, spenderScVal]);
return BigInt(result as bigint);
```

---

## Versioning policy

Deprecated symbols are kept for **at least one minor release cycle** after the
deprecation notice is added. The target removal version listed above is the
earliest version in which the symbol _may_ be removed; it will not be removed
earlier without a patch-level deprecation notice.

If you maintain a fork or internal wrapper that imports any of these symbols,
pin to `@veritix/contract-sdk@^0.1` until you have migrated.
