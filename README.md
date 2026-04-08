# Command Reference

Commands used across each phase of the research. All commands were run on a Debian-based Linux workstation unless otherwise noted. Device commands were executed via ADB or an SSH session to the analysis server.

## Factory Image Extraction

### Android 8 (Pixel 2 XL, Taimen)

Factory image: `taimen-opd1.170816.010-factory-c796ddb4.zip`

```
unzip taimen-opd1.170816.010-factory-c796ddb4.zip
cd taimen-opd1.170816.010
unzip image-taimen-opd1.170816.010.zip
simg2img system.img system_raw.img

sudo mkdir -p /mnt/system_mount
sudo mount -o loop,ro system_raw.img /mnt/system_mount
cp /mnt/system_mount/lib64/libart.so libart_android8.so
sudo umount /mnt/system_mount
```

Pre-APEX layout, so `libart.so` sits directly under `lib64/`.

### Android 14 (Pixel 7, Panther)

Factory image: `panther-ap2a.240905.003-factory-55a88575.zip`

```
unzip panther-ap2a.240905.003-factory-55a88575.zip
cd panther-ap2a.240905.003
unzip image-panther-ap2a.240905.003.zip
simg2img system.img system_raw.img

sudo mount -o loop,ro system_raw.img /mnt/system_mount

cp /mnt/system_mount/system/apex/com.android.art.apex .
unzip com.android.art.apex -d art_apex/

sudo mount -o loop,ro art_apex/apex_payload.img /mnt/apex_mount
cp /mnt/apex_mount/lib64/libart.so libart_14.so
sudo umount /mnt/apex_mount
sudo umount /mnt/system_mount
```

Android 10 onward, `libart.so` lives inside the ART APEX module, so the APEX payload has to be mounted separately.

### Android 15 (Pixel 7, direct device pull)

```
adb pull /apex/com.android.art/lib64/libart.so libart_15.so
```

### Android 15 engineering build (CI)

Source: ci.android.com, branch `aosp-android-latest-release`, build 14981173. Artifact: `aosp_cf_arm64_only_phone-symbols-14981173.zip`. Downloaded via browser due to authentication.

```
unzip aosp_cf_arm64_only_phone-symbols-14981173.zip -d symbols/
```

`libart.so` ends up at `symbols/out/target/product/vsoc_arm64_only/symbols/apex/com.android.art/lib64/libart.so`.

## Binary Classification and Symbol Counting

Run against each extracted `libart.so`.

```
file libart.so
nm libart.so | wc -l
nm -D libart.so | wc -l
readelf --syms libart.so | wc -l
readelf --dyn-syms libart.so | wc -l
readelf -S libart.so
readelf -S libart.so | grep -E "symtab|strtab|debug|gnu_debugdata"

nm libart.so > all_symbols.txt
grep "\.cc\|\.cpp\|\.h" all_symbols.txt | wc -l
```

`file` reports stripped vs not stripped. `nm` covers static symbols, `nm -D` covers dynamic. `readelf -S` is used to confirm whether `.symtab`, `.strtab`, `.debug_*`, and `.gnu_debugdata` sections are present.

## MiniDebugInfo Extraction (Android 15)

```
aarch64-linux-gnu-objcopy --dump-section .gnu_debugdata=libart_15.dbg.xz libart_15.so
xz -d libart_15.dbg.xz
file libart_15.dbg
readelf -s libart_15.dbg | wc -l
readelf -S libart_15.dbg
readelf -s libart_15.dbg > symbols_15.txt
```

`.gnu_debugdata` is an xz-compressed mini ELF embedded in the stripped binary. Decompressing it gives a small symbol table that survives stripping.

## Dynamic Symbol Overlap Analysis (Phase 3)

```
CI_LIBART="symbols/out/target/product/vsoc_arm64_only/symbols/apex/com.android.art/lib64/libart.so"

nm -D libart_user.so | awk '{print $NF}' | sort -u > user_dynamic.txt
nm -D "$CI_LIBART"   | awk '{print $NF}' | sort -u > ci_dynamic.txt

wc -l user_dynamic.txt
wc -l ci_dynamic.txt

comm -12 user_dynamic.txt ci_dynamic.txt | wc -l
comm -23 user_dynamic.txt ci_dynamic.txt | wc -l
comm -13 user_dynamic.txt ci_dynamic.txt | wc -l
```

