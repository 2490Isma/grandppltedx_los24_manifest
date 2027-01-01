# LineageOS 24.0 (Android 17) — Samsung Galaxy J2 Prime / Grand Prime+ (`grandppltedx`)

## 1. Inicializar y sincronizar
```bash
mkdir -p ~/los24 && cd ~/los24
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs
mkdir -p .repo/local_manifests
curl -fsSL https://raw.githubusercontent.com/2490Isma/grandppltedx_los24_manifest/main/grandppltedx.xml -o .repo/local_manifests/grandppltedx.xml
repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags
```

## 2. Aplicar parches (Linux 3.18 / MT6737T / Camera2 / USB `adbd_mtk`)
```bash
cd ~/los24
bash device/samsung/grandppltedx/patches/apply-patches.sh "$(pwd)"
```

## 3. Compilar `systemimage` y armar el `.zip` flasheable
```bash
cd ~/los24 && \
source build/envsetup.sh && \
lunch lineage_grandppltedx-cp2a-userdebug && \
mka systemimage -j$(nproc) && \
rm -rf ~/out_zip && mkdir -p ~/out_zip && \
git clone --depth 1 https://github.com/2490Isma/grandppltedx_los24_manifest.git /tmp/los24_base && \
cp -a /tmp/los24_base/base_zip/. ~/out_zip/ && rm -rf /tmp/los24_base && \
cd ~/out_zip && \
simg2img ~/los24/out/target/product/grandppltedx/system.img system.img && \
gzip -1 -f system.img && \
OUT_ZIP="$HOME/lineage-24.0-$(date +%Y%m%d)-UNOFFICIAL-grandppltedx-2g.zip" && \
rm -f "$OUT_ZIP" && zip -r0 "$OUT_ZIP" . && ls -lh "$OUT_ZIP"
```
