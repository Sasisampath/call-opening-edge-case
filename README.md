# RehearseHQ — Scenario Attachments

Frontend-only design prototype for Scenario Studio attachment and prompt-refinement edge cases.

## Review scope
- Unified prompt composer with attachments inside the shared border.
- Up to 10 files and 20 MB total; file sizes in MB.
- Red PDF, blue DOCX, orange PPTX and green image icons; no thumbnails.
- Generic examples before refinement; three contextual suggestions of up to 100 words after refinement.
- Upload progress, failure, retry, size/count validation, and attachment removal confirmation.
- Regenerate suggestions after changing attachment context (proposed behaviour, pending product approval).
- Only remaining successful attachments carry into the scenario Knowledge Base.

## Prototype files
The intended entry point is `index.html`. Open it in a browser. The Prototype review dropdown provides direct access to the demo states. The screen references belong in `scenario_screens/`; the latest mixed-file icon design belongs in `design_references/`.

Uploads and AI suggestions are simulated locally. No backend integration is required.

## Review states
01 No attachments; 02 Single attachment; 03 Three attachments; 04 Ten attachments; 05 Refinement in progress; 06 Three long refined prompts; 07 Uploading and failed; 08 Size limit; 08b File count limit; 09 Remove attachment; 10 Knowledge Base; 11 Mixed file types.
