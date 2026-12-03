# Ejercicios del 53 al 68

## Regla de Cramer

### 53)
```text
 -3x - 3y + 3z = -12
  5x +  y -  z =   8
  2x           =   2

D = 0
Con D = 0 no se puede aplicar Cramer.
Despejando: x = 1,  y = z + 3  ->  Infinitas soluciones
x = 1,  y = t + 3,  z = t
```

### 54)
```text
   5b - 5c =  10
 a      - 2c = -13
-4a + 2b - 6c =   8

D = 60,  Da = -300,  Db = 360,  Dc = 240

a = -5,  b = 6,  c = 4
```

### 55)
```text
   x      -  z =   2
 -4x + 6y      = -10
 -6x + 5y -  z = -21

D = -22,  Dx = -88,  Dy = -22,  Dz = -44

x = 4,  y = 1,  z = 2
```

### 56)
```text
 4x - 6y +  z = -3
 2x           = -6
 3x - 4y - 2z =  5

D = -32,  Dx = 96,  Dy = 64,  Dz = 96

x = -3,  y = -2,  z = -3
```

### 57)
```text
 -x + 2y - 5z =  26
 -x - 4y +  z = -16
     -  y +  z =  -7

D = 0
Con D = 0 no se puede aplicar Cramer.
Despejando: x = 9 - 3y,  z = y - 7  ->  Infinitas soluciones
x = 9 - 3t,  y = t,  z = t - 7
```

### 58)
```text
 -3x - 5y -  z = 11
           -4z = -12
  5x -  y +  z = 17

D = 112,  Dx = 224,  Dy = -448,  Dz = 336

x = 2,  y = -4,  z = 3
```

### 59)
```text
 -6r +  s - 3t =  -2
  3r      -  t = -15
  6r - 5s      =  -8

D = 69,  Dr = -207,  Ds = -138,  Dt = 414

r = -3,  s = -2,  t = 6
```

### 60)
```text
 5a + 4b      = -16
 2a + 4b + 4c = -24
 6a      +  c =  -2

D = 108,  Da = 0,  Db = -432,  Dc = -216

a = 0,  b = -4,  c = -2
```

## Ecuaciones matriciales

### 61)
```text
⎡ 0   0 ⎤       ⎡ 6 ⎤     ⎡ -6 ⎤
⎣ 5  -5 ⎦ X  -  ⎣ 2 ⎦  =  ⎣  8 ⎦

La matriz no es invertible (det = 0).
Fila 1: 0 = 0  /  Fila 2: 5x1 - 5x2 = 10  ->  x1 = x2 + 2

Infinitas soluciones:
X = ⎡ t + 2 ⎤
    ⎣   t   ⎦
```

### 62)
```text
⎡ 10  5 ⎤       ⎡ -1   1 ⎤     ⎡ 29   16 ⎤
⎣  2  0 ⎦ Z  +  ⎣ -2  -7 ⎦  =  ⎣ 14   -7 ⎦

Z = ⎡   8  0 ⎤
    ⎣ -10  3 ⎦
```

### 63)
```text
⎡ 6 ⎤     ⎡ -3  -2 ⎤       ⎡   5 ⎤
⎣ 0 ⎦  =  ⎣  7   8 ⎦ C  +  ⎣ -11 ⎦

C = ⎡ -3 ⎤
    ⎣  4 ⎦
```

### 64)
```text
⎡  6  -37 ⎤     ⎡ 11  -2 ⎤     ⎡ -2  3 ⎤
⎣ -4  -47 ⎦  =  ⎣  5  -2 ⎦  -  ⎣ -3  3 ⎦ Y

Y = ⎡ -4  -10 ⎤
    ⎣ -1    5 ⎦
```

### 65)
```text
⎡ -23  -5 ⎤     ⎡ -2   5 ⎤       ⎡ -3  -2 ⎤
⎣  31  -5 ⎦  =  ⎣  2  -6 ⎦ C  -  ⎣  3   9 ⎦

C = ⎡ -7  11 ⎤
    ⎣ -8   3 ⎦
```

### 66)
```text
⎡ 11   9 ⎤     ⎡  2   6 ⎤       ⎡  1  -13 ⎤
⎣  4  -8 ⎦  +  ⎣ -1  -1 ⎦ X  =  ⎣  7   -5 ⎦

X = ⎡ -2   1 ⎤
    ⎣ -1  -4 ⎦
```

### 67)
```text
⎡ -25 ⎤     ⎡ -2 ⎤     ⎡  -4  -11 ⎤
⎣  -9 ⎦  =  ⎣ 10 ⎦  +  ⎣  -2   -7 ⎦ Y

Y = ⎡ -8 ⎤
    ⎣  5 ⎦
```

### 68)
```text
⎡  0 ⎤     ⎡ 3  2 ⎤       ⎡ 9 ⎤
⎣ -4 ⎦  -  ⎣ 1  3 ⎦ X  =  ⎣ 6 ⎦

X = ⎡ -1 ⎤
    ⎣ -3 ⎦
```
