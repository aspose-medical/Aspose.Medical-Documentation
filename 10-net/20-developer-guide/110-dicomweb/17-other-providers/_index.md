---
title: Storage Commitment and Non-Patient Instances
type: docs
weight: 17
url: /net/developer-guide/dicomweb/other-providers/
---

# Storage commitment and non-patient instances

These services have different backend obligations. Storage Commitment records a request and reports a later safekeeping decision; accepting a request does not itself commit an instance. Non-Patient Instance storage groups DICOM files by one of the standardized category paths in `DicomWebRouteCatalog.NonPatientInstanceCategories`. The standard handlers validate the HTTP and DICOM envelopes, while providers supply persistence, candidate order, and actual outcomes.

## A pending storage commitment request

This process-local provider illustrates the two-method contract and the transition from `Pending` to `Complete`. `CompleteFromArchive` stands for a call made **after** an archive has determined which instances are safe; this example has no archive and does not make that decision itself. A real implementation must persist requests and results and make duplicate Transaction UID detection atomic across workers.

```csharp
public sealed class InMemoryCommitments :
    Aspose.Medical.Dicom.Web.Providers.IDicomWebStorageCommitmentProvider
{
    private readonly object gate = new();
    private readonly System.Collections.Generic.Dictionary<string,
        Aspose.Medical.Dicom.Web.Providers.DicomWebStorageCommitment> results =
        new(System.StringComparer.Ordinal);
    private readonly System.Collections.Generic.Dictionary<string,
        System.Collections.Immutable.ImmutableArray<Aspose.Medical.Dicom.Web.Providers.DicomWebSopReference>> requested =
        new(System.StringComparer.Ordinal);

    public System.Threading.Tasks.ValueTask<Aspose.Medical.Dicom.Web.Providers.DicomWebStorageCommitment?> TryRequestAsync(
        string transactionUid,
        System.Collections.Generic.IReadOnlyList<Aspose.Medical.Dicom.Web.Providers.DicomWebSopReference> instances,
        System.Threading.CancellationToken cancellationToken = default)
    {
        cancellationToken.ThrowIfCancellationRequested();
        lock (gate)
        {
            if (results.ContainsKey(transactionUid))
                return System.Threading.Tasks.ValueTask.FromResult<Aspose.Medical.Dicom.Web.Providers.DicomWebStorageCommitment?>(null);
            Aspose.Medical.Dicom.Web.Providers.DicomWebStorageCommitment pending = new()
            {
                State = Aspose.Medical.Dicom.Web.Providers.DicomWebStorageCommitmentState.Pending,
                RetryAfter = System.TimeSpan.FromSeconds(10)
            };
            results.Add(transactionUid, pending);
            requested.Add(transactionUid, [.. instances]);
            return System.Threading.Tasks.ValueTask.FromResult<Aspose.Medical.Dicom.Web.Providers.DicomWebStorageCommitment?>(pending);
        }
    }

    public System.Threading.Tasks.ValueTask<Aspose.Medical.Dicom.Web.Providers.DicomWebStorageCommitment?> GetAsync(
        string transactionUid, System.Threading.CancellationToken cancellationToken = default)
    {
        cancellationToken.ThrowIfCancellationRequested();
        lock (gate)
        {
            results.TryGetValue(transactionUid, out Aspose.Medical.Dicom.Web.Providers.DicomWebStorageCommitment? result);
            return System.Threading.Tasks.ValueTask.FromResult(result);
        }
    }

    public void CompleteFromArchive(
        string transactionUid,
        System.Collections.Immutable.ImmutableArray<Aspose.Medical.Dicom.Web.Providers.DicomWebSopReference> committed,
        System.Collections.Immutable.ImmutableArray<Aspose.Medical.Dicom.Web.Providers.DicomWebSopReference> failed)
    {
        lock (gate)
        {
            if (!results.ContainsKey(transactionUid))
                throw new System.Collections.Generic.KeyNotFoundException(transactionUid);
            results[transactionUid] = new()
            {
                State = Aspose.Medical.Dicom.Web.Providers.DicomWebStorageCommitmentState.Complete,
                CommittedInstances = committed,
                FailedInstances = failed
            };
        }
    }

    public System.Collections.Immutable.ImmutableArray<Aspose.Medical.Dicom.Web.Providers.DicomWebSopReference> GetRequestedInstances(
        string transactionUid)
    {
        lock (gate)
            return requested[transactionUid];
    }
}
```

Register `new InMemoryCommitments()` with `AddStandardStorageCommitmentService` on the hosting-neutral builder, or register `IDicomWebStorageCommitmentProvider` in ASP.NET Core DI and call its matching `AddStandard...` method. An archive worker can read `GetRequestedInstances(transactionUid)`, check safekeeping, then call `CompleteFromArchive` with the committed and failed references. Return `Gone` when a previously retained result has expired; return `null` from `GetAsync` only for a transaction that is unknown. The provider supplies `RetryAfter` for pending responses and failure reasons on individual `DicomWebSopReference` values.

