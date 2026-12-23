---
name: apex-conventions
description: Team coding standards for writing and reviewing Salesforce Apex — trigger handler pattern, bulkification, naming, exception handling, security (CRUD/FLS, sharing), and avoiding SOQL/DML inside loops. Use this skill whenever writing, refactoring, or reviewing any Apex class, trigger, batch, queueable, schedulable, or @AuraEnabled controller, even if the user only says "write a method", "fix this trigger", or "add logic when a record is created".
---

# Apex Conventions

These rules exist because Salesforce enforces governor limits per transaction and our code runs in shared, multi-tenant orgs. Most production bugs we see come from code that works for 1 record in the UI but fails for 200 records from Data Loader, an integration, or a Flow. Write every piece of Apex as if it will receive a list of 200 records.

## 1. Trigger architecture

One trigger per object. The trigger contains no logic — it only delegates to a handler.

```apex
trigger AccountTrigger on Account (
    before insert, before update, before delete,
    after insert, after update, after delete, after undelete
) {
    new AccountTriggerHandler().run();
}
```

The handler extends the shared `TriggerHandler` base class (see `references/trigger-handler-base.md`). Business logic lives in service classes, not in the handler, so it can be reused from batch jobs, LWC controllers, and tests.

```
AccountTrigger            → only calls handler
AccountTriggerHandler     → routes events (beforeInsert, afterUpdate...)
AccountService            → business logic, reusable
AccountSelector           → SOQL queries (optional but recommended)
```

In `afterUpdate`, only process records whose relevant fields actually changed — compare `Trigger.newMap` against `Trigger.oldMap`. This prevents unnecessary work and recursion.

```apex
public override void afterUpdate() {
    Map<Id, Account> oldMap = (Map<Id, Account>) Trigger.oldMap;
    List<Account> changed = new List<Account>();
    for (Account acc : (List<Account>) Trigger.new) {
        if (acc.OwnerId != oldMap.get(acc.Id).OwnerId) {
            changed.add(acc);
        }
    }
    if (!changed.isEmpty()) {
        AccountService.reassignOpenCases(changed);
    }
}
```

Use the handler's bypass mechanism (`TriggerHandler.bypass('AccountTriggerHandler')`) for data migrations instead of commenting out code.

## 2. Bulkification — no SOQL/DML in loops

The pattern is always: **collect → query once → build a map → loop → DML once**.

Bad:
```apex
for (Contact c : contacts) {
    Account a = [SELECT Id, Name FROM Account WHERE Id = :c.AccountId]; // SOQL in loop
    c.Description = a.Name;
    update c;                                                         // DML in loop
}
```

Good:
```apex
Set<Id> accountIds = new Set<Id>();
for (Contact c : contacts) {
    if (c.AccountId != null) accountIds.add(c.AccountId);
}
Map<Id, Account> accounts = new Map<Id, Account>(
    [SELECT Id, Name FROM Account WHERE Id IN :accountIds WITH USER_MODE]
);
for (Contact c : contacts) {
    Account a = accounts.get(c.AccountId);
    if (a != null) c.Description = a.Name;
}
update contacts;
```

Also watch for hidden loops: calling a method that runs SOQL from inside a `for` loop is still SOQL in a loop. When reviewing code, trace method calls, not just the literal loop body.

Other limit-aware habits:
- Use `Map<Id, List<Child__c>>` to group children by parent instead of nested queries per parent.
- Query only the fields you need. Avoid `SELECT` of long text / rich text fields unless required.
- For > 10,000 records or long work, use Batch Apex or Queueable, not a synchronous loop.
- Use `Limits.getQueries()` / `Limits.getDmlStatements()` in debug logs when investigating limit issues.

### Transaction-level budget (the usual cause of "Too many SOQL queries: 101")

Bulkifying each method is not enough. The 100-SOQL / 150-DML limits are shared by the whole transaction. On objects whose triggers, flows and helpers fan out across several services, every piece can look clean on its own and the total still exceeds the limit (a single save can cost 30-50 SOQL). Record count rarely matters; the number of trigger passes does.

