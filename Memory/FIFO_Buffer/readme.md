# FIFO Buffer

[← Memories](../readme.md) · [Board guide](../../FPGA_PrjImg/Readme.md)

A **First In, First Out** buffer: data comes out in the same order it went in, like a queue. It stores 8 words of 4 bits, says when it is **full** or **empty**, and is described in both VHDL and Verilog.

> The VHDL simulation gives the expected results. The [findings](#findings-from-the-simulation) and [known issues](#known-issues) explain what is still being improved.

## How It Works

<p align="center">
  <img src="FIFO_Img/FIFO_Block.svg" alt="FIFO concept: data enters on one side and leaves on the other" width="620"/>
</p>

| Signal | Direction | Bits | Description |
|---|:---:|:---:|---|
| `clk` | In | 1 | Clock, active on the rising edge |
| `rst` | In | 1 | Asynchronous reset: empties the buffer |
| `wr_ena` | In | 1 | Write a word |
| `rd_ena` | In | 1 | Read a word |
| `data_write` | In | 4 | Data to store |
| `data_read` | Out | 4 | Oldest word in the buffer while `rd_ena` is `1`, otherwise 0 |
| `empty` | Out | 1 | There is nothing to read |
| `full` | Out | 1 | There is no space left to write |

The design has three modules:

| Module | Job |
|---|---|
| **FIFO** | Top level: connects the other two |
| **FIFO_Ctrl** | Keeps a **write pointer** and a **read pointer**, and calculates `full` and `empty` |
| **RegFile** | Stores the words. It ignores writes when the buffer is full |

Each write moves the write pointer forward, and each read moves the read pointer. When the two pointers meet:

```
after a write  ──►  the writer caught up with the reader  ──►  FULL
after a read   ──►  the reader caught up with the writer  ──►  EMPTY
```

## Code

### VHDL

<details>
<summary><b>FIFO (top level)</b></summary>

```vhdl
--*********************** FIFO Buffer ***********************--
--***********************************************************--

--******************* LIBRARY DEFINITION ********************--
--***********************************************************--
LIBRARY IEEE;
USE IEEE.STD_LOGIC_1164.ALL;
USE IEEE.NUMERIC_STD.ALL;

--***************** ENITY = Inputs Outputs ******************--
--***********************************************************--
ENTITY FIFO IS
	GENERIC (DATA_WIDTH: integer :=4;  -- Size of the data to be written in memory
				ADDR_LENGTH: integer:=3); -- Size of the memory address a.k.a # of positions
	PORT(		
		clk 					: IN STD_LOGIC;											-- Clock Input
		rst					: IN STD_LOGIC;											-- Reset
		rd_ena				: IN STD_LOGIC;											-- Read Enable
		wr_ena				: IN STD_LOGIC;											-- Write Enable
		data_write			: IN STD_LOGIC_VECTOR (DATA_WIDTH-1 DOWNTO 0);	-- Data to be written
		empty					: OUT STD_LOGIC;											-- Buffer is empty
		full					: OUT STD_LOGIC;											-- Buffer is full
		data_read			: OUT STD_LOGIC_VECTOR (DATA_WIDTH-1 DOWNTO 0)  -- Data read from Buffer // (;) if Test signals enable
--		wrptrnxt_test		: OUT STD_LOGIC_VECTOR (ADDR_LENGTH-1 DOWNTO 0);-- Test signals
--		rdptrnxt_test		: OUT STD_LOGIC_VECTOR (ADDR_LENGTH-1 DOWNTO 0) -- Test signals
);
END ENTITY FIFO;

ARCHITECTURE arch OF FIFO IS

--******************* Auxiliary cables **********************--
--***********************************************************--

	SIGNAL WrAddr_aux 	: STD_LOGIC_VECTOR (ADDR_LENGTH-1 DOWNTO 0); -- Write Address from Ctrl to RegFile
	SIGNAL ReAddr_aux		: STD_LOGIC_VECTOR (ADDR_LENGTH-1 DOWNTO 0); -- Read Address from Ctrl to RegFile
	SIGNAL full_aux		: STD_LOGIC; 											-- Auxiliary cable for full buffer signal
	
BEGIN

-- Auxiliary cable for full buffer signal
full 	<= full_aux;

--****************** Module Parameterization ****************--
--***********************************************************--

------------------------------------
-- Control Block Buffer FIFO 
control_fifo: ENTITY work.fifo_ctrl
		PORT MAP(
		
		clk 				=> clk,			
		rst				=> rst,
		rd_ena			=> rd_ena,			
		wr_ena			=> wr_ena,			
		empty				=> empty,			
		full				=> full_aux,			
		w_addr			=> WrAddr_aux,			
		r_addr			=> ReAddr_aux	  -- (,) if Test signals enable
--		wrptr_nxt_test => wrptrnxt_test,-- Test signals	
--		rdptr_nxt_test => rdptrnxt_test -- Test signals
		);
		
------------------------------------
-- Register File Buffer FIFO 
RegisterFile: ENTITY work.RegFile
		PORT MAP(
		clk 				=> clk,			
		rd_ena			=> rd_ena,			
		wr_ena			=> wr_ena,
		data_write		=> data_write,		
		full				=> full_aux,			
		w_addr			=> WrAddr_aux,			
		r_addr			=> ReAddr_aux,
		data_read		=> data_read
		);
END ARCHITECTURE arch;
```

</details>

<details>
<summary><b>FIFO control</b></summary>

```vhdl
--********************** FIFO Control ***********************--
--***********************************************************--

--******************* LIBRARY DEFINITION ********************--
--***********************************************************--
LIBRARY IEEE;
USE IEEE.STD_LOGIC_1164.ALL;
USE IEEE.NUMERIC_STD.ALL;

--***************** ENITY = Inputs Outputs ******************--
--***********************************************************--
ENTITY FIFO_ctrl IS
	GENERIC (ADDR_LENGTH: integer:=3); -- Size of the memory address a.k.a # of positions
	PORT(		
		clk 					: IN STD_LOGIC;											-- Clock Input
		rst					: IN STD_LOGIC;											-- Reset
		rd_ena				: IN STD_LOGIC;											-- Read Enable
		wr_ena				: IN STD_LOGIC;											-- Write Enable
		empty					: OUT STD_LOGIC;											-- Buffer is empty
		full					: OUT STD_LOGIC;											-- Buffer is full
		w_addr				: OUT STD_LOGIC_VECTOR (ADDR_LENGTH-1 DOWNTO 0);-- Write Address
		r_addr				: OUT STD_LOGIC_VECTOR (ADDR_LENGTH-1 DOWNTO 0) -- Read Address -- (;) if Test signals enable
--		wrptr_nxt_test		: OUT STD_LOGIC_VECTOR (ADDR_LENGTH-1 DOWNTO 0);-- Test signals
--		rdptr_nxt_test		: OUT STD_LOGIC_VECTOR (ADDR_LENGTH-1 DOWNTO 0) -- Test signals
);
END ENTITY FIFO_ctrl;

ARCHITECTURE functional OF FIFO_ctrl IS

--******************* Auxiliary cables **********************--
--***********************************************************--

-- wrptr --> write pointer register - Current Position of Write Pointer
-- wrnxt --> write pointer next - To be next posiiont of Write pointer
-- wraux --> write pointer aux -  Handles the + 1 Adder creation
-- rdptr --> read pointer register- Current Position of Read Pointer
-- rdnxt --> read pointer next - To be next posiiont of Read pointer
-- rdaux --> read pointer aux -  Handles the + 1 Adder creation
	
	SIGNAL wrptr, wrnxt, wraux		: STD_LOGIC_VECTOR (ADDR_LENGTH-1 DOWNTO 0);
	SIGNAL rdptr, rdnxt, rdaux		: STD_LOGIC_VECTOR (ADDR_LENGTH-1 DOWNTO 0);
	
	SIGNAL full_buff, full_aux		: STD_LOGIC;							-- Auxiliary cable for Full Buffer signal
	SIGNAL empty_buff, empty_aux	: STD_LOGIC;							-- Auxiliary cable for Empty Buffer signal
	SIGNAL WrRe_op						: STD_LOGIC_VECTOR (1 DOWNTO 0);	-- Auxiliary cable for Wr and Rd enables signals

--****************** Control of FIFO Buffer *****************--
--***********************************************************--
BEGIN

------------------------------------------------------------
-- Additonal Logic
WrRe_op <= wr_ena & rd_ena;						-- Concatenation of Wr and Rd enables to use it in the CASE Statement
wraux <= STD_LOGIC_VECTOR(UNSIGNED(wrptr)+1);-- Adder creation
rdaux <= STD_LOGIC_VECTOR(UNSIGNED(rdptr)+1);-- Adder creation

------------------------------------------------------------
-- Sequential Process
Sequential:PROCESS (clk, rst, wrnxt, rdnxt, full_aux, empty_aux)
	BEGIN 
		IF (rst='1')THEN
			wrptr 		<= (OTHERS => '0');
			rdptr 		<= (OTHERS => '0');
			full_buff	<= '0';
			empty_buff 	<= '1';
			
		ELSIF (rising_edge(clk)) THEN
			wrptr 		<= wrnxt;
			rdptr 		<= rdnxt;
			full_buff	<= full_aux;
			empty_buff 	<= empty_aux;
		END IF;
	END PROCESS;

------------------------------------------------------------
-- Combinational Process
Combinational:PROCESS (wrptr, wraux, rdptr, rdaux, WrRe_op, empty_buff, full_buff)
	BEGIN
		CASE WrRe_op IS
			WHEN "00" => -- When there is no Read or Write Operation
							wrnxt 		<= wrptr;
							rdnxt 		<= rdptr;
							full_aux		<= full_buff;
							empty_aux	<= empty_buff;
				
			WHEN "01" => -- When there is Read Operation
							wrnxt 		<= wrptr;
							rdnxt 		<= rdptr;
							full_aux		<= full_buff;
							empty_aux	<= empty_buff;
							IF (empty_buff /= '1')THEN 
								rdnxt		<= rdaux;
								full_aux	<= '0'; 
								IF (rdaux = wrptr) THEN-- If both signals are equal, it means the Read pointer catched up to the Write pointer
									empty_aux	<= '1';
								ELSE
									empty_aux	<= empty_buff;
								END IF;
							END IF;
				
			WHEN "10" => -- When there is Write Operation
							wrnxt 		<= wrptr;
							rdnxt 		<= rdptr;
							full_aux		<= full_buff;
							empty_aux	<= empty_buff;
							IF (full_buff /= '1')THEN 
								wrnxt 	<=	wraux;
								empty_aux<='0';
								IF (wraux = rdptr) THEN-- If both signals are equal, it means the Write pointer catched up to the Read pointer
									full_aux	<='1';
								ELSE
								full_aux		<= full_buff;
								END IF;
							END IF;
					
			WHEN OTHERS => -- When there is both a Read and Write Operation
							wrnxt 		<=	wraux;
							rdnxt 		<=	rdaux;
							full_aux		<=	full_buff;
							empty_aux	<=	empty_buff;		
		END CASE;
		
	END PROCESS;

------------------------------------------------------------
-- Output signals assignments
w_addr			<= wrptr;
r_addr			<= rdptr;
full				<= full_buff;
empty				<= empty_buff;
--wrptr_nxt_test	<= wrnxt; -- Test signals
--rdptr_nxt_test	<= rdnxt; -- Test signals

END ARCHITECTURE functional;
```

</details>

<details>
<summary><b>Register file</b></summary>

```vhdl
--**************** Register File Buffer FIFO ****************--
--***********************************************************--

--******************* LIBRARY DEFINITION ********************--
--***********************************************************--
LIBRARY IEEE;
USE IEEE.STD_LOGIC_1164.ALL;
USE IEEE.NUMERIC_STD.ALL;

--***************** ENITY = Inputs Outputs ******************--
--***********************************************************--
ENTITY RegFile IS
	GENERIC (DATA_WIDTH: integer :=4;  -- Size of the data to be written in memory
				ADDR_LENGTH: integer:=3); -- Size of the memory address a.k.a # of positions
	PORT(		
		clk 					: IN STD_LOGIC;											-- Clock Input
		rd_ena				: IN STD_LOGIC;											-- Read Enable
		wr_ena				: IN STD_LOGIC;											-- Write Enable
		data_write			: IN STD_LOGIC_VECTOR (DATA_WIDTH-1 DOWNTO 0);	-- Data to be written
		w_addr				: IN STD_LOGIC_VECTOR (ADDR_LENGTH-1 DOWNTO 0);	-- Addres to write
		r_addr				: IN STD_LOGIC_VECTOR (ADDR_LENGTH-1 DOWNTO 0);	-- Addres to read
		full					: IN STD_LOGIC;										  	-- Buffer is full
		data_read			: OUT STD_LOGIC_VECTOR (DATA_WIDTH-1 DOWNTO 0) 	-- Data read from Buffer
);
END ENTITY RegFile;

ARCHITECTURE arch OF RegFile IS

--******************* Auxiliary cables **********************--
--***********************************************************--

	TYPE mem_2d IS ARRAY(0 TO 2**ADDR_LENGTH-1) OF STD_LOGIC_VECTOR(DATA_WIDTH-1 DOWNTO 0);-- Register File Declaration a.k.a Buffer
	SIGNAL reg_file : mem_2d := (OTHERS => "XXXX");	
	
	SIGNAL Wr_aux	: STD_LOGIC; -- Auxiliary cable for write enable
	
BEGIN
-- Auxiliary cable for write enable
Wr_aux<= (wr_ena AND (NOT full));

--****************** Module Parameterization ****************--
--***********************************************************--

------------------------------------------------------------
	WRITE_PROCESS: PROCESS (clk, Wr_aux, w_addr, data_write)
	BEGIN 
		IF (rising_edge(clk)) THEN
	--WRITE
			IF (Wr_aux = '1') THEN
				reg_file(to_integer(unsigned(w_addr)))<= data_write;
			END IF;
		END IF;
	END PROCESS;
	
------------------------------------------------------------
	READ_PROCESS: PROCESS (rd_ena, reg_file, r_addr)
	BEGIN 
	--READ
		IF (rd_ena='1') THEN
			data_read<=reg_file(to_integer(unsigned(r_addr)));
		ELSE
			data_read <= (OTHERS => '0');
		END IF;
	END PROCESS;
END ARCHITECTURE arch;
```

</details>

<details>
<summary><b>Testbench</b></summary>

```vhdl
--************************ Test Bench ***********************--
--***********************************************************--

--******************* LIBRARY DEFINITION ********************--
--***********************************************************--
LIBRARY IEEE;
USE IEEE.STD_LOGIC_1164.ALL;
USE IEEE.NUMERIC_STD.ALL;

--***************** ENITY = Inputs Outputs ******************--
--***********************************************************--
ENTITY FIFO_tb IS
	GENERIC (DATA_WIDTH: integer :=4;	-- Size of the data to be written in memory
				ADDR_LENGTH: integer:=3);	-- Size of the memory address a.k.a # of positions

END ENTITY FIFO_tb;

ARCHITECTURE rt1 OF FIFO_tb IS

--******************** Testbench Signals ********************--
--***********************************************************--

	SIGNAL clk_tb      	      			: STD_LOGIC := '1';
	SIGNAL rst_tb, rd_ena_tb, wr_ena_tb	: STD_LOGIC;
	SIGNAL data_write_tb, data_read_tb		: STD_LOGIC_VECTOR (DATA_WIDTH-1 DOWNTO 0);
	SIGNAL empty_tb, full_tb				: STD_LOGIC;
--	SIGNAL rdptr_nxt_tb,wrptr_nxt_tb: STD_LOGIC_VECTOR (ADDR_LENGTH-1 DOWNTO 0);-- Test signals
	
BEGIN

-- 50MHz clock generation------------------------	
	clk_tb <= not clk_tb after 10ns; -- 50MHz clock generation 
												-- Every 40 ns one full cycle

--************** Instatiating Device Under Test *************--
--***********************************************************--
	
	DUT_fifo: ENTITY work.FIFO
	PORT MAP(	
		clk 					=> clk_tb,
		rst					=> rst_tb,
		rd_ena				=> rd_ena_tb,
		wr_ena				=> wr_ena_tb,
		data_write			=> data_write_tb,
		empty					=> empty_tb,
		full					=> full_tb,
		data_read			=> data_read_tb -- (,) if Test signals enable
--		wrptrnxt_test		=> wrptr_nxt_tb,-- Test signal
--		rdptrnxt_test		=> rdptr_nxt_tb -- Test signal
	);
	
--************** Input Test Signals Generation **************--
--***********************************************************--
Testbench: PROCESS BEGIN
------------------------------------------------------------	
				-- TEST VECTOR 0 Start
				rst_tb 			<= '1';
				rd_ena_tb 		<= '0';
				wr_ena_tb 		<= '0';
				data_write_tb	<="0000";
				WAIT FOR 40 ns; 
	
				-- TEST VECTOR 1 Check Empty Signal
				rst_tb 			<= '0';
				rd_ena_tb  		<= '0';
				wr_ena_tb 		<= '0';
				data_write_tb	<="0000";
				WAIT FOR 40 ns;

------------------------------------------------------------					
		-- Writing data to the buffer		
				-- TEST VECTOR 2 Write pos#0
				rst_tb 			<= '0';
				rd_ena_tb  		<= '0';
				wr_ena_tb 		<= '1';
				data_write_tb 	<="0000";	
				WAIT FOR 20 ns;

				-- TEST VECTOR 3 Write pos#1					
				rst_tb 			<= '0';
				rd_ena_tb 		<= '0';
				wr_ena_tb 		<= '1';
				data_write_tb	<="0001";	
				WAIT FOR 20 ns; 
		
				-- TEST VECTOR 4 Write pos#2					
				rst_tb			<= '0';
				rd_ena_tb 		<= '0';
				wr_ena_tb 		<= '1';
				data_write_tb	<="0010";	
				WAIT FOR 20 ns;
				
				-- TEST VECTOR 5 Write pos#3					
				rst_tb			<= '0';
				rd_ena_tb	 	<= '0';
				wr_ena_tb 		<= '1';
				data_write_tb	<="0011";		
				WAIT FOR 20 ns;
------------------------------------------------------------				
		-- Reading data from the buffer	
				-- TEST VECTOR 6 Read pos#0
				rst_tb 			<= '0';
				rd_ena_tb  		<= '1';
				wr_ena_tb 		<= '0';
				data_write_tb 	<="0000";	
				WAIT FOR 20 ns;

------------------------------------------------------------					
		-- Writing data to the buffer
				-- TEST VECTOR 7 Write pos#4					
				rst_tb			<= '0';
				rd_ena_tb 		<= '0';
				wr_ena_tb 		<= '1';
				data_write_tb	<="0100";	
				WAIT FOR 20 ns;
			
				-- TEST VECTOR 8 Write pos#5					
				rst_tb			<= '0';
				rd_ena_tb 		<= '0';
				wr_ena_tb 		<= '1';
				data_write_tb	<="0101";	
				WAIT FOR 20 ns; 
				
				-- TEST VECTOR 9 Write pos#6					
				rst_tb			<= '0';
				rd_ena_tb  		<= '0';
				wr_ena_tb 		<= '1';
				data_write_tb	<="0110";	
				WAIT FOR 20 ns;
				
				-- TEST VECTOR 10 Write pos#7					
				rst_tb			<= '0';
				rd_ena_tb  		<= '0';
				wr_ena_tb 		<= '1';
				data_write_tb 	<="0111";
				WAIT FOR 20 ns;
				
				-- TEST VECTOR 11 Write pos#8 a.k.a full buffer					
				rst_tb			<= '0';
				rd_ena_tb  		<= '0';
				wr_ena_tb 		<= '1';
				data_write_tb 	<="1000";
				WAIT FOR 20 ns;

------------------------------------------------------------					
		-- Reading data from the buffer	
				-- TEST VECTOR 12 Read pos#0
				rst_tb 			<= '0';
				rd_ena_tb  		<= '1';
				wr_ena_tb 		<= '0';
				data_write_tb 	<="0000";	
				WAIT FOR 20 ns;
				
				-- TEST VECTOR 13 Read pos#1				
				rst_tb 			<= '0';
				rd_ena_tb  		<= '1';
				wr_ena_tb 		<= '0';
				data_write_tb 	<="0000";	
				WAIT FOR 20 ns;
				
				-- TEST VECTOR 14 Read pos#2					
				rst_tb 			<= '0';
				rd_ena_tb  		<= '1';
				wr_ena_tb 		<= '0';
				data_write_tb	<="0000";	
				WAIT FOR 20 ns;
				
				-- TEST VECTOR 15 Read pos#3					
				rst_tb 			<= '0';
				rd_ena_tb  		<= '1';
				wr_ena_tb 		<= '0';
				data_write_tb 	<="0000";	
				WAIT FOR 20 ns;
				
				-- TEST VECTOR 16 Read pos#4					
				rst_tb 			<= '0';
				rd_ena_tb  		<= '1';
				wr_ena_tb 		<= '0';
				data_write_tb 	<="0000";	
				WAIT FOR 20 ns;
				
				-- TEST VECTOR 17 Read pos#5					
				rst_tb 			<= '0';
				rd_ena_tb  		<= '1';
				wr_ena_tb 		<= '0';
				data_write_tb 	<="0000";	
				WAIT FOR 20 ns;
				
				-- TEST VECTOR 18 Read pos#6					
				rst_tb 			<= '0';
				rd_ena_tb  		<= '1';
				wr_ena_tb 		<= '0';
				data_write_tb 	<="0000";	
				WAIT FOR 20 ns;
				
				-- TEST VECTOR 19 Read pos#7					
				rst_tb 			<= '0';
				rd_ena_tb  		<= '1';
				wr_ena_tb 		<= '0';
				data_write_tb 	<="0000";	
				WAIT FOR 20 ns;

	END PROCESS Testbench ;

END ARCHITECTURE rt1;
```

</details>

### Verilog

<details>
<summary><b>FIFO (top level)</b></summary>

```verilog
//*********************** FIFO Buffer ***********************--
//***********************************************************--

//**************** Module Inputs and Outputs ****************--
//***********************************************************--
module FIFO 
#(
  parameter Data_Width = 4, // Size of the data to be written in memory
            Addr_Width = 3  // Size of the memory address a.k.a # of positions
)
(  
    input wire clk,											// Clock Input
    input wire rst,								   		// Reset
	 input wire rd_ena,								   	// Read Enable
	 input wire wr_ena,								   	// Write Enable
    input wire [(Data_Width-1):0] data_write,		// Data to be written
	 output wire empty,										// Buffer is empty
	 output reg full,											// Buffer is full
	 output wire [(Data_Width-1):0] data_read			// Data read from Buffer // (, ) if Test signals enable
//	 output wire [(Addr_Width-1):0] wrptrnxt_test,	// Test signals
//    output wire [(Addr_Width-1):0] rdptrnxt_test	// Test signals
);

//******************* Auxiliary cables **********************--
//***********************************************************--

wire [(Addr_Width-1):0] WrAddr_aux; // Write Address from Ctrl to RegFile
wire [(Addr_Width-1):0] RdAddr_aux; // Read Address from Ctrl to RegFile
wire full_aux; 							// Auxiliary cable for full buffer signal

// Auxiliary cable for full buffer signal
always @(*)
	begin
		full	=	full_aux;
	end	


//****************** Module Parameterization ****************--
//***********************************************************--

//------------------------------------
// Control Block Buffer FIFO
FIFO_Ctrl control_fifo(
				 .clk(clk), .rst(rst),
				 .rd_ena(rd_ena),.wr_ena(wr_ena),
				 .empty(empty),.full(full_aux),
				 .w_addr(WrAddr_aux),.r_addr(RdAddr_aux)								// (,) if Test signals enable
//				 .wrptr_nxt_test(wrptrnxt_test),.rdptr_nxt_test(rdptrnxt_test) // Test signals
				 );
				 
//------------------------------------
// Register File Buffer FIFO
RegFile register_file(
				 .clk(clk), 
				 .rd_ena(rd_ena),.wr_ena(wr_ena),
				 .data_write(data_write),.full(full_aux),
				 .w_addr(WrAddr_aux),.r_addr(RdAddr_aux),
				 .data_read(data_read)
				 );
endmodule
```

</details>

<details>
<summary><b>FIFO control</b></summary>

```verilog
//********************** FIFO Control ***********************--
//***********************************************************--

//**************** Module Inputs and Outputs ****************--
//***********************************************************--
module FIFO_Ctrl 
#(
  parameter Addr_Width = 3  // Size of the memory address a.k.a # of positions
)
(  
    input wire clk,											// Clock Input
    input wire rst,								   		// Reset
	 input wire rd_ena,								   	// Read Enable
	 input wire wr_ena,								   	// Write Enable
	 output reg empty,										// Buffer is empty
	 output reg full,											// Buffer is full
	 output reg [(Addr_Width-1):0] w_addr,				// Write Address
	 output reg [(Addr_Width-1):0] r_addr				// Data read from memory // (,) if Test signals enable
//	 output reg [(Addr_Width-1):0] wrptr_nxt_test,	// Test signals
//  output reg [(Addr_Width-1):0] rdptr_nxt_test	// Test signals
);

//******************* Auxiliary cables **********************--
//***********************************************************--

// wrptr --> write pointer register - Current Position of Write Pointer
// wrnxt --> write pointer next - To be next posiiont of Write pointer
// wraux --> write pointer aux -  Handles the + 1 Adder creation
// rdptr --> read pointer register- Current Position of Read Pointer
// rdnxt --> read pointer next - To be next posiiont of Read pointer
// rdaux --> read pointer aux -  Handles the + 1 Adder creation

reg [(Addr_Width-1):0] wrptr, wrnxt, wraux;
reg [(Addr_Width-1):0] rdptr, rdnxt, rdaux;

reg full_buff, full_aux;	// Auxiliary cable for Full Buffer signal
reg empty_buff, empty_aux;	// Auxiliary cable for Empty Buffer signal
reg [1:0]WrRe_op;				// Auxiliary cable for Wr and Rd enables signals

always @(*)
	begin
		WrRe_op <= {wr_ena, rd_ena};	// Concatenation of Wr and Rd enables to use it in the CASE Statement
		wraux <= wrptr + 1'b1;			// Adder creation
		rdaux <= rdptr + 1'b1;			// Adder creation
	end

//****************** Module Parameterization ****************--
//***********************************************************--

//------------------------------------------------------------
// Sequential Process
always@(posedge clk, posedge rst)
	begin
		if(rst)
			begin
				wrptr 		<= 3'b000;
				rdptr 		<= 3'b000;
				full_buff	<= 1'b0;
				empty_buff 	<= 1'b1;
			end
		else if (clk)
			begin
				wrptr 		<= wrnxt;
				rdptr 		<= rdnxt;
				full_buff	<= full_aux;
				empty_buff 	<= empty_aux;
			end	
	end

//------------------------------------------------------------
// Combinational Process -------// Note:Use Blocking Assignments
always@(wrptr, wraux, rdptr, rdaux, WrRe_op, empty_buff, full_buff)
	begin
		case(WrRe_op)
			2'b00    : 	// When there is no Read or Write Operation
							begin	
								wrnxt 		= wrptr;
								rdnxt 		= rdptr;
								full_aux		= full_buff;
								empty_aux	= empty_buff;
							end 
							
			2'b01    : 	// When there is Read Operation
							begin
								wrnxt 		= wrptr;
								rdnxt 		= rdptr;
								full_aux		= full_buff;
								empty_aux	= empty_buff;
								if(empty_buff !== 1'b1) // If both signals are equal, it means the Read pointer catched up to the Write pointer
																//	(empty not equal to 1, including x and z)
									begin
										rdnxt		= rdaux;
										full_aux	= 1'b0;
									if(rdaux === wrptr) // If both signals are equal, it means the Read pointer catched up to the Write pointer
															  // (rdaux equal to wrptr, including x and z)
											empty_aux	= 1'b1;
									else
											empty_aux	= empty_buff;
									end
							end 
							
			2'b10    : // When there is Write Operation
							begin
								wrnxt 		= wrptr;
								rdnxt 		= rdptr;
								full_aux		= full_buff;
								empty_aux	= empty_buff;
								if(full_buff  !== 1'b1)	// If both signals are equal, it means the Write pointer catched up to the Read pointer
																// full_buff not equal to 1, including x and z
									begin
										wrnxt 	=	wraux;
										empty_aux=1'b0;
									if(wraux === rdptr)	// If both signals are equal, it means the Write pointer catched up to the Read pointer
																// wraux equal to rdptr, including x and z
											full_aux	= 1'b1;
									else
											full_aux	= full_buff;
									end
							end
							
			2'b11		: // When there is both a Read and Write Operation
							begin	
								wrnxt 		=	wraux;
								rdnxt 		=	rdaux;
								full_aux		=	full_buff;
								empty_aux	=	empty_buff;
							end 
		endcase
	end

//------------------------------------------------------------
// Output signals assignments	
always @(*)
	begin
		w_addr			<= wrptr;
		r_addr			<= rdptr;
		full				<= full_buff;
		empty				<= empty_buff;
//		wrptr_nxt_test	<= wrptr; // Test signals
//		rdptr_nxt_test	<= rdptr; // Test signals
	end
	
//------------------------------------------------------------
// ALWAYS REMEBER THAT 
// IF ONE WANTS TO DO MORE THAN ONE STATEMENT INSIDE THE IF STATEMENT 
// ONE HAS TO INCLUDE THE BEGIN AND END RESERVERD WORDS
endmodule
```

</details>

<details>
<summary><b>Register file</b></summary>

```verilog
//**************** Register File Buffer FIFO ****************--
//***********************************************************--

//**************** Module Inputs and Outputs ****************--
//***********************************************************--
module RegFile 
#(
  parameter Data_Width = 4, // Size of the data to be written in memory
            Addr_Width = 3  // Size of the memory address a.k.a # of positions
)
(  
    input wire clk,										// Clock Input
	 input wire rd_ena,								   // Read Enable
	 input wire wr_ena,								   // Write Enable
    input wire [(Data_Width-1):0] data_write,	// Data to be written
	 input wire [(Addr_Width-1):0] w_addr,			// Addres to write
	 input wire [(Addr_Width-1):0] r_addr,			// Addres to read
	 input wire full,										// Buffer is full
	 output wire [(Data_Width-1):0] data_read		// Data read from Buffer
 
);

//******************* Auxiliary cables **********************--
//***********************************************************--

reg [(Data_Width-1):0] reg_file [0:((2**Addr_Width)-1)]; // Register File Declaration a.k.a Buffer
reg wr_aux;	
reg [(Data_Width-1):0] data_read_aux;															// Auxiliary cable for write enable

//initialization file for the reg_file
initial
	begin
		 $readmemh("FIFO_Buffer.mif", reg_file);
	end
	
// Signals interconnections
assign data_read = data_read_aux;

// Auxiliary cable for write enable
always @(*)
	begin
		wr_aux <= (wr_ena & (~full));
	end	

//****************** Module Parameterization ****************--
//***********************************************************--

//------------------------------------------------------------
// Write Process: 
always@(posedge clk)
	begin
		if(wr_aux)
			reg_file[w_addr] <= data_write;
	end

//------------------------------------------------------------
//Read Process: 
always@(rd_ena, r_addr)
	begin
		if(rd_ena)
			data_read_aux <= reg_file[r_addr];
		else
			data_read_aux <= 4'b0000;
	end	
endmodule
```

</details>

<details>
<summary><b>Testbench</b></summary>

```verilog
//************************ Test Bench ***********************--
//***********************************************************--

module FIFO_tb
#(
  parameter Data_Width = 4, // Size of the data to be written in memory
            Addr_Width = 3  // Size of the memory address a.k.a # of positions
);

//******************** Testbench Signals ********************--
//***********************************************************--

   reg clk_tb, rst_tb;            				
   reg wr_ena_tb, rd_ena_tb;          				    			 		   		
   reg [(Data_Width-1):0] data_write_tb;
	wire empty_tb, full_tb;	
	wire [(Data_Width-1):0] data_read_tb;
//	wire [(Addr_Width-1):0] wrptr_nxt_tb, rdptr_nxt_tb; // Test signals	
		
//************** Instatiating Device Under Test *************--
//***********************************************************--

// ALLowing to change the number of bits to be used
FIFO #(.Data_Width(Data_Width),.Addr_Width(Addr_Width)) 
					DUT(.clk(clk_tb), .rst(rst_tb),
						 .rd_ena(rd_ena_tb),.wr_ena(wr_ena_tb),
						 .data_write(data_write_tb),
						 .empty(empty_tb),.full(full_tb),							
						 .data_read(data_read_tb)												// (,) if Test signals enable
//						 .wrptrnxt_test(wrptr_nxt_tb),.rdptrnxt_test(rdptr_nxt_tb)	// Test signals
						 );
						 
// 50MHz clock generation
initial clk_tb = 1;
always #10 clk_tb = ~clk_tb;// 50MHz clock generation 
									 // Every 20 ns one full cycle
initial begin

//************** Input Test Signals Generation **************--
//***********************************************************--

//----------------------------------------------------------	
				// TEST VECTOR 0 Start
				rst_tb 			= 1'b1;
				rd_ena_tb 		= 1'b0;
				wr_ena_tb 		= 1'b0;
				data_write_tb	= 4'b0000;
				#40; 
	
				// TEST VECTOR 1 Check Empty Signal
				rst_tb 			= 1'b0;
				rd_ena_tb  		= 1'b0;
				wr_ena_tb 		= 1'b0;
				data_write_tb	= 4'b0000;
				#40;

//----------------------------------------------------------					
		// Writing data to the buffer		
				// TEST VECTOR 2 Write pos#0
				rst_tb 			= 1'b0;
				rd_ena_tb  		= 1'b0;
				wr_ena_tb 		= 1'b1;
				data_write_tb 	= 4'b0000;	
				#20;

				// TEST VECTOR 3 Write pos#1					
				rst_tb 			= 1'b0;
				rd_ena_tb 		= 1'b0;
				wr_ena_tb 		= 1'b1;
				data_write_tb	= 4'b0001;	
				#20; 
		
				// TEST VECTOR 4 Write pos#2					
				rst_tb			= 1'b0;
				rd_ena_tb 		= 1'b0;
				wr_ena_tb 		= 1'b1;
				data_write_tb	= 4'b0010;	
				#20;
				
				// TEST VECTOR 5 Write pos#3					
				rst_tb			= 1'b0;
				rd_ena_tb	 	= 1'b0;
				wr_ena_tb 		= 1'b1;
				data_write_tb	= 4'b0011;		
				#20;
//----------------------------------------------------------				
		// Reading data from the buffer	
				// TEST VECTOR 6 Read pos#0
				rst_tb 			= 1'b0;
				rd_ena_tb  		= 1'b1;
				wr_ena_tb 		= 1'b0;
				data_write_tb 	= 4'b0000;	
				#20;

//----------------------------------------------------------					
		// Writing data to the buffer
				// TEST VECTOR 7 Write pos#4					
				rst_tb			= 1'b0;
				rd_ena_tb 		= 1'b0;
				wr_ena_tb 		= 1'b1;
				data_write_tb	= 4'b0100;	
				#20;
			
				// TEST VECTOR 8 Write pos#5					
				rst_tb			= 1'b0;
				rd_ena_tb 		= 1'b0;
				wr_ena_tb 		= 1'b1;
				data_write_tb	= 4'b0101;	
				#20; 
				
				// TEST VECTOR 9 Write pos#6					
				rst_tb			= 1'b0;
				rd_ena_tb  		= 1'b0;
				wr_ena_tb 		= 1'b1;
				data_write_tb	= 4'b0110;	
				#20;
				
				// TEST VECTOR 10 Write pos#7					
				rst_tb			= 1'b0;
				rd_ena_tb  		= 1'b0;
				wr_ena_tb 		= 1'b1;
				data_write_tb 	= 4'b0111;
				#20;
				
				// TEST VECTOR 11 Write pos#8 a.k.a full buffer					
				rst_tb			= 1'b0;
				rd_ena_tb  		= 1'b0;
				wr_ena_tb 		= 1'b1;
				data_write_tb 	= 4'b1000;
				#20;

//----------------------------------------------------------					
		// Reading data from the buffer	
				// TEST VECTOR 12 Read pos#1
				rst_tb 			= 1'b0;
				rd_ena_tb  		= 1'b1;
				wr_ena_tb 		= 1'b0;
				data_write_tb 	= 4'b0000;	
				#20;
				
				// TEST VECTOR 13 Read pos#2				
				rst_tb 			= 1'b0;
				rd_ena_tb  		= 1'b1;
				wr_ena_tb 		= 1'b0;
				data_write_tb 	= 4'b0000;	
				#20;
				
				// TEST VECTOR 14 Read pos#3					
				rst_tb 			= 1'b0;
				rd_ena_tb  		= 1'b1;
				wr_ena_tb 		= 1'b0;
				data_write_tb	= 4'b0000;	
				#20;
				
				// TEST VECTOR 15 Read pos#4					
				rst_tb 			= 1'b0;
				rd_ena_tb  		= 1'b1;
				wr_ena_tb 		= 1'b0;
				data_write_tb 	= 4'b0000;	
				#20;
				
				// TEST VECTOR 16 Read pos#5					
				rst_tb 			= 1'b0;
				rd_ena_tb  		= 1'b1;
				wr_ena_tb 		= 1'b0;
				data_write_tb 	= 4'b0000;	
				#20;
				
				// TEST VECTOR 17 Read pos#6					
				rst_tb 			= 1'b0;
				rd_ena_tb  		= 1'b1;
				wr_ena_tb 		= 1'b0;
				data_write_tb 	= 4'b0000;	
				#20;
				
				// TEST VECTOR 18 Read pos#7					
				rst_tb 			= 1'b0;
				rd_ena_tb  		= 1'b1;
				wr_ena_tb 		= 1'b0;
				data_write_tb 	= 4'b0000;	
				#20;
				
				// TEST VECTOR 19 Read pos#0					
				rst_tb 			= 1'b0;
				rd_ena_tb  		= 1'b1;
				wr_ena_tb 		= 1'b0;
				data_write_tb 	= 4'b0000;	
				#20;
				
////----------------------------------------------------------	
////----------------------------------------------------------				
//		// Writing and Reading data to and from the buffer		
//				// TEST VECTOR 20 Write pos#0
//				rst_tb 			= 1'b0;
//				rd_ena_tb  		= 1'b0;
//				wr_ena_tb 		= 1'b1;
//				data_write_tb 	= 4'b0000;	
//				#20;
//
//				// TEST VECTOR 21 Write pos#1/ Read pos#0				
//				rst_tb 			= 1'b0;
//				rd_ena_tb 		= 1'b1;
//				wr_ena_tb 		= 1'b1;
//				data_write_tb	= 4'b0001;	
//				#20; 
//		
//				// TEST VECTOR 22 Write pos#2/ Read pos#1						
//				rst_tb			= 1'b0;
//				rd_ena_tb 		= 1'b1;
//				wr_ena_tb 		= 1'b1;
//				data_write_tb	= 4'b0010;	
//				#20;
//				
//				// TEST VECTOR 23 Write pos#3/ Read pos#2						
//				rst_tb			= 1'b0;
//				rd_ena_tb	 	= 1'b1;
//				wr_ena_tb 		= 1'b1;
//				data_write_tb	= 4'b0011;		
//				#20;
//
//				// TEST VECTOR 24 Write pos#4/ Read pos#3						
//				rst_tb			= 1'b0;
//				rd_ena_tb 		= 1'b1;
//				wr_ena_tb 		= 1'b1;
//				data_write_tb	= 4'b0100;	
//				#20;
//			
//				// TEST VECTOR 25 Write pos#5/ Read pos#4						
//				rst_tb			= 1'b0;
//				rd_ena_tb 		= 1'b1;
//				wr_ena_tb 		= 1'b1;
//				data_write_tb	= 4'b0101;	
//				#20; 
//				
//				// TEST VECTOR 26 Write pos#6/ Read pos#5						
//				rst_tb			= 1'b0;
//				rd_ena_tb  		= 1'b1;
//				wr_ena_tb 		= 1'b1;
//				data_write_tb	= 4'b0110;	
//				#20;
//				
//				// TEST VECTOR 27 Write pos#7/ Read pos#6						
//				rst_tb			= 1'b0;
//				rd_ena_tb  		= 1'b1;
//				wr_ena_tb 		= 1'b1;
//				data_write_tb 	= 4'b0111;
//				#20;
//				
//				// TEST VECTOR 28 / Read pos#7						
//				rst_tb			= 1'b0;
//				rd_ena_tb  		= 1'b1;
//				wr_ena_tb 		= 1'b0;
//				data_write_tb 	= 4'b0000;
//				#20;
end
endmodule
```

</details>

The Verilog testbench includes, as comments, the test vectors discussed in the [findings](#findings-from-the-simulation).

## RTL Generated by Quartus

| | VHDL | Verilog |
|:---:|:---:|:---:|
| **Modules** | <img src="FIFO_Img/FIFO_VHDL.svg" alt="VHDL RTL" width="420"/> | <img src="FIFO_Img/FIFO_Verilog.svg" alt="Verilog RTL" width="420"/> |
| **Expanded** | <img src="FIFO_Img/FIFO_VHDL_Enlarged.svg" alt="VHDL RTL, expanded" width="420"/> | <img src="FIFO_Img/FIFO_Verilog_Enlarged.svg" alt="Verilog RTL, expanded" width="420"/> |

## Simulation

**VHDL.** Four words are written (0 to 3), one is read, five more are written (4 to 8) until the buffer is full, and then it is read. The data comes out in order: 0, and then 1, 2, 3 and so on.

<p align="center">
  <img src="FIFO_Img/FIFO_Simu_1.png" alt="VHDL simulation of the FIFO"/>
</p>

**Verilog.** Eight words are written (0 to 7) until the buffer is full, and then it is read. The `full` flag works, but the data is shifted by one position: 1, 2 … 7, 0. The cause is explained below.

<p align="center">
  <img src="FIFO_Img/FIFO_Simu_2.png" alt="Verilog simulation of the FIFO"/>
</p>

## Findings from the Simulation

These problems appeared in the **Verilog** simulation.

### 1. Alternating writes and reads

<p align="center">
  <img src="FIFO_Img/FIFO_Simu_Findings1.png" alt="Finding 1: the first read returns 1 instead of 0"/>
</p>

- **A:** a `0` is written first, and then a `1`.
- **B:** the first read should return the `0`, but it returns the `1`.
- **C:** the next reads follow the order, until a `0` appears where a `4` was expected.

### 2. Writing and reading at the same time

<p align="center">
  <img src="FIFO_Img/FIFO_Simu_Findings2.png" alt="Finding 2: the second read returns 2 instead of 1"/>
</p>

- **A:** a `0` is written, and then a `1` is written while the first word is being read.
- **B:** the first read returns `0`, as expected, but the second returns `2` instead of `1`.

### Most likely cause

The testbench changes the inputs **exactly on the rising edge** of the clock. The data reaches the memory at once, but the enables arrive slightly later, because they pass through combinational blocks written with `<=`. At each edge, the design combines the **new data** with the **old enables**:

```
clock edge ──┬── data_write      already the next value
             └── wr_ena, rd_ena  still the previous value   ──►  data stored one position early
```

In VHDL, all the testbench signals update together just after the edge, so this doesn't happen.

**Planned fix:** change the inputs away from the rising edge, for example on the falling edge, use `=` in the combinational blocks, and simulate again.

## Known Issues

- **Writing and reading together at the limits.** If the buffer is empty, the new word is lost. If it is full, the new word is also lost and an old one is read again. Both cases need their own condition in the control logic.
- **Size.** The top level has parameters for the size, but it doesn't pass them to the other two modules, so only the default size works.
- **Source files.** The code is only in this page for now. It will be moved to `VHDL_Files` and `Verilog_Files`, like in the other projects.
