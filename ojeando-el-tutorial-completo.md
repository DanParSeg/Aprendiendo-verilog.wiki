Todo parece funcionar bien, como Alhambra tiene 8 LEDs he decidido mostrar 8 valores en vez de 4

```
set_io data[0] 37 #LED 0
set_io data[1] 38 #LED 1
set_io data[2] 39 #LED 2
set_io data[3] 41 #LED 3
set_io data[4] 42 #LED 0
set_io data[5] 43 #LED 1
set_io data[6] 44 #LED 2
set_io data[7] 45 #LED 3
```
```
module Fport(output [7:0] data);
wire [7:0] data;
  assign data = 8'b11111111;
endmodule
```

Y funciona :D

No me apetece probar la puerta not con entradas y salidas, pero sí quiero hacer un contador binario. La puerta not es bastante sencilla
```
assign B = ~A;
```

Estoy ejecutando este comando para hacer mis pruebas, es útil :)
```
make && iceprog *.bin && make clean
```
para aprovechar los 8 leds, he puesto:

```
set_io clk 49 #CLK input pin

set_io data[25] 37 #LED 0
set_io data[24] 38 #LED 1
set_io data[23] 39 #LED 2
set_io data[22] 41 #LED 3
set_io data[21] 42 #LED 0
set_io data[20] 43 #LED 1
set_io data[19] 44 #LED 2
set_io data[18] 45 #LED 3
```

está bien que sea tan fácil, nada de circuitos sumadores, simplemente:
```
//-- Sensible al flanco de subida
always @(posedge clk) begin
	//-- Incrementar el registro
	data <= data + 1;
end
```
y Verilog genera todos esos circuitos dentro de la FPGA :D

Estoy ignorando de momento los bancos de pruebas, parecen un poco complejos, luego vuelvo a ellos.

El capítulo 5 es un prescaler, un contador que devuelve su bit más significativo. Interesante para usar parámetros:
```
//-- prescaler.v
//-- clk_in: señal de reloj de entrada
//-- clk_out: Señal de reloj de salida, con menor frecuencia
module prescaler(input clk_in, output clk_out);
wire clk_in;
wire clk_out;
    
//-- Numero de bits del prescaler (por defecto)
parameter N = 22;
    
//-- Registro para implementar contador de N bits
reg [N-1:0] count = 0;
    
//-- El bit más significativo se saca por la salida
assign clk_out = count[N-1];
    
//-- Contador: se incrementa en flanco de subida
always @(posedge(clk_in)) begin
  count <= count + 1;
end
    
endmodule
```
El capítulo 6 aplica un prescaler a varios circuitos, así que hay 2 ficheros, uno para definir el prescaler y otro para usarlo
Para cambiar el parámetro cambiamos N1
```
prescaler #(.N(N1))
  Pres1(
    .clk_in(clk_base),
    .clk_out(D1)
  );
```

también se puede poner 
```
prescaler #(.N(1))
```
Voy a saltarme los registros de momento, aunque no parecen muy complejos. El multiplexor del capitulo 11 es interesante
```
//-- Implementacion del multiplexor
always @(sel or val0 or val1)
  if (sel==0)
    data <= val0;
  else
    data <= val1;
```
entiendo que esto significa:
"comprueba todo el rato si alguno de estos valores ha cambiado, entonces ejecuta esto"
"si el selector está a 0, asigna data a val0 etc"
Cómo se hará un multiplexor genérico?

En el capitulo 12 aparece el multiplexor genérico
```
//-- Implementación del multiplexor de 4 a 1
always @*
  case (sel)
     0 : data <= val0;
     1 : data <= val1;
     2 : data <= val2;
     3 : data <= val3;
     default : data <= 0;
  endcase
```
Veo que ahora tenemos un "always @*", que parece que significa "si algo que se lee dentro del bloque cambia", muy útil
Pero parece que no es genérico del todo, podría ser un buen ejercicio. Aquí existen bucles o matrices bidimensionales? :P