`comm -12` gives the shared set, `-23` gives user-only, `-13` gives CI-only.

## Memory Map Extraction (Phase 4)

### Android 7 emulator

Pixel 1 XL, Android 7.1.1 (Nougat, API 25), x86_64.

```
adb shell ps | grep system_server
adb shell su -c "cat /proc/[pid]/maps" > android7_system_server_maps.txt
grep -i "rosalloc\|dalvik" android7_system_server_maps.txt > android7_rosalloc.txt
wc -l android7_rosalloc.txt
```

### Android 15 (Pixel 7)

```
adb shell su -c "ps -A | grep system_server"
adb shell su -c "cat /proc/[pid]/maps" > pixel7_android15_system_maps.txt
grep -i "rosalloc\|dalvik" pixel7_android15_system_maps.txt > pixel7_rosalloc.txt
wc -l pixel7_rosalloc.txt
```

## Android 8 Baseline Replication (GDB)

Android 8.0 emulator, x86_64, engineering build.

```
nm libart.so | grep "_ZN3art7Runtime9instance_E"
# 0070a980 ... _ZN3art7Runtime9instance_E

adb forward tcp:5039 tcp:5039
gdb
(gdb) x/1xw 0xaecee980
# 0xaecee980 <_ZN3art7Runtime9instance_E>: 0xaedbaa80
```

## Frida-Based Validation (Android 15, Pixel 7)

All scripts injected into PID 32359 on the rooted Pixel 7.

### Runtime instance recovery

```
var base = Process.getModuleByName('libart.so').base;
console.log('libart base: ' + base);

var instancePtr = base.add(0xc0d238);
console.log('instance_E at: ' + instancePtr);
console.log('Runtime object at: ' + instancePtr.readPointer());
```

Output:

```
libart base: 0x7125386000
instance_E at: 0x7125f93238
Runtime object at: 0xb400007227ddcc40
```

### DWARF offset cross-application

Offsets pulled from the CI engineering build using `readelf -wi`: `heap_` at `0x0200`, `thread_list_` at `0x0248`, `bump_pointer_space_` at `0x0338`.

```
var runtime = ptr(0x7227ddcc40);
console.log('Runtime:          ' + runtime);
console.log('heap_ (+0x200):   ' + runtime.add(0x200).readPointer());
console.log('thread_list_ (+0x248): ' + runtime.add(0x248).readPointer());

var heap = runtime.add(0x200).readPointer();
console.log('bump_pointer_space_ (+0x338): ' + heap.add(0x338).readPointer());
```

Output:

```
Runtime:                0x7227ddcc40
heap_ (+0x200):         0xb4000071e7ddecf0
thread_list_ (+0x248):  0xb400007257de2010
bump_pointer_space_ (+0x338): 0xb400007297de6210
```

### MTE tag stripping

```
var tagged = instancePtr.readPointer();
var untagged = ptr(tagged.toString().replace(/^0x[0-9a-f]{2}/, '0x00'));
console.log('MTE tagged pointer:  ' + tagged);
console.log('Untagged pointer:    ' + untagged);
console.log('Tag byte:            ' + tagged.toString().slice(2,4).toUpperCase());
```

Output:

```
MTE tagged pointer:  0xb400007227ddcc40
Untagged pointer:    0x7227ddcc40
Tag byte:            B4
```

### Runtime object hex dump

```
console.log(hexdump(runtimePtr, {length: 256}));
```

## DWARF Offset Extraction from Engineering Build

```
CI_LIBART="symbols/out/target/product/vsoc_arm64_only/symbols/apex/com.android.art/lib64/libart.so"

readelf -wi "$CI_LIBART" > dwarf_full.txt

grep -A5 "DW_AT_name.*heap_\|DW_AT_name.*thread_list_\|DW_AT_name.*class_linker_" dwarf_full.txt
```

Key results:

```
heap_:               DW_AT_data_member_location (0x0200)
thread_list_:        DW_AT_data_member_location (0x0248)
bump_pointer_space_: DW_AT_data_member_location (0x0338)
```
