# Serial number recovery

If the NVRAM battery has gone flat, the DVG loses its serial number and
installed license keys. This tool helps to recover from that situation.

To verify if the serial number got lost press LEFT and RIGHT on the front panel
at the same time. A hidden info page opens (version, date). Press ENTER several
times: after BIOS/memory and hard disk it shows "Serial Number" with 9 digits
(e.g. `123456/789`).

If it shows `000000000` (NVRAM record lost), write the serial as 4 bytes, little
endian, to `C:\DVG\EXE\X.BIN` (`dvg_optcode` does this) and start `DVG.EXE` once.
It reads the file, stores the serial, clears the stored option codes and deletes
`X.BIN`. `DVG.EXE` only reads `X.BIN` while the stored serial is `000000000`.

Use this only to restore a serial number and the options your unit is entitled
to: the options printed on the licence stickers on the rear of the unit. These
stickers are the proof that the options were paid for and legally installed;
the tool is meant for the case where that record was lost from NVRAM, not to
add options the unit never carried.

Any video files required in addition are not part of this program and need to be
either created or purchased separately. 