Capítulo 13, interesante cómo usa un registro con el multiplexor y la puerta not, pero nada nuevo :)
Capítulo 15, Generar frecuencias con prescalers, esto es poco más que encender un led. Lo de usar un comparador para resetear un contador es bastante útil, pero ya lo conocía.
Capítulo 20, esto de momento no lo necesito, pero usé el módulo de icestudio para comunicarme con mi Hormiga, así que no creo que sea tan complicado.

Capitulo 22 muy interesante.
TODAS las entradas de reloj se deben conectar directamente a un único reloj
Esta regla nos prohibe conectar a la entrada del reloj cualquier otra cosa que NO sea el reloj del sistema
Cómo hago si quiero que un circuito vaya a una frecuencia distinta entonces? Por ejemplo, si tengo el procesador completamente hecho

Todos los elementos que lleven reloj, serán sensibles al mismo flanco.
Esto es bastante lógico, creo que todos los circuitos que he hecho ya tenían esto en cuenta

Todas las entradas de los circuitos combinacionales deben estar conectadas a salidas de circuitos secuenciales
Esto es una de las cosas que no hacía bien en mi procesador Hormiga y me dio problemas.
Hacer procesadores monociclo que cumplan esto puede ser complejo, es mucho más sencillo que un ciclo de reloj esté compuesto de varias subinstrucciones con registros entre ellas.

prohibido conectar las salidas a las entradas del propio combinacional, esto es, nada de conectar la salida de una puerta not a su entrada. A ver, esto es bastante lógico aunque ahora tengo curiosidad, cómo se comporta esto en la fpga? imagino que parpadea incluso más rápido que la señal de clock.

Capítulo 23 FSM :D
esto no tiene nada nuevo, es un multiplexor al que se le conectan cosas a las entradas y se eligen cosas con el selector. Obviamente, tenemos que sincronizar la salida del multiplexor o pasan cosas raras

Capítulo 26 ROM
```
//-- Fichero rom32x4.v
`default_nettype none

module rom32x4 (input clk,
                input wire [4:0] addr,
                output reg [3:0] data);

  //-- Memoria
  reg [3:0] rom [0:31];

  //-- Proceso de acceso a la memoria. 
  //-- Se ha elegido flanco de bajada en este ejemplo, pero
  //-- funciona igual si es de subida
  always @(negedge clk) begin
    data <= rom[addr];
  end

//-- Inicializacion de la memoria. 
//-- Solo se dan valores a las 8 primeras posiciones
//-- El resto permanecera a 0
  initial begin
    rom[0] = 4'h0; 
    rom[1] = 4'h1;
    rom[2] = 4'h2;
    rom[3] = 4'h3;
    rom[4] = 4'h4; 
    rom[5] = 4'h5;
    rom[6] = 4'h6;
    rom[7] = 4'h7;
   end
endmodule
```
Está bien saber cómo se crea una ROM, imagino que una RAM será igual, pero añadimos proceso para escribir
También dice cómo cargar una ROM desde un fichero

En el capítulo 27 tenemos una ROM genérica

Y en el 28 una RAM genérica, que es como había dicho

29: puertas triestado, muy importantes para hacer buses de datos si queremos hacerlo bien
```assign salida = (enable) ? entrada : 1'bz;```
El sintetizador reconoce que es una puerta triestado porque se le asigna el valor z cuando enable es 0
dice que "de momento conviene NO USARLAS EN NUESTROS DISEÑOS"
Jo, vale, dice que usemos multiplexores, es una opción pero eso no es realmente un bus. Yo las sustituiría por una puerta OR y me aseguraría de que todos a la salida sueltan 0s a menos que les toque escribir en el bus

30: procesadooooor
pero bueno microbio no tiene ALU? voy a implementarle una ALU entonces :P
"Ahora que tenemos herramientas libres para crear hardware ya no hay límite. Entre todos podemos mejorar y ampliar el patrimonio tecnológico de la humanidad con nuestras aportaciones hardware. Ahora tenemos la libertad para poderlo hacer. ¡Hagámoslo!"

Bueno, en la siguiente página de wiki voy a implementar una ALU sencilla, voy a intentar que se ajuste al set de instrucciones del RISC-V, pero no prometo nada. Soy capaz de implementar un RISC-V de 0?