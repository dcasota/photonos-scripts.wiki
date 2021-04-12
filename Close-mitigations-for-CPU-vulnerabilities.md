Beginning with Photon OS 4.0 mitigations for CPU vulnerabilities are directly listed using lscpu.

```
lscpu
[...]
Vulnerability Itlb multihit:     KVM: Mitigation: VMX unsupported
Vulnerability L1tf:              Mitigation; PTE Inversion
Vulnerability Mds:               Mitigation; Clear CPU buffers; SMT Host state unknown
Vulnerability Meltdown:          Mitigation; PTI
Vulnerability Spec store bypass: Vulnerable
Vulnerability Spectre v1:        Mitigation; usercopy/swapgs barriers and __user pointer sanitization
Vulnerability Spectre v2:        Mitigation; Full generic retpoline, STIBP disabled, RSB filling
Vulnerability Srbds:             Not affected
Vulnerability Tsx async abort:   Mitigation; Clear CPU buffers; SMT Host state unknown
```



```
cp /boot/grub/grub.cfg /boot/grub/grub.org
sed "s/linux \/boot\/\$photon_linux root=\$rootpartition init=\/lib\/systemd\/systemd loglevel=3 ro console=tty1 console=ttyS0,115200n8 earlyprintk=ttyS0,115200 fsck.repair=yes rootdelay=300/linux \/boot\/\$photon_linux root=\$rootpartition init=\/lib\/systemd\/systemd loglevel=3 ro console=ttyS0,115200n8 console=tty1 console=ttyS0 earlyprintk=ttyS0 fsck.repair=yes rootdelay=300 noibrs noibpb nopti nospectre_v2 nospectre_v1 L1tf=flush,nosmt no_stf_barrier mds=full,nosmt tsx=on tsx_async_abort=full,nosmt mitigations=auto,nosmt spec_store_bypass_disable=on/" /boot/grub/grub.org > /boot/grub/grub.cfg
```



```
lscpu
[...]
Vulnerability Itlb multihit:     KVM: Mitigation: VMX unsupported
Vulnerability L1tf:              Mitigation; PTE Inversion
Vulnerability Mds:               Vulnerable; SMT Host state unknown
Vulnerability Meltdown:          Vulnerable
Vulnerability Spec store bypass: Vulnerable
Vulnerability Spectre v1:        Vulnerable: __user pointer sanitization and usercopy barriers only; no swapgs barriers
Vulnerability Spectre v2:        Vulnerable, STIBP: disabled
Vulnerability Srbds:             Not affected
Vulnerability Tsx async abort:   Vulnerable
```
