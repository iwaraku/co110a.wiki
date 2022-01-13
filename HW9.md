# Memory
```
CHIP Memory {
    IN in[16], load, address[15];
    OUT out[16];

    PARTS:
    // Put your code here:
    
    //RAM( 0 ~ 16383 )
    Not(in=address[14],out=n14);
    And(a=n14 ,b=load ,out=R0);
    RAM16K(in=in ,load=R0 ,address=address[0..13] ,out=o0);
    
    //RAM( 16384 ~ 24575 )
    And(a=address[14] ,b=load ,out=al);
    Not(in=address[13] ,out=n13);
    And(a=al ,b=n13 ,out=R1);
    Screen(in=in ,load=R1 ,address=address[0..12] ,out=o1);
    
    //RAM( 24576 )
    Keyboard(out=o2);

    //輸出
    Mux16(a=o1 ,b=o2 ,sel=address[13] ,out=o12);
    Mux16(a=o0 ,b=o12 ,sel=address[14] ,out=out);
}
```
![image](https://github.com/iwaraku/co110a/blob/master/p/HW9/memory.jpg)

# computer

```
CHIP Computer {
    IN reset;
    PARTS:
    // Put your code here:
    //ROM做指令儲存，向CPU輸出指令
    ROM32K(address=pc, out=instruction);
    //memory做數據儲存，向CPU輸出數據
    Memory(in=CpuOutM, load=CPUwriteM, address=CPUaddrM, out=inM);
    //CPU做指令與數據處理
    CPU(inM=inM,instruction=instruction, reset=reset, outM=CpuOutM, writeM=CPUwriteM, addressM=CPUaddrM, pc=pc);
}
```
![image](https://github.com/iwaraku/co110a/blob/master/p/HW9/computer.jpg)