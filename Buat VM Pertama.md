#Oke, kita fokus ke tahap bikin VM pertama. Anggap Proxmox sudah terpasang dan bisa diakses lewat https://IP:8006.

## 0. Prasyarat singkat

1. ISO OS sudah ada. Belum punya? Download misal Ubuntu Server 24.04 atau Debian 13 di laptop, lalu upload:
- Di Web UI: pilih node (misal pve) → menu local (pve) → ISO Images → Upload, pilih file .iso.
- Atau via SSH: scp ubuntu-24.04.iso root@192.168.1.50:/var/lib/vz/template/iso/
2. Storage untuk disk VM tersedia (default local-lvm, hasil installer). Cek di Datacenter → Storage.
3. Resource ThinkCentre-mu cukup. Contoh aman untuk belajar: 2 vCPU, 2–4 GB RAM, 20–32 GB disk.

## 1. Buat VM — langkah di Web UI

Klik node → tombol Create VM (kanan atas), lalu ikuti tab:
Tab General

- Name: vm-ubuntu-01
- VM ID: biarkan default (misal 100)
- Resource Pool: kosongkan

# Tab OS

- ISO image: pilih ISO yang sudah diupload
- Type: Linux (untuk Ubuntu/Debian)
- Guest OS: pilih versi paling mendekati

# Tab System

- Machine: q35 (modern) — i440fx hanya untuk OS lama
- BIOS: SeaBIOS untuk belajar; OVMF (UEFI) kalau butuh UEFI/Secure Boot
- SCSI Controller: VirtIO SCSI single
- QEMU Agent: ☑ centang (nanti install qemu-guest-agent di dalam VM)
- Add TPM: tidak perlu untuk Linux biasa

# Tab Disks

- Bus/Device: SCSI (atau VirtIO Block)
- Storage: local-lvm
- Size (GiB): 24 atau 32
- Discard: ☑ (untuk SSD)
- SSD emulation: ☑ jika storage-mu SSD

# Tab CPU

- Sockets: 1, Cores: 2
- Type: host (paling cepat; x86-64-v2-AES kalau nanti mau live migration)

# Tab Memory

- Memory (MiB): 2048 atau 4096
- Ballooning: biarkan default

# Tab Network
- Bridge: vmbr0
- Model: VirtIO (paravirtualized)
- Firewall: ☑ centang (default)
- IP: biarkan DHCP dulu untuk VM pertama → lebih gampang

#Tab Confirm → Finish

2. Start & install OS
1. Pilih VM → Start
2. Klik Console (noVNC) → muncul installer.
3. Ikuti installer sampai selesai, lalu reboot.
4. Penting: setelah selesai, keluarkan ISO supaya tidak boot ke installer lagi:
- VM → Hardware → pilih CD/DVD → Edit → Do not use any media → OK, atau ubah Boot Order.
# 3. Cek VM jalan & terhubung
Dari console VM:
ip -br a            # lihat IP dari DHCP
ping -c 3 8.8.8.8   # tes internet
Dari Proxmox host:
qm list                                # status semua VM
qm config 100                          # lihat konfigurasi VM 100
Di Web UI, Summary VM akan menampilkan IP otomatis kalau qemu-guest-agent sudah terpasang. Install di dalam VM:
sudo apt update && sudo apt install -y qemu-guest-agent
sudo systemctl enable --now qemu-guest-agent
