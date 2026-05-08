# CLI Reference

## Commands

| Command | Description |
|---|---|
| collect | Collect forensic artifacts |
| verify | Verify evidence package integrity |
| console | Launch web-based forensic console |
| hash | Hash files (SHA-256 + MD5 + BLAKE3) |
| search | Search keywords across artifacts |
| hunt | Hunt for IOCs |
| timeline | Generate event timeline |
| report | Generate HTML/JSON report |
| quick | Quick one-second system scan |
| doctor | Check system health |
| info | Show all capabilities |

## Collect Options

    forensekit collect
      --target linux-triage
      --contractor "Company Name"
      --subject "Subject Name"
      --purpose legal|technical|compliance
      --priority low|medium|high|critical
      --contractor-type private_company|government|individual
      --contractor-industry banking|healthcare|technology|...

## Verify

    forensekit verify --package path/to/evidence.tar.gz

## Console

    forensekit console --port 8080 --output ./output
