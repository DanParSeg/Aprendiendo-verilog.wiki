He implementado una ALU pequeñita, que tiene 4 operaciones, y luego un módulo que la usa

```
//parameters:
// clk_in: clock input
// param1: parameter 1 (8 bits)
// param2: parameter 2 (8 bits)
// op: operation (2 bits)
  // 00: param1
  // 01: param2
  // 02: add
  // 03: sub
// result: result (8 bits)

module alu(input clk_in, input [7:0] param1, input [7:0] param2, input [1:0] op, output [7:0] result);

  
    always @(posedge clk_in) begin // when clock is rising, the result is calculated
      case (op)
        //2'b00: result_reg <= param1 + param2;
        //2'b01: result_reg <= param1 - param2;
        2'b00: result <= param1;
        2'b01: result <= param2;
        2'b10: result <= param1 + param2;
        2'b11: result <= param1 - param2;
      endcase
    end
  
    assign result = result;// result is assigned to the output
endmodule

module alu_main (input clk_in, input [1:0] op, output [7:0] result);
    wire [7:0] result_wire;
    wire [7:0] param1;
    wire [7:0] param2;
    assign param1 = 8'b00000011;
    assign param2 = 8'b00000010;
    alu alu1(clk_in, param1, param2, op, result_wire);
    assign result = result_wire;
endmodule

```