`Pending` produces `202 Accepted` without a report; the optional `RetryAfter` becomes a `Retry-After` header in seconds. `Complete` produces `200 OK` with the committed and failed references, even when some or all instances could not be committed. Completion therefore means that the decision is available. Check the report before treating any instance as committed. Preserve Study and Series UIDs from each request reference when populating a hierarchical result; the handler groups those references into the corresponding study/series sequences. A duplicate Transaction UID returns `409 Conflict`; checking an unknown transaction returns `404 Not Found`, and checking a `Gone` result returns `410 Gone`.

This client example requests commitment for one already stored SOP Instance and checks the result. It reads the pending state without assuming that a later poll will already be complete:

```csharp
using System.Net.Http.HttpClient transport = new();
Aspose.Medical.Dicom.Web.DicomWebClient client = new(transport,
    new Aspose.Medical.Dicom.Web.DicomWebClientOptions
    {
        BaseUri = new System.Uri("https://example.org/dicomweb/")
    });
Aspose.Medical.Dicom.Dataset reference = [];
reference.AddOrUpdate(Aspose.Medical.Dicom.Tags.Tag.ReferencedSOPClassUID,
                      Aspose.Medical.Dicom.Uid.CTImageStorage.Code);
reference.AddOrUpdate(Aspose.Medical.Dicom.Tags.Tag.ReferencedSOPInstanceUID, "1.2.840.10");
Aspose.Medical.Dicom.Dataset request = [];
request.AddOrUpdate(new Aspose.Medical.Dicom.Elements.Sequence(
    Aspose.Medical.Dicom.Tags.Tag.ReferencedSOPSequence, [reference]));

Aspose.Medical.Dicom.Web.DicomWebClientResult<Aspose.Medical.Dicom.Web.Transactions.RequestStorageCommitmentResult> accepted =
    await client.StorageCommitment.RequestAsync("1.2.840.11", request);
if (accepted.Value.IsPending)
{
    Aspose.Medical.Dicom.Web.DicomWebClientResult<Aspose.Medical.Dicom.Web.Transactions.CheckStorageCommitmentResult> checkedResult =
        await client.StorageCommitment.CheckResultAsync("1.2.840.11");
    System.Console.WriteLine(checkedResult.Value.IsPending ? "Still pending" : "Report available");
}
```

Read `accepted.Value.Report` when the initial request completes immediately, or `checkedResult.Value.Report` after a completed check. For the flat SOP-reference request above, successful instances are in `ReferencedSOPSequence` and failed instances are in `FailedSOPSequence`, with `FailureReason` on each failed item. Hierarchical requests use `ReferencedStudySequence` and `FailedStudySequence` with nested series and SOP references. Schedule further checks using the response's `Retry-After` header when present and your application's cancellation and retry policy; the client does not poll automatically.

## Non-patient instance storage

This in-memory provider separates categories and returns stable candidate order. It stores the supplied file reference, so callers must not mutate a stored file after the call. It loses all data on restart; a real provider should use durable storage and category/UID indexes.

```csharp
public sealed class InMemoryNonPatientInstances :
    Aspose.Medical.Dicom.Web.Providers.IDicomWebNonPatientInstanceProvider
{
    private readonly object gate = new();
    private readonly System.Collections.Generic.Dictionary<(string Category, string Uid), Aspose.Medical.Dicom.DicomFile> files = new();

    public async System.Collections.Generic.IAsyncEnumerable<Aspose.Medical.Dicom.Dataset> FindCandidatesAsync(
        Aspose.Medical.Dicom.Web.Providers.DicomWebSearchContext search,
        [System.Runtime.CompilerServices.EnumeratorCancellation] System.Threading.CancellationToken cancellationToken = default)
    {
        string category = search.Resource.NonPatientInstanceCategory ?? string.Empty;
        System.Collections.Generic.List<Aspose.Medical.Dicom.Dataset> snapshot;
        lock (gate)
        {
            snapshot = new();
            System.Collections.Generic.List<string> uids = new();
            foreach ((string Category, string Uid) key in files.Keys)
                if (key.Category == category)
                    uids.Add(key.Uid);
            uids.Sort(System.StringComparer.Ordinal);
            foreach (string uid in uids)
                snapshot.Add(new Aspose.Medical.Dicom.Dataset(files[(category, uid)].Dataset));
        }
        foreach (Aspose.Medical.Dicom.Dataset candidate in snapshot)
        {
            cancellationToken.ThrowIfCancellationRequested();
            yield return candidate;
        }
        await System.Threading.Tasks.Task.CompletedTask;
    }

    public System.Threading.Tasks.ValueTask<Aspose.Medical.Dicom.Web.Providers.DicomWebStoreInstanceResult> StoreAsync(
        string category, Aspose.Medical.Dicom.DicomFile instance,
        System.Threading.CancellationToken cancellationToken = default)
    {
        cancellationToken.ThrowIfCancellationRequested();
        string uid = instance.Dataset.GetSingleValue<string>(Aspose.Medical.Dicom.Tags.Tag.SOPInstanceUID);
        lock (gate)
        {
            bool added = files.TryAdd((category, uid), instance);
            Aspose.Medical.Dicom.Web.Providers.DicomWebStoreInstanceResult outcome = new()
            {
                Outcome = added ? Aspose.Medical.Dicom.Web.Providers.DicomWebStoreOutcome.Stored
                                : Aspose.Medical.Dicom.Web.Providers.DicomWebStoreOutcome.Failed
            };
            return System.Threading.Tasks.ValueTask.FromResult(outcome);
        }
    }

    public System.Threading.Tasks.ValueTask<Aspose.Medical.Dicom.DicomFile?> RetrieveAsync(
        string category, string sopInstanceUid,
        System.Threading.CancellationToken cancellationToken = default)
    {
        cancellationToken.ThrowIfCancellationRequested();
        lock (gate)
        {
            files.TryGetValue((category, sopInstanceUid), out Aspose.Medical.Dicom.DicomFile? file);
            return System.Threading.Tasks.ValueTask.FromResult(file);
        }
    }
}
```

