## Notizen

Übersetzen von experimenteller Firmware auf Basis von Gluon next:
```
nohup time make update | tee -a build.log
nohup time make GLUON_TARGET=ramips-mt7621 GLUON_DEVICES=zyxel-nwa50ax V=s | tee -a build.log
nohup time make GLUON_TARGET=ath79-generic GLUON_DEVICES=tp-link-tl-wr1043n-v5 V=s | tee -a build.log
```