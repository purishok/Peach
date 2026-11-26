# Lab 9 — submission evidence

- [Architecture decision](../adr/0009-google-cloud.md)
- [Terraform deployment and cleanup](../../gcp/README.md)
- [Costs for four traffic profiles](costs.md)

## Live deployment

- [Peach on Firebase Hosting](https://probable-maker-514708-r1.web.app/)
- [Cloud Run health through Firebase Hosting](https://probable-maker-514708-r1.web.app/api/health)

Verified on 14 November 2026 that the frontend returns HTTP 200. An
authenticated request through Firebase Hosting to `GET /api/v1/health/ready`
returned HTTP 200 with `{"status":"ok","database":"ok"}` after executing
`SELECT 1` on Cloud SQL. The same route returns HTTP 401 without a token.

The browser check also passed in a Chrome Incognito window. After Cognito
sign-in, the Home dashboard displayed the workspace's empty task list rather
than a loading state. Cloud Run logged HTTP 200 for the authenticated
`GET /api/v1/items` requests made during the check.

Rechecked on **26 November 2026** after Cognito Google sign-in. The Home
dashboard and Board loaded successfully. The authenticated browser request
`GET /api/v1/items?limit=100` returned **HTTP 200** with
`{"items":[],"total":0}`. This endpoint queries PostgreSQL; the empty result
is the signed-in user's empty workspace, not a loading or error state.
The [saved request summary and response](peach-db-check.json) exclude tokens
and request headers. This is a new verification, separate from the check on
14 November.

![Authenticated Peach dashboard](peach-db-dashboard.jpg)

![Peach Board after a successful database read](peach-db-board.jpg)

The project has a $5 budget with alerts at 50%, 90%, and 100%. The budget does
not cap spending. Keep Cloud SQL running while the live URL is needed for
grading, then follow the [cleanup instructions](../../gcp/README.md#stop-or-clean-up).

## BigQuery

Ran [the query](usa-names.sql) over BigQuery's public USA Names dataset in the
existing sandbox on 13 November 2026. The query summed registered male births
named Michael by year. It returned 20 rows and processed 161.77 MB. BigQuery
reported 162 MB as bytes billed, within the sandbox quota. No permanent dataset
or result table was created. The [CSV](usa-names.csv) contains all 20 results.

![BigQuery query and results](bigquery.jpg)

## Looker Studio

Opened the BigQuery results in Looker Studio. Its table chart displayed all
20 rows. A line chart was configured with `year` on the horizontal axis,
`registered_births` on the vertical axis, and ascending year order. The
line did not render in the browser, so the line chart is shown separately
using BigQuery's Visualization tab.

![Looker Studio table chart](looker-studio.jpg)

![BigQuery line chart by year](bigquery-visualization.jpg)

## Gemini in Vertex AI Studio

Ran an adaptation of Peach's Lab 6 agenda prompt in Agent Studio, the console
that opened from Vertex AI Studio. Gemini 3.5 Flash-Lite parsed a synthetic
30-minute meeting into two agenda items and an action with an owner and due
date. It left `starts_at` as `null` because the input only said “after lunch.”

![Gemini agenda extraction in Agent Studio](vertex-ai-studio.jpg)

## Dataflow batch demo

Ran Google's Cloud Storage Text to BigQuery template with one worker. The
input was the 20 public rows from the BigQuery demo, with the CSV header
removed. A JavaScript function converted each line to a JSON object with
integer `year` and `registered_births` fields. The job succeeded, and a
BigQuery query verified that all 20 output rows matched the original CSV
exactly, covering 2000–2019 and totaling 395,535 registered births.

On **26 November 2026**, reopened the original **14 November** job
`2026-11-14_00_59_20-12402092966059281909` in Google Cloud Console.
Its final status is **Succeeded**, current workers **0**, and latest worker
status **Worker pool stopped**. The refreshed screenshot below shows that
historical job's completed state; no new Dataflow job was launched.

![Successful Cloud Storage Text to BigQuery job](dataflow.jpg)

## Document AI OCR

On **26 November 2026**, processed a [one-page PDF](ocr-demo-receipt.pdf)
in **Google Cloud Console**, using the project's own **Document OCR**
processor `peach-lab9-ocr` (`f8f9bf81efe0c8c3`, location `us`, project
`probable-maker-514708-r1`). The PDF embeds the synthetic Peach Cafe receipt
as an image, so the input requires OCR rather than extraction of a PDF text layer.

The console displayed the recognized text and bounding boxes for `PEACH CAFE`,
`1 x Coffee`, `2 x Bagel`, `$3.00`, `$6.00` and the `$9.00` total.
The [original exported JSON](document-ai-ocr.json) identifies the input as
`application/pdf` and contains one page, text, layout and confidence values.
A [plain-text observation](document-ai-ocr.txt) records the processor and date.
This console run replaces the earlier public-demo screenshot as the submission
evidence; it was performed on 26 November, separately from the demos on
14 November.

![Own Document OCR processor analyzing the Peach Cafe PDF in Google Cloud Console](document-ai-ocr.jpg)

### Cloud Vision OCR

Ran Cloud Vision API's `TEXT_DETECTION` on the
[Peach Cafe demo receipt](ocr-demo-receipt.png). The API recognized both line
items and the $9.00 total. [Full OCR output](vision-ocr.txt).

Document OCR is appropriate when the job is to transcribe a receipt or extract
its layout and field coordinates. An LLM is useful when a note implies
actions, owners or deadlines that must be interpreted in context. For a
photographed agenda, OCR can transcribe it before the LLM structures it.

In Lab 8, S3 holds payment data and Glue and Athena make it queryable.
On GCP, Cloud Storage holds the input, Dataflow can parse files and write
normalized rows, and BigQuery combines the SQL query engine and managed tables.
Looker Studio supplies the visualization. A BigQuery native table removes the
need to maintain a separate crawler and external-table metadata for those rows.
