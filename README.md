# Rensenware-Reverse-Engineering
Static binary analysis and PE32 triage documentation for Rensenware

▸ Repositori Rensenware-Reverse-Engineering mendokumentasikan triage awal dan analisis biner statis sampel Rensenware.exe berbasis PE32 serta .NET CLR
▸ Identitas biner mencatat ukuran 115200 byte arsitektur x86 32-bit compiler cli hash MD5 60335edf459643a87168da8ed74c2b60 hash SHA-256 7bf5623f0a10dfa148a35bebd899b7758612f1693d2a9910f716cf15a921a76a serta informasi PDB rensenWare.pdb dengan GUID 8824fbac-4559-4b11-80df-f355788dacd4
▸ Pemeriksaan metadata assembly melalui monodis menunjukkan nama rensenWare versi 1.0.0.0 pada runtime v4.0.30319 dengan PublicKey kosong atau Zero sized public key
▸ Pemetaan struktur pada Ghidra mengidentifikasi bagian Headers .text .rsrc .reloc dan Debug Data titik masuk entry di alamat 0x0041977a yang meneruskan eksekusi ke MSCOREE.DLL::_CorExeMain serta fungsi terkelola seperti StartDecrypt_Click dan ButtonIV_Click
▸ Analisis Defined Strings memuat 461 entri yang mengungkap ekstensi target dokumen media arsip dan kode ekstensi hasil enkripsi .RENSENWARE nilai hex 64 karakter serta jalur berkas kunci dan IV yaitu randomkey.bin dan randomiv.bin
