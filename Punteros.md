# Punteros
Se pueden crear punteros a cualquier [[tipo|Tipos]]. Para ello, se escribe, al igual que al crear una [[variable|Variables]], el [[tipo|Tipos]], un asterisco ('*'), y el nombre del puntero. Los punteros solo almacenan direcciones de memoria, por lo que son números enteros. Se puede cambiar en cualquier momento la dirección a la que apuntan, simplemente asignándoles una nueva dirección (incluso pueden apuntar a una dirección en la que no haya una variable almacenada). Además, es posible sumar o restar el valor de un puntero.

*You can create pointers to any [[type|Tipos]]. You have to write, as in [[variables|Variables]], the [[type|Tipos]], an asterisk, and the name of the pointer. Pointers do only store memory addresses, so they are integer numbers. You can change the memory address a pointer points to at any time, by simply assigning a new address (it is even possible make them point to an address in which no variable is stored). Finally, it is also possible to sum or substract the value of a pointer.*

Los punteros son básicamente variables que apuntan a una dirección de memoria. Se puede decir que un puntero está formado por dos componentes: el valor, que es una dirección de memoria, y el tipo, que indica cuantos bytes a partir de esa dirección se ven afectados. Por ejemplo, para una máquina de 32 bits "int i = 5" crea una variable, pongamos en la posición de memoria 8, de 4 bytes de tamaño (el valor almacenado en esos 4 bytes es 5). El operador & obtiene la dirección de memoria en la que reside una variable, así que un puntero a *i* se crearía como "int * ptr = &i", lo cual indicaría que *ptr* tiene valor 8. El operador '\*' permite acceder al valor de la variable desde el puntero, por lo que "printf(\*ptr)" mostraría el valor entero 5. Además, "\*ptr = 9" haría que *i* pasase a tener el valor 9, en lugar de 5, por lo que tanto "printf(\*ptr)" como "printf(i)" mostrarían el valor 9. Esto funciona porque al tener *ptr* el tipo **int**, el sistema sabe que son 4 bytes a partir de la dirección almacenada por el puntero, que es 8 (de la 8 a la 11).

*Pointers are basically variables pointing to a memory address. A pointer is actually composed by two parts: the value, which is a memory address, and the [[type|Tipos]], which tells how many bytes from that memory address are affected. For example, for a 32 bit machine, "int i = 5" creates a variable, say at position 8, occupying 4 bytes (the value stored in those 4 bytes is 5). Operator '&' obtains the memory address in which a variables resides, so a pointer to i would be created with "int \* ptr = &i", meaning that 'ptr' has value 8. Operator '\*' allows to access the value of the pointed variable, so "printf(\*ptr)" would show value 5. Also "\*ptr = 9" would make i to have value 9 instead of 5, thus both "printf(\*ptr)" and "printf(i)" would show value 9. This works because 'ptr' is of type **int**, so the system knows that the next 4 bytes taken from the memory address stored by the pointer (8 to 11), are affected.*

## Puntero a carácter
```C
char c = '*'
> (0x4) 42: '*'
char * ptrc = &c
> 4
printf(&c)
> 4
printf(*ptrc)
> '*'
*ptrc = 'a'
> 97
printf(c)
> (0x4) 97: 'a'
```

## Puntero a entero
```C
int i = 42
> (0x4) 42
int * ptri = &i
> 4
printf(&i)
> 4
printf(*ptri)
> 42
*ptri = 7
> 7
printf(i)
> (0x4) 7
```

## Puntero a real
```C
double d = 42.0
> (0x4) 42.0
double * ptrd = &d
> 4
printf(&d)
> 4
printf(*ptrd)
> 42.0
*ptrd = 7.1
> 7.1
printf(d)
> (0x4) 7.1
```

## Puntero a puntero
```C
int i = 42
> (0x4) 42
int * ptri = &i
> 4
int ** ptrptri = &ptri;
> 8
printf(ptrptri)
> 8
printf(*ptrptri)
> 4
printf(**ptrptri)
> 42
printf(&i)
> 4
**ptrptri = 7
> 7
printf(i)
> (0x4) 7
```

## Aritmética de punteros
```C
int16 i = 0x4210
> (0x4) 0x4210
char * ptr42 = &i + 1
> 0x5
printf(&i)
> 0x4
printf(*ptr42)
> 0x42: 'B'
*ptri = 42
> 42
printf(*ptri)
> (0x5) '*'
```
