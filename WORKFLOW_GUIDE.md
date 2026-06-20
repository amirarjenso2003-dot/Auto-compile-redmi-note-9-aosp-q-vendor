# GitHub Actions Workflow Guide - Hand Warmer Kernel

**Project:** Hand Warmer Kernel  
**Developer:** Kitsunednm  
**Source:** https://github.com/mk7x7/NaomixBangKernel

## 📋 Daftar Isi

- [Cara Kerja Workflow](#cara-kerja-workflow)
- [Trigger Events](#trigger-events)
- [Build Process](#build-process)
- [Artifacts](#artifacts)
- [Release Management](#release-management)
- [Troubleshooting](#troubleshooting)

## Cara Kerja Workflow

### Alur Eksekusi

```
Push/PR/Manual Trigger
        ↓
Checkout Code
        ↓
Install Dependencies (build-essential, gcc, etc)
        ↓
Clone Kernel Source (mk7x7/NaomixBangKernel)
        ↓
Run build.sh (compile Hand Warmer Kernel)
        ↓
Rename Image.gz-dtb → hand-warmer-kernel.img
        ↓
Check Output (verify hand-warmer-kernel.img exists)
        ↓
Upload Artifacts (kernel image, config, vmlinux)
        ↓
Create Release (if tagged)
        ↓
Build Summary
```

## Trigger Events

### 1. **Push ke Main Branch**

Otomatis trigger setiap ada push:

```bash
git push origin main
```

### 2. **Pull Request ke Main Branch**

Otomatis trigger setiap ada PR:

```bash
git pull-request origin main
```

### 3. **Manual Trigger (GitHub Web)**

1. Pergi ke **Actions** tab
2. Klik **Hand Warmer Kernel Build**
3. Klik **Run workflow**
4. Klik **Run workflow** lagi untuk confirm

### 4. **Scheduled (Weekly)**

Otomatis run setiap Minggu jam 00:00 UTC:

```yaml
schedule:
  - cron: '0 0 * * 0'  # Every Sunday at 00:00 UTC
```

## Build Process

### Step 1: Checkout Repository
```yaml
- name: Checkout repository
  uses: actions/checkout@v4
```
Mengambil code dari repository.

### Step 2: Install Dependencies
```yaml
- name: Install dependencies
  run: |
    sudo apt-get update
    sudo apt-get install -y \
      build-essential \
      git \
      ...
```
Install packages yang diperlukan untuk compile kernel.

### Step 3: Clone Kernel Source
```yaml
- name: Clone kernel source (mk7x7/NaomixBangKernel)
  run: |
    git clone --depth=1 https://github.com/mk7x7/NaomixBangKernel.git kernel_source
```
Clone kernel source dari GitHub (hanya latest commit untuk hemat space).

**Source Info:**
- **Developer**: Kitsunednm
- **Source Repo**: https://github.com/mk7x7/NaomixBangKernel

### Step 4: Build Hand Warmer Kernel
```yaml
- name: Build Hand Warmer Kernel
  run: |
    cd kernel_source
    ./build.sh
  timeout-minutes: 120
```
Jalankan `build.sh` dengan timeout 2 jam. Ini step paling lama.

### Step 5: Rename Kernel Image
```yaml
- name: Rename kernel image to Hand Warmer
  run: |
    cd kernel_source
    cp out/arch/arm64/boot/Image.gz-dtb out/arch/arm64/boot/hand-warmer-kernel.img
```
Rename dari `Image.gz-dtb` → `hand-warmer-kernel.img`

### Step 6: Verify Build Output
```yaml
- name: Check build output
  run: |
    # Check apakah hand-warmer-kernel.img exists
    # Jika tidak ada → build failed
```

### Step 7: Upload Artifacts
```yaml
- name: Upload Hand Warmer Kernel
  uses: actions/upload-artifact@v4
  with:
    name: hand-warmer-kernel
    path: kernel_source/out/arch/arm64/boot/hand-warmer-kernel.img
    retention-days: 60
```

### Step 8: Create Release (If Tagged)
```yaml
- name: Create Release
  if: startsWith(github.ref, 'refs/tags/')
  uses: softprops/action-gh-release@v1
```
Jika ada git tag, otomatis buat release dengan Hand Warmer Kernel image.

## Artifacts

### Apa itu Artifacts?

Artifacts adalah file yang di-upload ke GitHub setelah workflow selesai. Bisa di-download di Actions tab.

### Jenis Artifacts

| Artifact | File | Size | Durasi |
|----------|------|------|--------|
| **hand-warmer-kernel** | `hand-warmer-kernel.img` | ~10-20 MB | 60 hari |
| **kernel-config** | `.config` | ~100-200 KB | 30 hari |
| **vmlinux** | `vmlinux` | ~100-200 MB | 30 hari |
| **build-info** | `build-info.txt` | ~1 KB | 30 hari |

### Cara Download Artifacts

1. Pergi ke **Actions** tab
2. Klik workflow yang selesai
3. Scroll ke bawah ke section **Artifacts**
4. Klik artifact yang ingin di-download (misal: `hand-warmer-kernel`)
5. Zip file akan di-download otomatis

```
hand-warmer-kernel.zip
├── hand-warmer-kernel.img
```

## Release Management

### Cara Membuat Release Otomatis

Release dibuat otomatis ketika Anda membuat git tag.

#### Metode 1: Via Command Line

```bash
# Buat tag dengan message
git tag -a v1.0.0 -m "Hand Warmer Kernel v1.0.0"

# Push tag ke GitHub
git push origin v1.0.0
```

#### Metode 2: Via GitHub Web

1. Pergi ke **Releases** tab
2. Klik **Create a new release**
3. Isi:
   - **Tag**: `v1.0.0`
   - **Title**: `Hand Warmer Kernel v1.0.0`
   - **Description**: Deskripsi release
4. Klik **Publish release**

### Workflow akan:

1. ✅ Compile Hand Warmer Kernel
2. ✅ Buat release page
3. ✅ Upload kernel image (hand-warmer-kernel.img)
4. ✅ Upload kernel config

**Release Info akan include:**
- Developer: Kitsunednm
- Source: https://github.com/mk7x7/NaomixBangKernel
- Device: Redmi Note 9 (Merlin)

### Cara Download dari Release

1. Pergi ke **Releases** tab
2. Klik release yang diinginkan
3. Download file di section **Assets** (hand-warmer-kernel.img)

## Troubleshooting

### ❌ Build Failed

**Langkah diagnosa:**

1. Pergi ke Actions → workflow yang failed
2. Klik workflow untuk expand details
3. Cari step yang merah (failed)
4. Baca error message
5. Cek common issues di bawah

**Common Issues:**

#### Issue 1: Kernel Source Clone Failed
```
error: unable to access 'https://github.com/mk7x7/NaomixBangKernel.git'
```
**Solusi:**
- Check internet connection di GitHub Actions server
- Kernel repo mungkin down → tunggu dan retry
- Fork kernel repo sendiri jika sering error

#### Issue 2: Dependencies Install Failed
```
E: Unable to locate package xyz
```
**Solusi:**
- Update packages list terlebih dahulu
- Ubah APT sources jika perlu

#### Issue 3: Compile Error
```
error: undefined reference to 'symbol'
```
**Solusi:**
- Check kernel source compatibility
- Lihat `.config` artifact untuk debugging
- Download `vmlinux` untuk analisis lebih lanjut

#### Issue 4: Timeout
```
The operation timed out after 120 minutes
```
**Solusi:**
- Compiler lebih slow dari yang diperkirakan
- Ubah timeout di workflow: `timeout-minutes: 180` (3 jam)
- Optimize build dengan ccache

### ⏱️ Build Terlalu Lama

**Cara optimize:**

1. Disable debug symbols:
   ```
   CONFIG_DEBUG_INFO=n
   ```

2. Enable ccache:
   ```yaml
   - uses: hendrikmuhs/ccache-action@v1.2
   ```

3. Disable unnecessary features di `.config`

### 📦 Artifact Tidak Ada

**Kemungkinan:**
- Build failed → artifact tidak di-upload
- Artifact sudah expired (retention days habis)
- File path tidak cocok

**Solusi:**
- Pastikan build success
- Check artifact retention days di workflow
- Download sebelum expiry

### 🔐 Permission Denied

Jika error "Permission denied":
- Check if build script executable: `chmod +x build.sh`
- Check file permissions di repo

## Advanced Configuration

### Ubah Schedule Build

Edit `.github/workflows/kernel-build.yml`:

```yaml
schedule:
  - cron: '0 0 * * 0'  # Current: Every Sunday at 00:00 UTC
```

Cron format: `minute hour day_of_month month day_of_week`

Contoh:
- `0 12 * * *` → Setiap hari jam 12:00 UTC
- `0 0 * * 1` → Setiap Senin jam 00:00 UTC
- `0 */6 * * *` → Setiap 6 jam

### Ubah Artifact Retention

Edit `.github/workflows/kernel-build.yml`:

```yaml
retention-days: 60  # Ubah retention period (dalam hari)
```

### Ubah Timeout Build

Edit `.github/workflows/kernel-build.yml`:

```yaml
timeout-minutes: 120  # Ubah timeout (dalam menit)
```

### Tambah Custom Step

Contoh: Send notification ke Telegram:

```yaml
- name: Notify Telegram
  if: always()
  run: |
    curl -X POST \
      -d "text=Hand Warmer Kernel build status: ${{ job.status }}" \
      https://api.telegram.org/botTOKEN/sendMessage?chat_id=CHATID
```

## Environment Variables

Untuk akses secrets (PAT, API keys, etc):

```yaml
env:
  GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}  # Built-in
  CUSTOM_TOKEN: ${{ secrets.CUSTOM_TOKEN }}  # Custom secret
```

Buat secret di: **Settings → Secrets and variables → Actions**

## Developer Info

- **Project Name**: Hand Warmer Kernel
- **Developer**: Kitsunednm
- **Kernel Source**: https://github.com/mk7x7/NaomixBangKernel
- **Device Target**: Redmi Note 9 (Merlin)

---

**Last Updated**: 2024
**Status**: Active ✅
**Developer**: Kitsunednm
**Source**: github.com/mk7x7/NaomixBangKernel
