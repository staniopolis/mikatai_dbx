# mikatai_dbx

AI-powered document classification and structured data extraction on Databricks. The system uses vision-capable LLMs to classify scanned trade and logistics documents (invoices, CMRs, certificates, excise forms, etc.) and extract structured JSON data from them.

## Supported Document Types

| Type | Description |
|------|-------------|
| `invoice` | Commercial invoices with product lines, pricing, and shipment details |
| `cmr` | International road consignment notes (CMR convention) |
| `certificate_of_origin` | Trade certificates attesting goods origin |
| `weighing_act` | Weighbridge tickets with gross/tare/net weights |
| `excise` | EU excise movement documents (e-AD / EMCS) |
| `certificate_of_analysis` | Laboratory test and quality compliance reports |

Supported file formats: PDF, TIFF/TIF, PNG, JPG/JPEG, BMP.

Multi-language support: English, Russian, Polish, Latvian, Lithuanian, and mixtures.

## Prerequisites

- **Databricks workspace** with Unity Catalog enabled
- **LLM endpoints** provisioned via Databricks Model Serving:
  - `databricks-gpt-5-2` (classification, vision)
  - `databricks-llama-4-maverick` (extraction, vision)
- **Python libraries** on the cluster: `Pillow`, `pypdfium2`
- Read/write permissions on the target Unity Catalog catalog

## Project Structure

```
mikatai_dbx/
  Classify And Extract.ipynb   # Main orchestration notebook
  setup/
    create_contracts.ipynb      # Creates catalog, schemas, and AI contract definitions
    functions.ipynb             # Image conversion utilities and SQL UDFs
```

## Setup

1. Import the repository into a Databricks workspace.
2. Attach `Classify And Extract` notebook to a SQL warehouse or all-purpose cluster.
3. Upload your document files to a Unity Catalog Volume (e.g. `/Volumes/<catalog>/<schema>/<volume>/`).

No additional configuration is required. On first run the notebook automatically executes `setup/create_contracts` to provision the `stan` catalog, schemas, contract definitions, and classification results table.

## Extracting Data from a Sample

1. Open `Classify And Extract` notebook.

2. Fill in the widget parameters at the top:

   | Parameter | Description |
   |-----------|-------------|
   | `catalog` | Unity Catalog catalog where your files are stored |
   | `schema` | Schema within the catalog |
   | `volume` | Volume containing the document files |
   | `input_file` | *(optional)* Specific filename to process; leave empty to process all files matching the extension |
   | `extension` | File format to scan (`pdf`, `png`, `jpg`, `jpeg`, `bmp`, `tiff`, `tif`) |

3. Run all cells in order. The notebook executes two phases:

### Phase 1 -- Classification

The notebook reads files from `/Volumes/<catalog>/<schema>/<volume>/`, converts them to PNG, and sends each image to `databricks-gpt-5-2` for classification. Results are stored in `stan.documents.ocr_classification` with per-page category decisions, confidence scores, and evidence cues.

Only new or previously failed files are processed (already-classified files are skipped).

### Phase 2 -- Extraction

For each classified document (excluding `generic_image` and `unknown_type`), the notebook:
- Generates a category-specific extraction prompt from the AI contract definition
- Sends the relevant pages to `databricks-llama-4-maverick`
- Returns structured JSON with the extracted fields

The extraction output appears as a result set with columns: `document_id`, `category`, `confidence`, `pages`, `extracted_data`, `path`.

### Reviewing Results

After classification, run the review cell to inspect all results:

```sql
SELECT * FROM stan.documents.ocr_classification
```

## How It Works

**AI Contracts** (`stan._information_schema.ai_contracts`) define each document type: its expected output schema, extraction instructions, ambiguity rules for distinguishing similar document types, and validation constraints. The classifier prompt is assembled dynamically from all active contracts.

**Image processing** handles multi-page PDFs and TIFFs by rendering pages at 300 DPI, annotating them with page separators, merging vertically into a single image, and downscaling to 5 MP max to stay within model payload limits.

**Classification** performs page-level analysis -- each page is classified independently, then pages are grouped into logical documents. Detailed ambiguity rules resolve conflicts between similar types (e.g., CMR vs. excise, invoice vs. contract).

**Extraction** reads OCR text verbatim, normalizing only dates (YYYY-MM-DD), currencies (ISO 4217), units (metric tons/kg), and transport vehicle identifiers. OCR misread correction (8/B, 0/O, 1/I) is applied where context makes correction certain.
