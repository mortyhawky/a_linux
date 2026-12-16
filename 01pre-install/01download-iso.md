#### 1.1 Acquire an installation image
 [Download](https://archlinux.org/download)

Prepare environment
```bash
echo $ARCH_VERSION
export ARCH_VERSION="$(date +%Y.%m).01"\
&& echo $ARCH_VERSION

# using ls
cd /a/linux/arch/01pre-install/ && ls -AGhlv
# using eza
cd /a/linux/arch/01pre-install/ && ll

rm -frv arch*iso* *sums.txt *.pgp ; ls -AGhlv
rm -frv arch*iso* *sums.txt *.pgp ; ll

sudo pacman -S wget xclip --needed
grep -i --color clipboard $XDG_CONFIG_HOME/nvim/lua/phaeno/options.lua
grep -i --color clipboard $XDG_CONFIG_HOME/nvim/lua/morty/options.lua
```

ctrl+n to toggle numbers in nvim
Download iso and verification data
```bash
ping -c4 "https://mirror.archlinux.no"
wget "https://mirror.archlinux.no/iso/${ARCH_VERSION}/archlinux-${ARCH_VERSION}-x86_64.iso.sig"

ping -c4 -4 "fastly.mirror.pkgbuild.com"
wget "https://fastly.mirror.pkgbuild.com/iso/${ARCH_VERSION}/archlinux-${ARCH_VERSION}-x86_64.iso.sig"

wget https://archlinux.org/iso/$ARCH_VERSION/sha256sums.txt && ll
wget https://archlinux.org/iso/$ARCH_VERSION/b2sums.txt     && ll

wget "https://mirror.neuf.no/archlinux/iso/${ARCH_VERSION}/archlinux-${ARCH_VERSION}-x86_64.iso"
ll
```

Or run the script:
01-download-iso.sh
