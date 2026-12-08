# 02 — Dataverse Server-Side Plug-ins (C# .NET) & Low-Code Plug-ins

> **What Is a Plug-in?** A compiled **C# (.NET Framework 4.6.2)** class registered on a Dataverse event (like `Create`, `Update`, or `Delete` of a Table). It runs **inside the Dataverse database transaction** on the server—regardless of whether the data came from a Model-Driven App, Canvas App, Power Automate, or Web API!

---

## 1. The Dataverse Event Execution Pipeline (Crucial!)

Every write operation in Dataverse passes through a 4-stage pipeline:

```text
Request (Create / Update / Delete)
 │
 ▼  Stage 10: Pre-Validation  (Sync, OUTSIDE DB transaction — fast fail checks)
 │
 ▼  Stage 20: Pre-Operation   (Sync, INSIDE DB transaction — mutate fields before SQL save!)
 │
 ▼  Stage 30: Main Operation  (Core Dataverse SQL write — Microsoft internal)
 │
 ▼  Stage 40: Post-Operation  (Sync OR Async, INSIDE/AFTER DB transaction — create child rows, call APIs)
```

### When to Use Each Stage
* **Stage 10 (Pre-Validation):** Security/input validation *before* starting a DB transaction (throw `InvalidPluginExecutionException` to abort cleanly with a user-friendly popup!).
* **Stage 20 (Pre-Operation):** Modify columns on the *current* record **before** it hits the database (e.g., auto-format a field or compute a value—**saves an extra `Update()` call!**).
* **Stage 40 (Post-Operation - Sync):** Create/update *other* related records that must succeed or roll back atomically inside the same DB transaction (if it throws an error, Stage 30 rolls back!).
* **Stage 40 (Post-Operation - Async):** Heavy work (sending emails, calling external webhooks) that shouldn't block the user's "Save" button.

---

## 2. Anatomy of a C# Plug-in (`IPlugin`)

```csharp
using System;
using Microsoft.Xrm.Sdk;

namespace Contoso.Plugins
{
    public class ValidateLeaveDatesPlugin : IPlugin
    {
        public void Execute(IServiceProvider serviceProvider)
        {
            var tracing = (ITracingService)serviceProvider.GetService(typeof(ITracingService));
            var context = (IPluginExecutionContext)serviceProvider.GetService(typeof(IPluginExecutionContext));
            var factory = (IOrganizationServiceFactory)serviceProvider.GetService(typeof(IOrganizationServiceFactory));
            var service = factory.CreateOrganizationService(context.UserId);

            // 1. Prevent infinite recursion!
            if (context.Depth > 1) return;

            // 2. Check Target entity
            if (context.InputParameters.Contains("Target") && context.InputParameters["Target"] is Entity target)
            {
                // Pre-Image gives existing DB values if user didn't change both dates!
                Entity preImage = context.PreEntityImages.Contains("PreImage") ? context.PreEntityImages["PreImage"] : null;

                DateTime? start = target.Contains("ca_startdate")
                    ? target.GetAttributeValue<DateTime?>("ca_startdate")
                    : preImage?.GetAttributeValue<DateTime?>("ca_startdate");

                DateTime? end = target.Contains("ca_enddate")
                    ? target.GetAttributeValue<DateTime?>("ca_enddate")
                    : preImage?.GetAttributeValue<DateTime?>("ca_enddate");

                if (start.HasValue && end.HasValue && end.Value < start.Value)
                {
                    tracing.Trace("Validation failed: End Date < Start Date.");
                    throw new InvalidPluginExecutionException("End Date cannot be earlier than Start Date.");
                }
            }
        }
    }
}
```

### 3 Critical Plug-in Rules
1. **Stateless Execution:** Dataverse **caches and reuses** the same `IPlugin` class instance across concurrent requests! **Never store request-specific data in class-level fields**—always use local variables inside `Execute()`.
2. **Pre-Images & Post-Images:** On an `Update` event, `Target` **only contains the columns that changed**! Register a **Pre-Image** to read unchanged columns without wasting an extra `service.Retrieve()` call.
3. **`context.Depth` Check:** If your Post-Operation plugin calls `service.Update()`, it can trigger itself again. Check `if (context.Depth > 1)` (or check specific changed columns) to stop infinite loops.

---

## 3. Low-Code Plug-ins (Modern Power Fx Server Logic)

In modern Dataverse (2025–2026), you can also write **Low-Code Plug-ins** in **Power Fx** inside the **Dataverse Accelerator App**:
* **Instant Plug-ins:** Custom server-side APIs callable from Canvas Apps or Power Automate.
* **Automated Plug-ins:** Run Power Fx on `Create` / `Update` / `Delete` synchronously—great when you need simple server-side logic without spinning up Visual Studio and C#!
