# Funciones disponibles

Las siguientes funciones están basadas del estándar de C, si bien otras se han modificado ligeramente. Debe tenerse en cuenta que en las siguientes explicaciones *i* significa entero, *d* double, *c* char, *s* cadena de caracteres (*char[]*), y *n* cualquier valor numérico, mientras que *v* significa cualquier valor.

*The following functions are based on the C standard, while others have been slightly adpated. In the next explanations, i means integer, d double, s vector of chars, and n any numeric value, while v means any value.*

* *abs()*
    
    abs(n): **int**

    Retorna el valor absoluto de *n*, truncado previamente a entero.

    *Returns the absolute value of n, truncated to an integer.*

```C
printf(abs(-42))
> 42
```

* *atof()*
    
    atof(s): **double**

    Retorna el valor de la cadena *s*, como real.

    *Returns the value of string s, as a real number.*

```C
printf(atof("4.2"))
> 4.2
```

* *atoi()*
    
    atoi(s): **int**

    Retorna el valor de la cadena *s*, como entero.

    *Returns the value of string s, as a real number.*

```C
printf(atoi("42"))
> 42
```

* *ceil()*
    
    ceil(n): **double**

    Retorna el valor entero inmediatamente mayor que *n*, convertido previamente a double.

    *Returns the integer value immediately greater to *n*, converted to double.*

```C
printf(ceil(41.73))
> 42.0
```

* *char()*
    
    char(n): **char**

    Retorna el valor de *n* convertido a *char*.

   *Returns the value of n, converted to char.*

```C
printf(char(42))
> '*'
```

* cos()
    
    cos(n): **double**

    Retorna el valor del coseno de *n*. En radianes.

   *Returns the value of the cosine of n. In radians.*

```C
printf(cos(3.14))
> -1.0
```

* *double()*
    
    double(n): **double**

    Retorna el valor de *n* convertido a *double*.

    *Returns the value of *n* converted to double.*

```C
printf(double('*'))
> 42.0
```

* *exp()*
    
    exp(n): **double**

    Retorna el valor de **e** elevado a *n*.

    *Returns the value of **e** to the nth power.*

```C
printf(exp(1))
> 2.72
```

* *floor()*
    
    floor(n): **double**

    Retorna el valor entero inmediatamente menor que *n*, convertido previamente a double.

    *Returns the integer value immediately inferior to n, converted to double.*

```C
printf(floor(42.73))
> 42.0
```
* fmod()

    fmod(n1, n2): **double**

    Retorna el módulo de dividir *n1* entre *n2*.

    *Returns the modulo of dividing n1 by n2.*

```C
printf(fmod(10, 3))
> 1.0
```

* free()

    free(n)

    Elimina la memoria reservada para la variable dinámica en la posición *n*. Siempre devuelve cero.

    *Deletes the memory reserved for the dynamic memory in position n. It always returns zero.*

```C
int * ptr = malloc(4*sizeof(int));
> 0x0e
free(ptr)
> 0x00
```

* *int()*
    
    int(n): **int**

    Retorna el valor de *n* truncado a *int*.

    *Returns the value of n, truncated to an int.*

```C
printf(int(42.89))
> 42
```

* log10():

    log10(n): **double**
 
    Retorna el logaritmo en base 10 de n.

    *Returns the 10-based logarithm of n.*

```C
printf(log10(100))
> 2
```
    
* log():

    log(n): **double**

    Retorna el logaritmo de *n*.

    *Returns the logarithm of n.*

```C
printf(log(1))
> 0
```

* malloc():

    malloc(n): **char \***

    Devuelve un puntero a una posición en memoria que contiene una variable dinámica: un vector de caracteres con tantas posiciones como indique *n*.

    *Returns a pointer to a memory position that contains a dynamic variable: a vector of char's with as many positions as n says.*

```C
char * s = malloc(10)
> 0x04
s[0] = 'a'
> 'a'
```

* pow:
 
    pow(n1, n2): **double**


    Devuelve *n1* elevado a *n2*.

    *Returns n1 to the n2-th power.*

```C
printf(pow(42, 0))
> 1
```

* printf():

    printf(v)

    Muestra el valor v en pantalla.

    *Shows the value of v on screen.*

```C
printf(42)
> 42
```

* rand():

    rand(): **double**

    Devuelve un valor pseudo-aleatorio entre 0.0 y 1.0.

    *Returns a pseudo-aleatory value in between 0.0 and 1.0.*

```C
printf(rand())
> 0.42
```

* sin():

    sin(n): **double**

    Devuelve el seno de *n*, en radianes.

    *Returns the sine value of n, in radians.*

```C
printf(sin(0))
> 0
```

* sizeof():

    sizeof(v): **int**

    Devuelve el tamaño en bytes de una variable o tipo *v*.

    *Returns the size in bytes of a variable or type v.*

```C
printf(sizeof(char))
> 1
```

* sqrt():
  
    sqrt(n): **double**

    Devuelve la raiz cuadrada de *n*.

    *Returns the square root of n.*

```C
printf(sqrt(4))
> 2.0
```


SRand.cs
StrCat.cs
StrCmp.cs
StrCpy.cs
StrLen.cs
Tan.cs
Time.cs
TypedMalloc.cs
TypeOf.cs
Zero.cs