`StoreAsync(category, instance)` reports an outcome for each validated file. The single-instance route checks the target UID before calling the provider. `FindCandidatesAsync` may return a superset; the standard search handler performs final matching and projection. The following client stores and retrieves a protocol-approval instance. The file shown contains only a few attributes to keep the transport example small; a real SOP Instance must satisfy its SOP Class requirements.

A Non-Patient Instance store returns `200 OK` when any instance was stored, including a mixed success/failure result. Inspect `stored.Value.Response` for both `ReferencedSOPSequence` and `FailedSOPSequence`; the HTTP status alone cannot establish that every instance was stored. The [store result table]({{< ref "/10-net/20-developer-guide/110-dicomweb/10-standard-services" >}}) also explains warning and failure reasons and the all-failed response.

```csharp
using System.Net.Http.HttpClient transport = new();
Aspose.Medical.Dicom.Web.DicomWebClient client = new(transport,
    new Aspose.Medical.Dicom.Web.DicomWebClientOptions
    {
        BaseUri = new System.Uri("https://example.org/dicomweb/")
    });
Aspose.Medical.Dicom.Dataset dataset = [];
dataset.AddOrUpdate(Aspose.Medical.Dicom.Tags.Tag.SOPClassUID,
                    Aspose.Medical.Dicom.Uid.ProtocolApprovalStorage.Code);
dataset.AddOrUpdate(Aspose.Medical.Dicom.Tags.Tag.SOPInstanceUID, "1.2.840.12");
dataset.AddOrUpdate(Aspose.Medical.Dicom.Tags.Tag.ContentLabel, "APPROVAL");
Aspose.Medical.Dicom.DicomFile file = new(dataset);
Aspose.Medical.Dicom.Web.DicomWebClientResult<Aspose.Medical.Dicom.Web.Transactions.StoreInstancesResult> stored =
    await client.NonPatientInstances.StoreAsync("protocol-approvals", file);
System.Console.WriteLine(stored.Response.StatusCode);
Aspose.Medical.Dicom.Web.DicomWebClientResult<Aspose.Medical.Dicom.Web.Transactions.RetrieveNonPatientInstanceResult> retrieved =
    await client.NonPatientInstances.RetrieveAsync("protocol-approvals", "1.2.840.12");
System.Console.WriteLine(retrieved.Value.File.Dataset.Count);
await using Aspose.Medical.Dicom.Web.DicomWebClientStream<Aspose.Medical.Dicom.Dataset> matches =
    await client.NonPatientInstances.SearchAsync("protocol-approvals",
        new Aspose.Medical.Dicom.Web.DicomWebSearchOptions
        {
            MatchingParameters =
            [
                new Aspose.Medical.Dicom.Web.DicomWebQueryParameter("ContentLabel", "APPROVAL")
            ]
        });
await foreach (Aspose.Medical.Dicom.Dataset match in matches)
    System.Console.WriteLine(match.Count);
```

To run the two server providers through ASP.NET Core, register `IDicomWebStorageCommitmentProvider` and `IDicomWebNonPatientInstanceProvider` in DI, call `AddDicomWeb().AddStandardStorageCommitmentService().AddStandardNonPatientInstanceService()`, and map the endpoint. The registration creates handlers; it does not install an archive.
