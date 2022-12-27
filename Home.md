En esta wiki voy a contar mi experiencia con este tutorial, la placa Alhambra II y Ubuntu 20

[https://github.com/Obijuan/open-fpga-verilog-tutorial/wiki/Cap%C3%ADtulo-1%3A-%C2%A1Hola-mundo%21-Setbit](https://github.com/Obijuan/open-fpga-verilog-tutorial/wiki/Cap%C3%ADtulo-1%3A-%C2%A1Hola-mundo%21-Setbit)

No tengo experiencia con Verilog, pero sí con electrónica digital.

Me he dado cuenta de que en este tutorial había "escondido" soporte para la placa Alhambra II, y he intentado hacerlo funcionar. He seguido el [capitulo 0](https://github.com/Obijuan/open-fpga-verilog-tutorial/wiki/Cap%C3%ADtulo-0%3A-you-are-leaving-the-privative-sector) sin problemas.

Al llegar al [capitulo 1](https://github.com/Obijuan/open-fpga-verilog-tutorial/wiki/Cap%C3%ADtulo-1%3A-%C2%A1Hola-mundo%21-Setbit) me he encontrado que no podía subir a mi FPGA el .bin

daba el error: `nextpnr-ice40: Command not found`

lo he solucionado instalando nextpnr siguiendo este [tutorial](https://projectf.io/posts/building-ice40-fpga-toolchain/#nextpnr)
```
cd ~/src/fpga-toolchain

git clone https://github.com/YosysHQ/nextpnr nextpnr

cd nextpnr
git submodule init && git submodule update
cmake . -DARCH=ice40 -DCMAKE_INSTALL_PREFIX=/usr/local
make -j$(nproc)
make install
```

Creo que no es importante, pero lo he instalado aquí: 
```
open-fpga-install/install.tmp$ ls
arachne-pnr  icestorm  nextpnr  yosys
```
Y ya tengo el primer LED de mi FPGA encendido! :D

Quiero trabajar con vscode, así que instalo una extensión de verilog. Solo sudo tenía permisos de escritura, así que ejecuto
```
sudo chmod -R 777 Alhambra_II/
```

Apagar un led es muy fácil pero encender otro es más complicado. He visto que hay un fichero .pcf que tiene esta línea:
```
set_io A 45 #LED0
```
Para cambiar el led miro el pinout de mi FPGA
![image](https://user-images.githubusercontent.com/44481578/209695644-c8e025f0-c42f-4574-ada0-f83a24de5863.png)

Lo cambio al 43 y funciona :D
