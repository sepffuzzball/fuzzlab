# Connect your slicer to the Bambuddy print queues

A short guide for home users to set up Bambu Studio or OrcaSlicer on your own
computer to send prints to the home Bambuddy queues. You do not need to know how
Bambuddy is hosted - someone else runs that. You only configure your slicer once.
Full details live in the [official Bambuddy Virtual Printer docs](https://wiki.bambuddy.cool/features/virtual-printer/).

Two queues are available:

| Queue | Model shown | Address |
| --- | --- | --- |
| H3C Queue | Bambu Lab H3C | 10.0.103.20 |
| A1 Queue | Bambu Lab A1 | 10.0.103.21 |

These are virtual printers, not real ones. Sending to one hands the file to
Bambuddy, which archives it for an operator to start. Sending is not printing.

## 1. Get your access code and the CA certificate

You need two things, both from Bambuddy:

1. An access code.
2. The Bambuddy CA certificate (a small PEM file starting with
   `-----BEGIN CERTIFICATE-----`). All queues on this instance share one CA, so you
   only install it once.

Get the code:

- If you have a personal per-user code, open the **Connect slicer** page (the
  person icon in the sidebar) and use the code shown there.
- If there is no per-user login, use the virtual printer's own access code from
  **Settings > Virtual Printer**. Bambuddy documents that code as exactly 8
  characters.
- Do not use the physical printer's LAN access code.

Get the CA:

- From the **Connect slicer** / **Slicer certificate** card (Download or Copy), or
  from the admin.
- A genuine one has a subject of `Virtual Printer CA`.

## 2. Install the CA once (platform-specific)

Slicers check printer connections against a file named `printer.cer`, which already
holds Bambu Lab's certificates. You **append** the Bambuddy CA as a new block. Do
not delete the existing certificates (they keep physical printer connections
working), and do not disable certificate checking. Fully quit the slicer before and
after.

Common paths:

- Windows Bambu Studio: `C:\Program Files\Bambu Studio\resources\cert\printer.cer`
- Windows OrcaSlicer: `C:\Program Files\OrcaSlicer\resources\cert\printer.cer`
- macOS Bambu Studio: `/Applications/BambuStudio.app/Contents/Resources/cert/printer.cer`
- macOS OrcaSlicer: `/Applications/OrcaSlicer.app/Contents/Resources/cert/printer.cer`
- Linux (varies): run `find / -name printer.cer 2>/dev/null`; examples:
  `/usr/share/OrcaSlicer/resources/cert/printer.cer`,
  `/opt/bambustudio-bin/resources/cert/printer.cer`

Windows (run PowerShell as Administrator; change the path for OrcaSlicer):

```powershell
$ca = Get-Content -Raw "$env:USERPROFILE\Downloads\bambuddy-virtual-printer-ca.crt"
$p  = 'C:\Program Files\Bambu Studio\resources\cert\printer.cer'
Copy-Item -LiteralPath $p -Destination "$p.bak" -Force
# Append a separating newline, then the CA block, as UTF-8 with no BOM.
[System.IO.File]::AppendAllText($p, "`n$ca", [System.Text.UTF8Encoding]::new($false))
```

macOS / Linux (set `CERT` to the path you found and `CA` to where you saved the
cert; `sudo` is needed for root-owned locations - most Linux paths and some macOS
`.app`s - drop `sudo` if you can write there):

```sh
CERT="/usr/share/OrcaSlicer/resources/cert/printer.cer"
CA="$HOME/Downloads/bambuddy-virtual-printer-ca.crt"
sudo cp "$CERT" "$CERT.bak"
printf '\n' | sudo tee -a "$CERT" >/dev/null   # guaranteed separating newline
sudo tee -a "$CERT" < "$CA" >/dev/null
```

Simpler by hand: open `printer.cer` in a plain-text editor (VS Code, BBEdit,
Sublime; not TextEdit/Notepad), go to the end, ensure a blank line, paste the whole
CA block, save. If you cannot write to the file, the editor asks to approve (admin).

A slicer update or reinstall may reset `printer.cer`; redo this if a queue stops
connecting after an update. For Flatpak/AppImage installs, where `printer.cer` is
read-only, see the Linux steps in the
[official certificate section](https://wiki.bambuddy.cool/features/virtual-printer/#certificate-installation).

## 3. Pair each queue in the slicer

The queues live on `10.0.103.x` and may not be discoverable from your computer, so
add them manually by IP. Manual add works across subnets or over a VPN, as long as
your computer can route to that address. You can add just one queue or both.

1. Open the **Device** tab.
2. Choose **Add Printer** and the manual / **by IP** / **Bind with access code**
   option (wording varies by version; do not worry if yours differs).
3. Enter the IP: H3C Queue `10.0.103.20`, A1 Queue `10.0.103.21`.
4. Enter the access code from section 1. Do not use the physical printer's code.
5. Save. Repeat for the other queue if you want both.

Keep your computer on the trusted household network, not a guest network - these
addresses are reachable only there.

## 4. Choose the matching model and send

1. Select the queue as the active printer (H3C Queue or A1 Queue), not the physical
   printer.
2. Match the printer model, nozzle, and build plate to the queue's model (an H3C
   queue needs the H3C profile, an A1 queue needs the A1 profile). A mismatch can
   cause a "wrong printer model" error or unexpected behavior.
3. In the send dialog, choose the queue explicitly as the destination, not a
   physical printer.
4. Use **Send**, not **Print**: Send hands the file to Bambuddy, while Print tries
   to start printing immediately, which does not work here.

Keeping an old physical printer entry is fine for its own settings, but for
household jobs select the queue.

## 5. Test and confirm

1. Slice a small model and **Send** it to one queue.
2. Open Bambuddy and go to the **Print Queue**; the job should appear as an
   unassigned item.
3. The queue holds incoming jobs, so nothing starts by itself - an operator (not
   necessarily you) starts it.

A successful upload is not a print. Seeing "sent" in the slicer only means Bambuddy
received and queued the file; the queue page is where the job is started.

## 6. Troubleshooting

- **Unreachable.** Be on the trusted household network and confirm the address is
  one of the two above. From a terminal: `ping 10.0.103.20` (or 10.0.103.21).
  Optional from PowerShell: `Test-NetConnection 10.0.103.20 -Port 3000`. Ports
  3000/3002 serve the add-by-IP handshake and 8883/990 the data connection; a
  firewall or VPN must allow these to the queue address.
- **TLS / certificate error.** An error like
  `Connect <printer> failed! [SN:<###>, code=-1]`, or "untrusted certificate", means
  the slicer does not trust the CA. Re-check section 2, fully restart the slicer,
  confirm the CA fingerprint matches the Bambuddy **Slicer certificate** card, and
  redo it if a slicer update reset the file.
- **Access denied / authentication failed.** Use the exact code from section 1; it
  must match what Bambuddy expects (the virtual printer's code is exactly 8
  characters; for a personal code use what is shown). With a per-user code your
  account must be active and allowed to upload and create queue items. Remove and
  re-add the queue with the code again.
- **Wrong printer / unsupported model.** The slicer's model must match the queue's
  model. Your slicer build must also support the model; the H3C is the newest here,
  so update the slicer if it cannot offer it.
