# Patch series 1: PC87560 SuperIO for the HP C3700

Two series, generated locally. Nothing has been sent or pushed.

| Series | Folder | Local branch | Base |
|---|---|---|---|
| QEMU, 18 patches | `qemu/` | `ns87560/series-1` in `qemu-developement` (worktree `qemu-wt/series-1`) | `master-superIO-devel` = upstream master `144393da8d` |
| SeaBIOS-hppa, 5 patches | `seabios/` | `c3700-hpux-v1` in `fw-build/seabios-hppa` | upstream master `b8ca983d` |

The QEMU series bundles the firmware built from the SeaBIOS series in patch 17.

## Before sending

- Add your Signed-off-by to every patch: `git rebase --signoff <base>` on the branch, then
  regenerate the patches, or `git format-patch -s`. The patches have none, since a
  Signed-off-by must come from you.
- QEMU: send to qemu-devel@nongnu.org. `scripts/get_maintainer.pl` lists, by number of patches:
  - Helge Deller <deller@gmx.de> and Richard Henderson <richard.henderson@linaro.org>
    (HP-PARISC, target/hppa);
  - John Snow <jsnow@redhat.com> and qemu-block@nongnu.org (IDE, FDC);
  - Paolo Bonzini <pbonzini@redhat.com> (i8257, ISA);
  - Michael S. Tsirkin <mst@redhat.com> (PCI);
  - Kevin Wolf, Hanna Reitz (block);
  - Fabiano Rosas, Laurent Vivier, Thomas Huth (qtest).

  Typical use: `git send-email --to=qemu-devel@nongnu.org --cc=<the above> qemu/*.patch`.
  Run `scripts/get_maintainer.pl` on each patch for the per-patch list.
- SeaBIOS-hppa: Helge Deller maintains it. Send to Helge Deller <deller@gmx.de>, Cc
  linux-parisc@vger.kernel.org, or open a pull request against `hdeller/seabios-hppa` from
  your fork.
- The QEMU series depends on the firmware: mention the SeaBIOS series in both cover
  letters once posted (the QEMU cover letter already says it is posted separately).

## Checks done

QEMU:
- Each patch builds on its own: hppa-softmmu, with `CONFIG_NS87560=y` forced locally from
  patch 12 on, so the device code is compiled before the machine selects it.
- checkpatch: clean on every patch, except the missing Signed-off-by and the binary
  firmware.
- The series tip is identical to the tree that was tested.
- qtest `ns87560-test`: 28/28.
- On x86_64: `ide-test` 28/28, `ahci-test` 86/86 (with `QTEST_QEMU_IMG`), `fdc-test` 17/17,
  OHCI qos tests 6/6.

SeaBIOS: each patch builds on its own (`make parisc`).

## Guest tests

All on `-machine C3700,superio=ns87560`, with the series tip and its bundled firmware:

| Guest | Result |
|---|---|
| HP-UX 11.11 | Installed from 4 CDs, boots from disk. All chip drivers CLAIMED. Floppy and IDE CD-ROM (DMA) reads match the host. Serial 2 both ways. Printing through ECP DMA. USB keyboard and mouse, including hotplug. Swap on lvol2. 30-minute stress with all functions busy. No firmware warnings. |
| Linux 7.4 | All functions probe. IDE DMA md5 matches the host. Serial 2 output. USB input devices. |
| OpenBSD 8.0 installer | pciide/wd0 DMA, ssio com0/com1, ohci ukbd/mouse. IDE DMA sha256 matches the host. |
| NetBSD 11.1 installer | nside wd0 DMA, ssio com0/com1/lpt0, ohci. 1 MiB IDE DMA copy verified on the host. Needs `disable power` at `netbsd -c`, because of an unrelated QEMU power-button issue. |

To repeat the tests, see `images/superio-vms.sh` and `images/SUPERIO_VM_CHECKS.md`. Run with
`QDIR=.../qemu-wt/series-1` to use the series build.

## Backups

Taken before any rewrite:
- branches `backup/20261225/*` in both repos;
- bundles in `git-backups/20261225/`;
- `backup/series-1-pre-maint`, the 19-patch variant with a separate MAINTAINERS patch.
