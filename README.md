# email-verify-tools

Small Go CLI that reads domain names from standard input and prints DNS-based email configuration checks as CSV-style output.

## What It Checks

For each input domain, the program looks up:

- `MX` records
- `SPF` records from the domain's `TXT` records
- `DMARC` records from `_dmarc.<domain>`

## Output

The tool prints a header first, then one line per domain:

```text
domain, hasMX, hasSFP, sprRecord, hasDMARC, dmarcRecord
```

Notes:

- The header currently uses `hasSFP` and `sprRecord`.
- The actual checks in code are for `SPF`, not `SFP`.
- Output values are comma-separated and intended for simple terminal piping or CSV-like inspection.

## Requirements

- Go installed
- Network access for DNS lookups

## Run

```bash
go run main.go
```

Then provide domain names through standard input, one per line:

```text
gmail.com
example.com
```

End input with EOF:

- Windows PowerShell: `Ctrl+Z`, then Enter
- macOS/Linux shells: `Ctrl+D`

## Example

```bash
@"
gmail.com
example.com
"@ | go run main.go
```

Example output:

```text
domain, hasMX, hasSFP, sprRecord, hasDMARC, dmarcRecord
gmail.com, true, true, v=spf1 redirect=_spf.google.com, true, v=DMARC1; p=none; sp=quarantine; rua=mailto:mailauth-reports@google.com
example.com, true, true, v=spf1 -all, true, v=DMARC1;p=reject;sp=reject;adkim=s;aspf=s
```

## How It Works

The program:

1. Reads each line from stdin as a domain.
2. Uses `net.LookupMX` to detect MX records.
3. Uses `net.LookupTXT` on the domain and selects the first record starting with `v=spf1`.
4. Uses `net.LookupTXT` on `_dmarc.<domain>` and selects the first record starting with `v=DMARC1`.
5. Prints the result row even if some lookups fail.

## Limitations

- No input trimming or validation is performed.
- DNS lookup errors are logged, but processing continues.
- Only the first matching SPF and DMARC record is reported.
- Output is CSV-like, but record values are not quoted, so embedded commas in TXT records can make strict CSV parsing unreliable.
