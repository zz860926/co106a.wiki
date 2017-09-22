手寫筆記:
![](https://zz860926.github.io/co106a/DSC_0260.JPG)


XOR
全用Not和Nand的解法:
* //Put your code here:
* Not(in=b, out=B);
* Nand(a=a, b=B, out=x);
* Not(in=a, out=A);
* Nand(a=A, b=b, out=y);
* Nand(a=x, b=y, out=out);

MUX
全用Not和Nand的解法:
* // Put your code here:
* Not(in=sel, out=Sel);
* Nand(a=a, b=Sel, out=x);    
* Nand(a=b, b=sel, out=y);
* Nand(a=x, b=y, out=out);

DMUX
全用Not和Nand的解法:
* // Put your code here:
* Not(in=sel, out=Sel);
* Nand(a=in, b=Sel, out=x);
* Not(in=x, out=a);
* Nand(a=in, b=sel, out=y);
* Not(in=y, out=b);




