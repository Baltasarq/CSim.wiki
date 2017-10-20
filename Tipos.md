# Tipos básicos
Los siguientes tipos son dependientes del tamaño de palabra de la máquina. Así, para una máquina de 32 bits, el tamaño de un entero será de 32 bits, o 4 bytes. En la siguiente relación se indica el tamaño con respecto al tamaño de la palabra (*wordsize*), y el tamaño asumiendo una máquina de 32 bits.

*Next types are dependent on the word size for the machine. This means that, for a 32 bit machine, the size of an integer will be of 32 bits, or 4 bytes. In the next listing the size in respect to the wordsize is shown, and also the size assuming a 32 bit machine.*

<table width="80%">
<tr><td><b>Tipo</b></td><td>Tamaño</td><td>wordsize = 32 bits?</td></tr>
<tr><td><b>char</b></td><td>8 bits</td><td>Carácter: siempre 8 bits (1byte).
                                    <br/><i>Character: Always 8 bits (1 byte).</i></td></tr>
<tr><td><b>short</b></td><td>wordsize / 2</td><td>Entero (<i>integer</i>), 16 bits</td></tr>
<tr><td><b>ushort</b></td><td>wordsize / 2</td><td>Entero sin signo (<i>unsigned integer</i>), 16 bits</td></tr>
<tr><td><b>int</b></td><td>wordsize</td><td>Entero (<i>integer</i>), 32 bits</td></tr>
<tr><td><b>uint</b></td><td>wordsize</td><td>Entero sin signo (<i>unsigned integer</i>), 32 bits</td></tr>
<tr><td><b>long</b></td><td>2 x wordsize</td><td>Entero (<i>integer</i>), 64 bits</td></tr>
<tr><td><b>ulong</b></td><td>2 x wordsize</td><td>Entero sin signo (<i>unsigned integer</i>), 64 bits</td></tr>
<tr><td><b>float</b></td><td>wordsize</td><td>Real, 32 bits</td></tr>
<tr><td><b>double</b></td><td>2 x wordsize</td><td>Real, 64 bits</td></tr>
</table>

# Tipos de tamaño fijo
Los siguientes tipos llevan el indicativo de su tamaño en su propio nombre. Son independientes del tamaño de la arquitectura de la máquina.

*The following types sport their size in their own name. They are independent of the machine word size.*

<table width="80%">
<tr><td><b>Tipo</b></td><td>Tamaño</td></tr>
<tr><td><b>int8</b></td><td>Entero (<i>integer</i>), 8 bits</td></tr>
<tr><td><b>uint8</b></td><td>Entero sin signo (<i>unsigned integer</i>), 8 bits</td></tr>
<tr><td><b>int16</b></td><td>Entero (<i>integer</i>), 16 bits</td></tr>
<tr><td><b>uint16</b></td><td>Entero sin signo (<i>unsigned integer</i>), 16 bits</td></tr>
<tr><td><b>int32</b></td><td>Entero (<i>integer</i>), 32 bits</td></tr>
<tr><td><b>uint32</b></td><td>Entero sin signo (<i>unsigned integer</i>), 32 bits</td></tr>
</table>
