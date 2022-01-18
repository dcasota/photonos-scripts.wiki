The make process is quite simple.
```
tar install -y cdrkit unzip
wget https://github.com/ventoy/vhdiso/archive/refs/tags/v3.0.zip
unzip v3.0.zip
cd vhdiso-3.0/
chmod a+x ./mkvhdboot.sh
./mkvhdiso.sh
```