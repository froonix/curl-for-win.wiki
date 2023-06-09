Getestet mit: Debian 12 (Bookworm; RC4; 2023-06-09)

## System vorbereiten

```bash
sudo dpkg --add-architecture i386
sudo apt clean && sudo apt update

sudo apt install curl git gpg python3-pefile make cmake htop autoconf \
                 automake autopoint libtool zip time jq dos2unix golang \
                 nasm clang mingw-w64 rsync llvm-15 wine32:i386 clang-15 \
                 lld-15 osslsigncode secure-delete wine64 llvm

# Workaround für fehlendes llvm-windres! (Ist vielleicht irgendwann nicht mehr notwendig.)
sudo update-alternatives --install /usr/bin/llvm-windres llvm-windres /usr/bin/llvm-windres-15 50
```

## Build erstellen

```bash
# git clone https://github.com/froonix/curl-for-win.git

cd curl-for-win
# git checkout fnx/v8.1.x
git checkout v8.1.2_3+fnx2
git pull origin

git clean -df
CW_JOBS="$(nproc)" \
CW_CONFIG=main-x86-fnx-noh3 \
CW_REVISION=3+fnx2 \
./_build.sh
```