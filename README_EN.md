# Recovering a Write-Protected Kingston DataTraveler USB Drive

**Real recovery case:** December 19, 2026 · Windows · Kingston DataTraveler 3.0 · 16 GB · Phison PS2251-07 / PS2307

The USB drive became write-protected while it was being used with Ventoy and Linux ISO files. Windows could still detect its partitions, but attempts to format the drive failed. After several unsuccessful attempts, assigning a drive letter and running **Apacer USB Flash Drive Repair Tool v3.23** made it possible to restore the drive. A full format and H2testw's write-and-verify test completed successfully.

The exact cause of the original failure was not established; this case does not demonstrate that Ventoy or the Linux ISO files caused it.

> [!WARNING]
> Restoration and formatting erase data. Back up all accessible files before proceeding. Never select your internal system drive or any other storage device. Apacer's tool is not certified for every Kingston device; compatibility and success depend on the hardware and its condition. This is a documented recovery case, not a universal fix or a guarantee of future reliability.

![01 — Real USB recovery case](images/01-portada.png)

## 1. Initial diagnosis

Open Command Prompt as administrator and run:

```cmd
diskpart
list disk
```

Identify the USB drive by its size and model. In this case, the USB was **Disk 1**, displaying 14 GB in DiskPart. Disk 0 was the 476 GB internal system drive and must not be modified. Disk numbers can change after reconnecting a device.

```cmd
select disk X
detail disk
attributes disk
```

Replace X with the verified USB disk number. The initial output, translated from the original Spanish Windows interface, was:

```text
Current Read-only State: Yes
Read-only: No
```

```cmd
attributes disk clear readonly
attributes disk
```

DiskPart reported that the attribute had been cleared, but the current read-only state remained Yes. The following registry key was also checked:

```cmd
exit
reg query "HKLM\SYSTEM\CurrentControlSet\Control\StorageDevicePolicies"
```

The key did not exist. This only rules out a restriction set through that particular registry key, not every possible Windows policy. Before trying repair utilities, test another USB port and another computer. Persistent write protection may indicate a controller issue or NAND wear.

![02 — DiskPart diagnosis](images/02-diagnostico.png)

## 2. Identify the hardware

