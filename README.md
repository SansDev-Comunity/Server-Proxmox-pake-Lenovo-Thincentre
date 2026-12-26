# Belajar-Server-Pake-Proxmox-dan-Lenovo-Thincentre

## Install dari nol (Recommended)

## Baru mulai, belum terpasang Proxmox di ThinkCentre

Mantap, ThinkCentre itu enak banget buat homelab Proxmox — hemat listrik dan cukup kencang.
Biar saya bantu sesuai tahapmu sekarang:

# Questions

Kamu saat ini tahapnya di mana / mau fokus ke apa dulu?

Install dari nol (Recommended)
Oke, untuk ThinkCentre kita install Proxmox VE dari nol pakai kabel LAN dulu (jangan Wi-Fi). Ini urutannya:

1. Siapkan USB installer

Siapkan USB kosong 8 GB+, lalu download ISO terbaru Proxmox VE dari situs resminya.

- Di Windows: pakai Rufus, pilih ISO-nya, partition GPT/UEFI, dan pilih mode DD kalau ditanya.
- Di Linux:

sudo dd if=proxmox-ve.iso of=/dev/sdX bs=4M status=progress

Ganti /dev/sdX dengan USB kamu — hati-hati, salah pilih bisa menghapus disk lain.

# 2. Setting BIOS ThinkCentre

Nyalakan ThinkCentre, tekan F1 untuk masuk BIOS (atau F12 untuk boot menu).
Cari dan pastikan:

- Virtualization Technology / SVM: Enabled
- VT-d / IOMMU: Enabled — penting kalau nanti mau passthrough
- Boot mode: UEFI Only
- Secure Boot: Disabled dulu, biar tidak ribet saat install awal
- Fast Boot: Disabled
- Kalau mau bisa dinyalakan dari jaringan nanti: Wake on LAN: Enabled

Simpan dengan F10, colok USB, restart, tekan F12, pilih USB yang ada tulisan UEFI.

# 3. Install Proxmox
Pilih Install Proxmox VE, lalu:

- Setujui lisensi
- Pilih SSD/NVMe tujuan — semua data di disk ini akan terhapus
- Negara, timezone, password root, dan email
- Bagian network, isi yang sesuai LAN rumahmu, contoh:
- IP address: 192.168.1.10/24 ← sesuaikan dengan network rumahmu
- Gateway: 192.168.1.1
- DNS: 1.1.1.1
- Hostname: pve.local atau proxmox.local

Lebih aman lagi: biarkan IP ini tetap, lalu buat DHCP reservation untuk MAC ThinkCentre di halaman admin router, jadi IP-nya tidak berubah/konflik.

# 4. Akses pertama kali

Setelah reboot dan USB dicabut, buka dari laptop/HP browser lain:
https://192.168.1.10:8006
Login pakai user root dan password yang dibuat tadi. Akan ada warning sertifikat self-signed — klik lanjutkan saja, itu normal.

# 5. Update awal

Di GUI Proxmox masuk ke Node → Shell, lalu:

apt update && apt dist-upgrade -y

Setelah itu kamu sudah siap membuat VM/container pertama.

Hal yang paling sering bikin gagal di ThinkCentre: Secure Boot masih aktif, virtualisasi belum di-enable di BIOS, atau IP/gateway salah isi.

Biar saya sesuaikan instruksinya persis dengan punyamu — ThinkCentre tipe apa (misalnya M710q / M920q / M90q), RAM & SSD-nya berapa, dan di router IP network-nya 192.168.x.x atau 10.x.x.x?
