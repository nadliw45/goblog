---
author: redaksi
tags:
- Kripto
- Blockchain
- Testnet
date: 2026-12-08T01:08:00+07:00
image: /gambar/testnet-nilly.png
title: Mengenal Testnet Nilly: Launchpad Memecoin di Base Sepolia
draft: false
url: /testnet-nilly-launchpad-memecoin
---

## Mengenal Testnet Nilly: Launchpad Memecoin di Base Sepolia

Satu lagi launchpad memecoin yang sedang ramai diuji: **nilly**, dengan tagline *"something from nothing"*. Nilly adalah launchpad tempat siapa pun bisa meluncurkan coin hanya dalam satu transaksi, memperdagangkannya di bonding curve, lalu "meluluskannya" (graduate) ke pool likuiditasnya sendiri.

Versi mainnet-nya dirancang berjalan di jaringan Zero dengan $ZRO sebagai mata uang kuotasi. Saat ini yang sudah bisa dicoba publik adalah **testnet-nya di Base Sepolia** (chain ID 84532) yang memakai test ETH — gratis dan tidak bernilai uang asli. Meski masih testnet, aktivitasnya sudah ramai. Saat artikel ini ditulis, statistik di halaman utamanya menunjukkan lebih dari **46 ribu coin** telah diluncurkan, **4.670 coin** sudah graduate, dengan **82 ribu trade** dan **41 ribu wallet** dalam ekosistemnya.

## Cara Kerja: Launch, Curve, Graduate

Siklus hidup sebuah coin di nilly cukup sederhana:

**1. Launch.** Kreator cukup mengisi nama, ticker, gambar (wajib), deskripsi, dan tautan sosial. Ada opsi creator tax 0–5% yang terkunci selamanya, pembagian fee ke maksimal 10 wallet, serta pembelian pertama (first buy) dalam transaksi yang sama. Total suplai setiap coin adalah **1 miliar token**, tanpa mint tambahan, tanpa owner, dan tanpa blacklist. Tidak ada biaya launch, tetapi ada **deposit 0,0001 ETH** yang dikembalikan saat coin graduate — dan menjadi milik nilly jika coin dibiarkan seminggu tanpa perdagangan nyata.

**2. Bonding curve.** Sebanyak **793,1 juta token** dijual melalui kurva constant-product bergaya pump.fun. Harga naik seiring pembelian. Setiap trade dikenai fee **1%**, ditambah creator tax bila kreator mengaturnya. Sniper yang masuk di detik-detik awal dikenai biaya hingga 99%, sementara kreator dan wallet pembagi fee dikecualikan — mekanisme anti-sniper yang menarik.

**3. Graduate.** Jika kurva terisi penuh (total pembelian sekitar 0,03 ETH di testnet), coin keluar dari kurva dan membuka pool-nya sendiri pada harga terakhir kurva, dengan **likuiditas terkunci selamanya**. Nilly mengambil 2% dari dana yang terkumpul di kurva sebagai fee graduation.

Setelah graduate, ada fitur **community takeover**: komunitas bisa mengambil alih coin apabila kreatornya diam selama 14 hari atau membuang (dump) lebih dari 90% kepemilikannya.

## Sistem Poin dan Misi Testnet

Seperti testnet pada umumnya, nilly memberi poin untuk aktivitas on-chain. Misi yang tampil di halaman Points saat ini antara lain:

| Misi | Poin | Perkiraan Biaya |
| --- | --- | --- |
| Connect wallet | 250 | Gratis |
| Trade (beli coin apa pun) | 250 | ±0,0001 ETH |
| Launch coin pertama | 1.000 | ±0,0001 ETH |
| Copy coin | 500 | Kecil |
| Takeover coin | 1.000 | Setelah graduate |
| Graduate coin | 25.000 | Total buy ±0,03 ETH |
| Referral | 50 per wallet baru | Gratis |
| Trade harian | 1 per trade (maks. 100/hari) | ±0,0001 ETH per trade |

Menurut dokumentasinya, poin ini nantinya memberi **akses awal (early access)** saat nilly meluncur ke mainnet dan menentukan **prioritas whitelist NFT nilly**. Tetapi perlu digarisbawahi: poin **bukan token**, dan **tidak ada janji airdrop** atau pembayaran apa pun. Aturannya pun bisa berubah selama testnet berjalan. Situsnya menyatakan testnet tidak akan dihapus (wipe) dan poin tidak akan direset.

## Cara Ikut Testnet Nilly

1. **Siapkan wallet EVM** seperti MetaMask atau Rabby.
2. **Tambahkan jaringan Base Sepolia**: chain ID `84532`, RPC `https://sepolia.base.org`, explorer `https://sepolia.basescan.org`.
3. **Ambil test ETH gratis.** Nilly tidak menjalankan faucet sendiri karena dianggap mudah disalahgunakan; halaman faucet-nya mengarahkan ke faucet Coinbase Developer Platform, Superchain, Alchemy, QuickNode, thirdweb, dan Google Cloud Web3. ETH di Ethereum Sepolia juga bisa di-bridge ke Base Sepolia lewat Superbridge. Ingat: **jangan pernah membayar untuk test ETH**.
4. **Connect wallet** di [testnet.nilly.fun](https://testnet.nilly.fun), lalu kerjakan misi secara berurutan: trade kecil, launch coin, copy, dan terakhir graduate yang poinnya paling besar.

Sebagai gambaran, 0,01 ETH testnet sudah cukup untuk launch dan trade. Untuk mengejar graduate, siapkan total sekitar 0,04 ETH supaya ada cadangan untuk gas.

## Catatan Keamanan

Karena ini testnet, risiko dana riil memang tidak ada. Namun kebiasaan amannya tetap sama: jangan pernah membagikan seed phrase atau private key, periksa selalu domain `testnet.nilly.fun` dan jaringan **Base Sepolia** sebelum menandatangani transaksi, dan gunakan wallet khusus testnet bila memungkinkan.

Artikel ini hanya dokumentasi dan rangkuman informasi, **bukan saran finansial**. Selalu lakukan riset sendiri (DYOR).

*Sumber: dokumentasi resmi nilly (testnet.nilly.fun/docs), halaman Points dan Faucet nilly, serta data on-chain Base Sepolia per 8 Desember 2026.*