[Flash Drive Information Extractor](https://antspec.com/usbflashinfo/) v9.4.0.645 was used to read the device's internal information.

| Field | Case result |
|---|---|
| Brand and product | Kingston DataTraveler 3.0 |
| Advertised capacity | 16 GB |
| Controller | Phison PS2307 (PS2251-07) |
| Flash ID | AD3A18030050 |
| Likely NAND | SK Hynix TLC; H27QDG8M2B / H27QDG8M2BLR family, not physically verified |
| Firmware | 08.03.50 |
| Firmware date | 2018-05-11 |
| ID_BLK | 1.4.39.0 |
| Reported MPALL version | v5.35.39 |
| VID / PID | 0951 / 1666 |
| Reported physical capacity | 15,502,147,584 bytes |
| Initial partitions | Ventoy (exFAT) + VTOYEFI (FAT) |

No manual firmware flashing was necessary. A verified official public download of MPALL v5.35.39 was not located.

![03 — Controller and firmware information](images/03-controlador.png)

## 3. Unsuccessful attempts

- HDD Low Level Format Tool: format error.
- DiskPart: cleared the software read-only attribute, but did not remove the current write-protected state.
- Phison Format & Restore v3.26: Device not found.
- Apacer v3.23: Device not found on the first attempt.

Windows detected the volumes, but neither had an assigned drive letter. In this case, Apacer's repair tool began working after a drive letter was assigned. This observation does not prove that the missing letter was the only cause.

![04 — Unsuccessful recovery attempts](images/04-intentos-fallidos.png)

## 4. Assign a drive letter

Use Disk Management or DiskPart to identify the USB drive's large data volume. In this case, it was Ventoy, exFAT, Volume 3, 14 GB. Do not modify the VTOYEFI or system partitions.

```cmd
diskpart
list volume
select volume X
assign letter=U
exit
```

Replace X with the verified volume number. If U is already in use, choose an available letter. Assigning a letter does not itself format the drive or remove write protection.

When Windows offered to scan and fix the drive, **Continue without scanning** was selected. The volume appeared as Ventoy (U:), allowing its capacity to be checked. Back up any accessible files before proceeding to the repair stage.

![05 — Assigning a drive letter](images/05-asignar-letra.png)

## 5. Download the repair tool that worked

- Official website: [Apacer – USB Software](https://www.apacer.com/en/download/personal-downloads/index/software/usb_software)
- Tool: **USB Flash Drive Repair Tool**
- Version: **v3.23 (Restore Program v3.23.0.0)**
- Windows, English, 3.24 MB as listed on the download page.

Download the utility from the manufacturer, extract it, and scan the files with your antivirus. Do not disable Windows security protections. Close other disk utilities and disconnect other external storage devices.

This repository does not redistribute the repair executable or guarantee compatibility with other USB models.

![06 — Downloading the Apacer repair utility](images/06-descargar-apacer.png)

## 6. Restore the USB drive

1. Run Restore Program as administrator.
2. Verify that the target USB is the only external storage device connected.
3. Select **Restore**, not Format.
4. Accept the data-loss warning only if all files can be erased.
5. Wait for the process to finish. Do not unplug the USB or close the utility while it is working.

![07 — Restoration in progress](images/07-restaurar.png)

## 7. Confirm write protection was removed

After restoration, Windows asked to format drive D:. The file system was now RAW. The format prompt was canceled so the disk attributes could be checked first.

```cmd
diskpart
list disk
select disk X
detail disk
attributes disk
```

Verify the disk number and model again. The resulting output, translated from the original Spanish Windows interface, was:

```text
Kingston DataTraveler 3.0 USB Device
Current Read-only State: No
Read-only: No
Volume 3  D  RAW  Removable  14 GB  Healthy
```

If the current read-only state remains Yes, do not proceed with the destructive formatting commands below. The device may have an irreversible failure or a restriction that has not been identified. Consider manufacturer support or replacing the drive.

![08 — Confirming that write protection was removed](images/08-verificar-desbloqueo.png)

## 8. Perform a full format

**Only** proceed if the correct USB disk has been selected, both read-only attributes are No, and all required files have been backed up.

```cmd
clean
create partition primary
format fs=exfat label=KINGSTON
assign
exit
```

Run the commands one by one. If an error occurs, stop. Skip `assign` if Windows has already assigned a drive letter. The `quick` option was intentionally omitted to perform a full format. Do not unplug the drive during this process.

In this case, DiskPart successfully completed the format at 100%, and Windows displayed KINGSTON (D:).

![09 — Full exFAT format](images/09-formatear.png)

## 9. Full write-and-read verification

Download [H2testw 1.4 from Heise](https://www.heise.de/download/product/h2testw-50539).

1. Open H2testw and select English.
2. Click **Select target** and choose KINGSTON (D:) or the correct drive letter.
3. Select **all available space**.
4. Click **Write + Verify**.
5. Let both phases finish without using or unplugging the drive.

H2testw warned that 14,779 out of 14,780 MByte would be tested. This 1 MByte difference did not prevent the test from completing.

![10 — H2testw verification](images/10-test-h2testw.png)

## 10. Final result

Original H2testw output, transcribed from the reported test result rather than represented as a screenshot:

```text
Warning: Only 14779 of 14780 MByte tested.
Test finished without errors.
You can now delete the test files *.h2w or verify them again.
Writing speed: 10.3 MByte/s
Reading speed: 78.8 MByte/s
H2testw v1.4
```

| Metric | Result |
|---|---:|
| Tested capacity | 14,779 MByte |
| Reported total capacity | 14,780 MByte |
| Errors detected | 0 |
| Write speed | 10.3 MByte/s |
| Read speed | 78.8 MByte/s |

![11 — Successful recovery result](images/11-resultado.png)

**Conclusion:** The drive regained write and read functionality in the tests performed. Delete the `*.h2w` test files, safely eject and reconnect the USB, and check that a file can be created and deleted. If write access still works, [Ventoy](https://www.ventoy.net/) can be reinstalled; remember that installation may erase partitions again.

Because of the device's failure history, do not rely on it as the sole backup of important data. Passing a test cannot guarantee long-term reliability or rule out physical wear.

## References and resources

- [Apacer – USB Software](https://www.apacer.com/en/download/personal-downloads/index/software/usb_software)
- [ANTSpec – Flash Drive Information Extractor](https://antspec.com/usbflashinfo/)
- [Microsoft Learn – DiskPart](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/diskpart)
- [Microsoft Learn – assign](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/assign)
- [H2testw – Heise](https://www.heise.de/download/product/h2testw-50539)
- [FlashBoot – matching hardware record](https://flashboot.ru/iflash/phison/page32/)

## Images and publication

The accompanying 11 PNG images are numbered 01–11 (1080 × 1350 px, 4:5 aspect ratio). Upload them in numerical order for Instagram. For GitHub, keep this README.md at the repository root and upload the `images/` directory alongside it. The image filenames remain unchanged so the Markdown links work with the existing repository structure.

The guide and image captions are in English. The original screenshots show the actual Windows interface in Spanish where applicable; they were cropped to show the relevant technical content without altering the evidence. The final H2testw result is transcribed from the reported output.