When you add or change logic on an object whose save already triggers several services or other objects' triggers:
- **Update only on real change.** Compare against `oldMap` / the current value and skip the `update` if nothing changed. An unconditional `update` re-fires every trigger on that record.
- **Guard against re-entry.** Use a static `Set<Id>` or signature guard so the same record is not processed twice in one transaction.
- **Cache what is reused** within the transaction (holidays, RecordType Ids, parent maps) instead of re-querying in each helper.
- **Exit early** when the record is not in scope (wrong RecordType, field not changed) before running any SOQL.
- **Defer heavy, non-blocking work** (rollups, generating child records) to a Queueable when it is not needed for the user's save to succeed. Guard with `!System.isQueueable() && !System.isBatch() && !System.isFuture() && Limits.getQueueableJobs() < Limits.getLimitQueueableJobs()`.
- **Measure before and after.** Log `Limits.getQueries()` around the DML in a test and state the before/after number in the PR. A change that adds queries to a chain already near the limit is a defect even if it is bulk-safe.

### Trigger fan-out guard: only run when a field the logic reads has changed

A review of a production org with 47 triggers found 75 risky spots (22 High), and almost all were the same mistake: an update path that runs its SOQL/DML on **every save** instead of only when a relevant field changed. Treat the codes below as defects when writing or reviewing any trigger helper.

| Code | Defect | Rule |
|---|---|---|
| F1 | The update branch calls a helper that does not use `oldMap`, so every save queries or recalculates | Pass `oldMap` to every helper called from an update branch. Compare the exact fields the helper reads and pass only the changed records. |
| F2 | `oldMap` exists but compares too few fields; a lookup changes but the old parent is not recalculated; "moved to X" checks only the new value | Compare every field the logic reads. When a lookup changes, recalculate the old **and** the new parent. For a status transition check `old != X && new == X`. |
| L1 | SOQL/DML in a loop, or a "single Id" method called once per record | Provide a `Set<Id>` / `Map` bulk variant: query once, group in Maps, DML once. Never call a single-Id method inside a loop. |
| U1 | Updating another record without comparing its current value, which re-fires that record's triggers | Query the current value and add the record to the update list only when it differs. Merge several updates of the same record into one. |
| Q1 | Loading all child rows or history and summing in Apex | Use `SUM` / `COUNT` / `MAX ... GROUP BY` in SOQL, or filter in the `WHERE` clause. |

Rules that follow:
- **Formula fields are not written by Apex.** Do not compare a formula in `oldMap` and trust it. Compare its source fields. A formula that reads a parent object needs recalculation from the parent side as well.
- **The cheapest filter goes first.** Check RecordType and changed fields before any SOQL or helper call. Do not build `Set<Id>` for records that will be ignored.
- **A cascade is a cost.** One unconditional `update` of a busy parent object runs that object's whole trigger chain. Before adding an `update` on such an object, show that it is skipped when nothing changed.
- **Bulk callers exist.** Integrations, data loads and mass approvals send 200 records; a per-record SOQL/DML helper breaks at about 100 records. Design for the batch case and add a test with 200 records.
- **Every trigger honours the team's on/off switch** (for example `TriggerConfig.isActive`), including a second trigger on the same object, so data loads can switch it off. One trigger per object; do not add a second.
- **Cache describe and RecordType lookups with a `static` Map.** `Schema.getGlobalDescribe()` is slow (tens of milliseconds per call in a large org). A helper that called it on every use made up about half of the time to save one record, because it ran 70+ times per transaction. Never call `Schema.getGlobalDescribe()` or `getRecordTypeInfosByDeveloperName()` inside a helper that runs per record or per trigger pass; keep one cached lookup helper.
- **Measure.** State `Limits.getQueries()` and CPU before and after. To find where the time goes, run the scenario in an anonymous script with a savepoint and a `FINE` trace flag, call it through the Tooling API `executeAnonymous` endpoint (the CLI `sf apex run` ignores trace flags), then group `METHOD_ENTRY`/`METHOD_EXIT` by method.

## 3. Naming

