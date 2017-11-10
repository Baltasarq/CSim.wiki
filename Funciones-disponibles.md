# Funciones disponibles

Las siguientes funciones están basadas del estándar de C, si bien otras se han modificado ligeramente. Debe tenerse en cuenta que en las siguientes explicaciones *i* significa entero, *d* double, *c* char, *s* cadena de caracteres (*char \**), *p* puntero, y *n* cualquier valor numérico, mientras que *v* significa cualquier valor.

*The following functions are based on the C standard, while others have been slightly adpated. In the next explanations, i means integer, d double, s vector of chars, and n any numeric value, while v means any value.*

## Conversión de tipos (*type conversion*)
* **char()**
    
    char(n): **char**

    Retorna el valor de *n* convertido a *char*.

   *Returns the value of n, converted to char.*

```C
char(42)
> '*' (0x2a)
```

* **int()**
    
    int(n): **int**

    Retorna el valor de *n* truncado a *int*.

    *Returns the value of n, truncated to an int.*

```C
int(42.89)
> 42
```

* **double()**
    
    double(n): **double**

    Retorna el valor de *n* convertido a *double*.

    *Returns the value of *n* converted to double.*

```C
double('*')
> 42.0
```

## Funciones de manejo de texto (*string handling functions*)
* **atof()**
    
    atof(s): **double**

    Retorna el valor de la cadena *s*, como real.

    *Returns the value of string s, as a real number.*

```C
atof("4.2")
> 4.2
```

* **atoi()**
    
    atoi(s): **int**

    Retorna el valor de la cadena *s*, como entero.

    *Returns the value of string s, as a real number.*

```C
atoi("42")
> 42
```

* **sprintf()**

    sprintf(s1, s2, v...)

    Convierte el valor dado *v* en una cadena, según el formato dado en *s2, para guardar el texto resultante en la cadena *s1*.

    *Converts the value of v in a string, following the format given in s2, and stores the remaining text in the s1 string.*

```C
char *s = malloc(20)
> 0x4
sprintf(s, "%d: el sentido de la vida, de todo...", 42)
> 0x4
printf("%s\n", s)
> 42: el sentido de la vida, de todo...
free(s)
> 0x0
```

* **strcat()**
  
    strcat(s1, s2): **char \***

    Concatena *s2* al final de *s1*, devolviendo *s1*.

    *Concats s2 at the end of s1, returning s1.*

```C
char * s = malloc(10)
> 0x42
strcpy(s, "Hola, ")
> 0x42: Hola,
strcat(s, "mundo!")
> 0x42: Hola, mundo!
free(s)
> 0
```

* **strcmp()**

    strcmp(s1, s2): **int**

    Compara dos cadenas *s1* y *s2*. Si tienen el mismo contenido, devuelve 0. Si *s1* es más pequeña, o si se ordenaría alfabéticamente antes que *s2*, devuelve un número negativo indeterminado. En otro caso devuelve un número positivo indeterminado.

    *Compares two strings s1 and s2, returning 0 when they have the same contents. When s1 is smaller, or it is ordered before s2, then returns an undetermined negative integer. Otherwise, it returns a positive undetermined integer.*

```C
strcmp("hola", "hola")
> 0
strcmp("hola", "adios")
> 1
strcmp("adios", "hola")
> -1
```

* **strcpy()**

    strcpy(s1, s2): **char \***

    Copia el contenido de *s2* en la dirección apuntada por *s1*. Retorna *s1*.

    *Copies the contents pointed by s2 in the address pointed by s1, returning s1.*

```C
char * s = malloc(10)
> 0x42
strcpy(s, "Hola, mundo!")
> 0x42: Hola, mundo!
free(s)
> 0
```
  
* **strlen()**

    strlen(s): **int**

    Retorna el número de caracteres antes del carácter 0 en la cadena apuntada por *s*.

    *Returns the number of characters before character 0 in the string pointed by s.*

```C
strlen("Hola")
> 4
```

## Funciones de manejo de memoria (*memory handling functions*)
* **free()**

    free(n)

    Elimina la memoria reservada para la variable dinámica en la posición *n*. Siempre devuelve cero.

    *Deletes the memory reserved for the dynamic memory in position n. It always returns zero.*

```C
int * ptr = malloc(4*sizeof(int))
> 0x0e
free(ptr)
> 0x00
```

* **malloc()**

    malloc(n): **char \***

    Devuelve un puntero a una posición en memoria que contiene una variable dinámica: un vector de caracteres con tantas posiciones como indique *n*.

    *Returns a pointer to a memory position that contains a dynamic variable: a vector of char's with as many positions as n says.*

```C
char * s = malloc(10)
> 0x04
s[0] = '*'
> 'a' (0x2a)
free(s)
> 0x0
```

* **tmalloc()**

    tmalloc(n, T): **T**

    Devuelve un puntero a una posición en memoria que contiene una variable dinámica: un vector con tantos elementos como indicado por *n*, del tipo *T*.

    *Returns a pointer to a memory position that contains a dynamic variable: a vector of T's with as many positions as n says.*

```C
char * s = tmalloc(10, char)
> 0x04
s[0] = '*'
> 'a' (0x2a)
free(s)
> 0x0
```

* **new**

    new T: **T \***<br/>
    new T[n]: **T \***

    No es más que azúcar sintáctico para una llamada a *tmalloc()*. Devuelve memoria reservada para el tipo *T*, o para *n* elementos del tipo *T*. Al contrario que *malloc()*, que siempre retorna *char \**, 'new' devuelve un puntero al tipo requerido.

   *This is just syntactic sugar for a tmalloc() call. Returns reserved memory for the T type, or for n elements of the T type. In contrast to malloc(), which always returns char *, 'new' always returns a pointer to the requested type.*

