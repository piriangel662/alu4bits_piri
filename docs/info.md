<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

Se diseño esta ALU combinacional de 4 bits estructurada para integrarse con la interfaz estándar de Tiny Tapeout. El diseño está construido de forma modular y estructural en Verilog, partiendo de celdas lógicas básicas, hasta un multiplexor de 8 canales por 8 bits que selecciona la operación activa mediante las señales de control M y S[1:0]. Puede utilizar 4 operaciones aritmeticas, siendo esta la suma, resta, multiplicacion y division, asi como tambien usar las operaciones logicas AND, OR, NAND Y NOR.

## How to test

Sintetizo e implemento tt_um_alu_top en mi tarjeta de desarrollo o placa portadora de Tiny Tapeout asignando ui_in, uo_out, uio_in y uio_out a los pines correspondientes.

Configuro A y B en ui_in[7:0] y selecciono M y S[1:0] en uio_in[2:0].

Observo el resultado de 8 bits en uo_out[7:0] y las banderas (cout_sum, bout_sub, err_div) en uio_out[5:3].

## External hardware

Para utilizar esta ALU se pueden utilizar FPGA basicas, displays de 7 segmentos, ESP32, ARDUINO, etc.