| Item | Convention | Example |
|---|---|---|
| Class | PascalCase, suffix by role | `OrderService`, `OrderSelector`, `OrderTriggerHandler`, `OrderController` |
| Batch / Queueable / Schedulable | suffix `Batch`, `Queueable`, `Schedulable` | `SyncInventoryBatch` |
| Test class | `<ClassName>Test` | `OrderServiceTest` |
| Method / variable | camelCase, verb for methods | `calculateTotal()`, `orderLines` |
| Constant | UPPER_SNAKE_CASE | `MAX_RETRY_COUNT` |
| Collections | plural or suffix by type | `accounts`, `accountsById`, `accountIdSet` |
| Custom exception | suffix `Exception` | `OrderValidationException` |

Don't use abbreviations that only you understand (`accLst`, `tmpMap2`). Name maps by their key: `accountsById`, `linesByOrderId`.

## 4. Exception handling

- Never swallow exceptions with an empty `catch`. At minimum log them.
- Catch specific exceptions (`DmlException`, `QueryException`, `CalloutException`) before `Exception`.
- For partial success, use `Database.insert(records, false)` and inspect `Database.SaveResult` instead of wrapping everything in try/catch.
- In `@AuraEnabled` methods, catch and rethrow as `AuraHandledException` with a user-friendly message so LWC receives a readable error. Log the technical detail separately.

```apex
@AuraEnabled
public static void submitOrder(Id orderId) {
    try {
        OrderService.submit(orderId);
    } catch (OrderValidationException e) {
        throw new AuraHandledException(e.getMessage());
    } catch (Exception e) {
        Logger.error('submitOrder failed', e); // use the team's logging utility
        AuraHandledException ex = new AuraHandledException('Không thể gửi đơn hàng. Vui lòng thử lại.');
        ex.setMessage('Không thể gửi đơn hàng. Vui lòng thử lại.'); // setMessage so tests can assert it
        throw ex;
    }
}
```

- Define custom exceptions for business rule failures: `public class OrderValidationException extends Exception {}`.
- In triggers, prefer `record.addError('message')` for validation so the user sees the error on the record, rather than throwing.

## 5. Security

- Declare sharing explicitly on every class: `with sharing` by default. Use `without sharing` only when unavoidable (state the reason in the PR, not in code), and keep that class as small as possible. Use `inherited sharing` for utility classes.
- Enforce CRUD/FLS in user-facing code: `WITH USER_MODE` on SOQL, `Database.insert(records, AccessLevel.USER_MODE)` for DML, or `Security.stripInaccessible()` when you need to drop fields silently.
- Never build dynamic SOQL by concatenating user input. Use bind variables (`Database.queryWithBinds`) or `String.escapeSingleQuotes()`.
- No hardcoded Ids, URLs, or credentials. Use Custom Metadata, Custom Settings, Named Credentials, or `Schema.SObjectType.X.getRecordTypeInfosByDeveloperName()`.

## 6. General style

- Keep methods short and single-purpose. If a method needs a comment explaining each block, split it.
- Put magic numbers and picklist values into constants.
- Use `Assert` / `System.assert` only in tests, never in production logic.
- Avoid `System.debug` spam in committed code; leave only meaningful debug at key points.
- Async: don't chain unbounded Queueables; don't call `@future` from `@future` or batch.

## Review checklist

When reviewing or finishing code, check each item and report issues found:

1. Any SOQL or DML inside a loop (including via called methods)?
1b. Transaction budget: does it `update` without checking the value changed, lack a re-entry guard, or add SOQL to a chain of triggers/services without measuring `Limits.getQueries()` before/after?
1c. Trigger fan-out: does every update path compare the fields it reads (F1/F2), recalculate old and new parents when a lookup changes, avoid per-record helper calls (L1), skip unchanged `update`s (U1), aggregate instead of loading children (Q1), and avoid uncached `getGlobalDescribe` / RecordType lookups?
2. Does it work with 200 records? With null lookups?
3. Is the trigger logic-free and routed through the handler?
4. Is sharing declared? Is CRUD/FLS enforced for user-facing paths?
5. Are exceptions handled (not swallowed), and are `@AuraEnabled` errors readable?
6. Any hardcoded Ids or strings that should be config?
7. Is there a test class following `apex-test-generator`?