```C
int * v = new int[4]
v[0] = 42
delete v
```

* **delete**

    delete p

    Azúcar sintáctico para una llamada a *free()*. Libera memoria reservada con *new*, *malloc()* o *tmalloc()*.

    *Syntactic sugar for a call to free(). Frees memory reserved by *new*, *malloc()* o *tmalloc()*.

```C
int * v = new int[4]
> 0x8
v[0] = 42
> 42
delete v
> 0
```

## Funciones de interacción con el usuario (*user interaction functions*)
* **printf()**

    printf(s, v...)

    printf(v)

    Convierte el valor dado *v* en una cadena, según el formato dado en *s*, si es dado.

    *Converts the value of v in a string, following the format given in s, provided its given.*

```C
printf(42)
42> 2
printf("%d: el sentido de la vida, de todo...\n", 42)
42: el sentido de la vida, de todo...
> 38
```

* **fgets()**

    fgets(s, i1, i2)

    Lee un texto que se guarda en una cadena *s*, hasta *i1* caracteres (el resto se descartan), del archivo *i2* (que debe ser *stdin* (es decir, 0), para que se pida al usuario).

    *Reads a text to be stored in the string s, up to i1 characters (the rest are discarded), from the *i2* file (it must be stdin, i.e. 0, for the user to be prompted).*

```C
char *s = malloc(20)
> 0x4
fgets(s, 20, stdin)
hola
> 0x4
printf("Input: %s\n", s)
> Input: hola
free(s)
> 0x0
```

## Funciones del sistema (*system functions*)
* **sizeof()**

    sizeof(v): **int**

    Devuelve el tamaño en bytes de una variable o tipo *v*.

    *Returns the size in bytes of a variable or type v.*

```C
sizeof(char)
> 1
```

* **time()**
 
    time(): **int**

    Devuelve el número de segundos transcurridos desde el principio del día.

    *Returns the number of seconds from the beginning of today.*

```C
printf(time())
> 42
```

* **typeof()**

    typeof(v): **type_t**

    Devuelve el tipo de una variable o valor literal.

    *Returns the type of a variable or a literal value.*

```C
typeof(42)
> int
```

## Matemáticas (*math-related functions*)
* **abs()**
    
    abs(n): **int**

    Retorna el valor absoluto de *n*, truncado previamente a entero.

    *Returns the absolute value of n, truncated to an integer.*

```C
abs(-42)
> 42
```

* **ceil()**
    
    ceil(n): **double**

    Retorna el valor entero inmediatamente mayor que *n*, convertido previamente a double.

    *Returns the integer value immediately greater to *n*, converted to double.*

```C
ceil(41.73)
> 42.0
```

* **cos()**
    
    cos(n): **double**

    Retorna el valor del coseno de *n*. En radianes.

   *Returns the value of the cosine of n. In radians.*

```C
cos(3.14)
> -1.0
```

* **exp()**
    
    exp(n): **double**

    Retorna el valor de **e** elevado a *n*.

    *Returns the value of **e** to the nth power.*

```C
exp(1)
> 2.72
```

* **floor()**
    
    floor(n): **double**

    Retorna el valor entero inmediatamente menor que *n*, convertido previamente a double.

    *Returns the integer value immediately inferior to n, converted to double.*

```C
floor(42.73)
> 42.0
```
* **fmod()**

    fmod(n1, n2): **double**

    Retorna el módulo de dividir *n1* entre *n2*.

    *Returns the modulo of dividing n1 by n2.*

```C
fmod(10, 3)
> 1.0
```

* **log10()**

    log10(n): **double**
 
    Retorna el logaritmo en base 10 de n.

    *Returns the 10-based logarithm of n.*

```C
log10(100)
> 2.0
```
    
* **log()**

    log(n): **double**

    Retorna el logaritmo de *n*.

    *Returns the logarithm of n.*

```C
log(1)
> 0
```

* **pow()**
 
    pow(n1, n2): **double**


    Devuelve *n1* elevado a *n2*.

    *Returns n1 to the n2-th power.*

```C
pow(42, 0)
> 1.0
```

* **rand()**

    rand(): **double**

    Devuelve un valor pseudo-aleatorio entre 0.0 y 1.0.

    *Returns a pseudo-aleatory value between 0.0 and 1.0.*

```C
rand()
> 0.42
```

* **sin()**

    sin(n): **double**

    Devuelve el seno de *n*, en radianes.

    *Returns the sine value of n, in radians.*

```C
sin(0)
> 0
```

* **sqrt()**
  
    sqrt(n): **double**

    Devuelve la raiz cuadrada de *n*.

    *Returns the square root of n.*

```C
sqrt(4)
> 2.0
```

* **srand()**

    srand(n)

    Inicializa la semilla aleatoria, que emplea *rand()*.

    *Initializes the aleatory seed, used by rand().*

```C
srand(42)
> 0x2a
rand()
> 0.42
```

* **tan()**

    tan(n): **double**

    Devuelve el valor tangente de *n*, en radianes.

    *Returns the tangent value of n, in radians.*

```C
tan(0)
> 0
```

* **zero()**

    zero(): **int**

    Devuelve siempre 0.

    *Always returns 0.*

```C
zero()
> 0
```
