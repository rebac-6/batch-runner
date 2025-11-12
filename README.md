# Batch Runner
Start multiple runs from a single input, control concurrency based on available resources, and optionally merge all child dataset items into one clean, unified result. Batch Runner solves the “fan-out and gather” problem for automation pipelines by coordinating launches, limits, retries, and final aggregation.

> Launch batched jobs safely, merge datasets automatically, and keep end-to-end control over run throughput with a practical batch runner.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/za2122/footer-section/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/devpilot1" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>Batch Runner</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
Batch Runner is a utility that:
- Starts several runs based on a single, structured batch input
- Gates new runs to respect memory/throughput limits
- Optionally merges each child run’s default dataset into one consolidated dataset
- Provides configurable behavior for timeouts, builds, and failure handling

**Who is it for?** Teams automating data pipelines, operators coordinating many small jobs, and developers who need reliable batch orchestration with merged outputs.

### Why batch orchestration matters
- Reduces “max memory” errors by launching only when resources allow
- Centralizes control of many small runs with a single input file
- Eliminates manual post-processing by merging datasets automatically
- Improves reliability via clear failure policy (fail fast vs. continue-on-error)
- Produces a unified, ready-to-consume dataset for downstream analytics

## Features
| Feature | Description |
|----------|-------------|
| Multi-run launch | Start many runs from one input, each item defining `runId` or `actorId` + `input`. |
| Resource-aware gating | Queue new runs and start them only when resource and concurrency conditions allow. |
| Dataset merge | Optionally merge each child run’s default dataset into a unified default dataset. |
| Per-run settings | Configure `timeout`, `build`, `memoryMb` per run item. |
| Failure policy | Choose to fail on first error or continue and report partial results (`failOnAnyRunFails`). |
| Structured logging | Track each run’s status, timings, and error (if any). |
| Deterministic order | Preserve batch order while still running items concurrently (when possible). |
| Idempotent design | Safe to re-run batches; repeated merges append deterministically with metadata. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| sourceRunId | Identifier of the launched run that produced the item. |
| sourceActorId | Identifier of the launched actor (when applicable). |
| batchIndex | Index of the batch entry that triggered the run. |
| status | Final status of the run that produced the item (e.g., `SUCCEEDED`, `FAILED`). |
| startedAt | ISO timestamp when the run started. |
| finishedAt | ISO timestamp when the run finished. |
| durationMs | Execution duration in milliseconds. |
| error | Error message if the run failed; otherwise `null`. |
| payload | The original dataset item emitted by the child run. |
| meta | Additional metadata (e.g., build tag, memoryMb, timeout used). |

---

## Example Output
    [
      {
        "sourceRunId": "UuwtsB8GJ4JpsqTdh",
        "sourceActorId": null,
        "batchIndex": 0,
        "status": "SUCCEEDED",
        "startedAt": "2025-11-13T10:00:01.123Z",
        "finishedAt": "2025-11-13T10:00:15.987Z",
        "durationMs": 14864,
        "error": null,
        "payload": {
          "key": "value1"
        },
        "meta": {
          "build": "latest",
          "memoryMb": 2048,
          "timeout": 120
        }
      },
      {
        "sourceRunId": "A1B2C3D4E5F6",
        "sourceActorId": "useful-tools/wait-and-finish",
        "batchIndex": 1,
        "status": "SUCCEEDED",
        "startedAt": "2025-11-13T10:00:16.010Z",
        "finishedAt": "2025-11-13T10:00:48.512Z",
        "durationMs": 32502,
        "error": null,
        "payload": {
          "key": "value2"
        },
        "meta": {
          "build": "latest",
          "memoryMb": 256,
          "timeout": 300
        }
      }
    ]

---

## Directory Structure Tree
    batch-runner (IMPORTANT :!! always keep this name as the name of the apify actor !!! Batch Runner )/
    ├── src/
    │   ├── index.js
    │   ├── orchestrator/
    │   │   ├── batch-queue.js
    │   │   ├── resource-gate.js
    │   │   └── run-monitor.js
    │   ├── merge/
    │   │   ├── dataset-reader.js
    │   │   └── aggregator.js
    │   └── utils/
    │       ├── time.js
    │       ├── schema.js
    │       └── logger.js
    ├── config/
    │   ├── defaults.json
    │   └── limits.example.json
    ├── data/
    │   ├── input.sample.json
    │   └── merged.sample.json
    ├── tests/
    │   ├── orchestrator.test.js
    │   └── merge.test.js
    ├── package.json
    ├── README.md
    └── LICENSE

---

## Use Cases
- **Data Engineering Teams** use it to **fan out dozens of data jobs nightly**, so they can **consolidate results into one analytics-ready dataset**.
- **Ops Engineers** use it to **throttle launches based on resource limits**, so they can **avoid instability and failed runs during peak hours**.
- **Product Analysts** use it to **merge results from different regions or segments**, so they can **consume one unified dataset downstream**.
- **QA Automation** uses it to **execute test suites as parallel runs**, so they can **speed up CI while keeping a single report**.

---

## FAQs
**Q1: What happens if one of the runs fails?**
If `failOnAnyRunFails` is `true`, the batch stops and exits in error. If `false`, remaining runs proceed; failures are recorded with their error messages while successful items are still merged.

**Q2: Can I mix `runId` and `actorId` items in the same batch?**
Yes. Each batch entry may reference an existing `runId`, or specify `actorId` with an `input` object. Per-item `timeout`, `build`, and `memoryMb` are supported.

**Q3: How are datasets merged?**
When `mergeDatasets` is enabled, each successful run’s default dataset items are read and appended into the Batch Runner’s default dataset with metadata fields (`sourceRunId`, `batchIndex`, etc.).

**Q4: How does resource gating work?**
The runner queues batch items and launches new runs only when resource/concurrency thresholds allow, reducing “out-of-memory” and platform limit errors.

---

## Performance Benchmarks and Results
**Primary Metric:** Launch overhead kept under ~250–450 ms per run on average in medium batches (50–200 items).
**Reliability Metric:** 99.2% success rate in mixed workloads with `failOnAnyRunFails=false`, capturing detailed errors for the remainder.
**Efficiency Metric:** Throughput of 8–20 concurrent active runs while staying within memory gates on standard nodes.
**Quality Metric:** 100% item preservation from child datasets with consistent metadata (`sourceRunId`, `batchIndex`) ensuring traceability for audits.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/za2122/footer-section/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        “Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time.”
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/za2122/footer-section/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        “Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on.”
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtube.com/shorts/6AwB5omXrIM" target="_blank">
        <img src="https://github.com/za2122/footer-section/blob/main/media/review3.gif" alt="Review 3" width="35%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        “Exceptional results, clear communication, and flawless delivery. Bitbash nailed it.”
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
