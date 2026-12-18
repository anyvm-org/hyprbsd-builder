amd64 only: HyprBSD builds no other architecture, and it publishes one
installer ISO per release rather than a VM image, so this builder takes the
ISO path.

Release `15.2` is HyprBSD 15.2-RELEASE (FreeBSD 15.2 with the Hyprland
desktop), built from upstream's `hyprbsd-15.2-RELEASE.iso`.

Release `15.1` is no longer built: upstream links only the current
release's ISO and removed `hyprbsd-15.1-RELEASE.iso` when 15.2 came out.
Its last image is the one published with builder v2.0.3, built from that
final ISO (up to v2.0.2 it came from the release candidate
`hyprbsd-15.1-rc3.iso` under the same release name).

The installed system boots through UEFI only (HyprBSD's installer writes an
EFI system partition and no BIOS boot code), so anyvm starts it with OVMF.

The Hyprland desktop needs a 3D-capable virtio-gpu (VirGL). SDDM starts at
boot only when the virtio-gpu negotiated VirGL (`/etc/rc.conf.d/sddm`): anyvm
gives the guest `virtio-vga-gl` with an `egl-headless` display on a Linux host
with a usable DRM render node, and the VNC console then shows the Hyprland
login (user `anyvm`, password `anyvm.org`). On a plain virtio-vga display the
guest boots to a text login. HyprBSD's default-deny `pf` firewall is
disabled, so anyvm's port forwards reach the guest.
