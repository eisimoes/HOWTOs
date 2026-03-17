## Guia de configuração do adaptador Ugreen AX900 no Debian Linux

### Referências:
- https://github.com/shenmintao/aic8800d80

### Sequência de passos:

1. Clonar o repositório:

```
# git clone https://github.com/shenmintao/aic8800d80.git
```

2. Copiar o firmware:

```
# cd aic8800d80
# cp -R ./fw/aic8800D80 /lib/firmware/
```

3. Copiar o driver:

```
# mkdir /usr/src/aic8800-1.0.0
# cp -R ./* /usr/src/aic8800-1.0.0/
```

4. Criar o arquivo dkms.conf

```
# cat > /usr/src/aic8800-1.0.0/dkms.conf << EOF
PACKAGE_NAME="aic8800"
PACKAGE_VERSION="1.0.0"
MAKE="KVER=${kernelver} 'make' -C drivers/aic8800"
CLEAN="KVER=${kernelver} 'make' -C drivers/aic8800 clean"

# Módulo principal (aic8800_fdrv)
BUILT_MODULE_NAME[0]="aic8800_fdrv"
BUILT_MODULE_LOCATION[0]="drivers/aic8800/aic8800_fdrv"
DEST_MODULE_LOCATION[0]="/updates/dkms"

# Módulo de carregamento de firmware (aic_load_fw)
BUILT_MODULE_NAME[1]="aic_load_fw"
BUILT_MODULE_LOCATION[1]="drivers/aic8800/aic_load_fw"
DEST_MODULE_LOCATION[1]="/updates/dkms"

AUTOINSTALL="yes"
EOF
```

5. Criar regras para o UDEV

```
# cat > /lib/udev/rules.d/99-aic.rules << EOF
KERNEL=="sd*", ATTRS{idVendor}=="a69c", ATTRS{idProduct}=="5723", RUN+="/usr/sbin/usb_modeswitch -KQ -v a69c -p 5723"
EOF
```

6. Configurar o DKMS

```
# dkms add -m aic8800 -v 1.0.0
# dkms build -m aic8800 -v 1.0.0
# dkms install -m aic8800 -v 1.0.0
```