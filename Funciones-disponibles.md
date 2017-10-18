# Funciones disponibles

Las siguientes funciones están basadas del estándar de C, si bien otras se han modificado ligeramente. Debe tenerse en cuenta que en las siguientes explicaciones *i* significa entero, *d* double, *c* char, *s* cadena de caracteres (*char[]*), y *n* cualquier valor numérico.

*The following functions are based on the C standard, while others have been slightly adpated. In the next explanations, i means integer, d double, s vector of chars, and n any numeric value.*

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

```C
printf(atoi("42"))
> 42
```

* *ceil()*
    
    ceil(n): **double**

    Retorna el valor entero inmediatamente mayor que *n*, convertido previamente a double.

```C
printf(ceil(41.73))
> 42.0
```

* *char()*
    
    char(n): **char**

    Retorna el valor de *n* convertido a *char*.

```C
printf(char(42))
> '*'
```

* cos()
    
    cos(n): **double**

    Retorna el valor del coseno de *n*. En radianes.

```C
printf(cos(3.14))
> -1.0
```

* *double()*
    
    double(n): **double**

    Retorna el valor de *n* convertido a *double*.

```C
printf(double('*'))
> 42.0
```

* *exp()*
    
    exp(n): **double**

    Retorna el valor de **e** elevado a *n*.

```C
printf(exp(1))
> 2.72
```

* *floor()*
    
    floor(n): **double**

    Retorna el valor entero inmediatamente menor que *n*, convertido previamente a double.

```C
printf(floor(42.73))
> 42.0
```
* fmod()

    fmod(n1, n2): **double**

    Retorna el módulo de dividir *n1* entre *n2*.

```C
printf(fmod(10, 3))
> 1.0
```

* free()

    free(n)

    Devuelve cero, tras eliminar la memoria en la posición *n*.

```C
int * ptr = malloc(4*sizeof(int));
> 0x0e
free(ptr)
> 0x00
```

* *int()*
    
    int(n): **int**

    Retorna el valor de *n* truncado a *int*.

```C
printf(int(42.89))
> 42
```
* log10():
    log10(n): double

    


Log10.cs
Log.cs
Malloc.cs
Pow.cs
Printf.cs
Rand.cs
Sin.cs
SizeOf.cs
Sqrt.cs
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

