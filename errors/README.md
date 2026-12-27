# Error Catalog — urirun-connector-cv

Consumer error catalog required by `wellmanifest/logs` for `urirun-connectors/urirun-connector-cv` (`cv://`).

## Operational Error Surface

`urirun-connector-cv` delegates PDF/image extraction to `doc://` (`urirun-connector-ocr`) and performs LLM field extraction via OpenRouter. Failures surface as structured response errors, Python exceptions, or non-zero exit codes rather than custom cataloged error codes.

## Emitted Structured Error Codes

| Code | Runbook | Summary |
| --- | --- | --- |

## Runbook Registration Rule

Whenever `urirun-connector-cv` introduces a custom structured error code `{CODE}`, register it in the table above with a matching `errors/{CODE}.md` runbook.
