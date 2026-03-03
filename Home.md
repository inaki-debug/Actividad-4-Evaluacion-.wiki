# Ejercicio 1

## Transformaciones

### 1 a 2
* Rotación alrededor de z1 evaluado en θ1
* Traslación en z1 de l1

### 2 a 3
* Rotación negativa de x2 evaluada en -90°
* Traslación en z2 de l2(t)

### 3
* No existe rotación 
* Traslación en z3 de l3(t)

## Matrices de transformación locales

### A1

/ cos(th1(t)), -sin(th1(t)), 0,  0 \

|                                  |

| sin(th1(t)),  cos(th1(t)), 0,  0 |

|                                  |

|      0,            0,      1, l1 |

|                                  |

\      0,            0,      0,  1 /


### A2

/  0, 0, 1,   0   \
|                 |
|  0, 1, 0,   0   |
|                 |
| -1, 0, 0, l2(t) |
|                 |
\  0, 0, 0,   1   /

### A3

/ 1, 0, 0,   0   \
|                |
| 0, 1, 0,   0   |
|                |
| 0, 0, 1, l2(t) |
|                |
\ 0, 0, 0,   1   /

## Vector de velocidades lineales

/ ________               _________                   \
|  d                      d                          |
| -- l3(t) cos(th1(t)) - -- th1(t) sin(th1(t)) l2(t) |
| dt                     dt                          |
|                                                    |
| ________               _________                   |
|  d                      d                          |
| -- l3(t) sin(th1(t)) + -- th1(t) cos(th1(t)) l2(t) |
| dt                     dt                          |
|                                                    |
|                      ________                      |
|                       d                            |
|                      -- l2(t)                      |
\                      dt                            /

## Vector de velocidades angulares

/     0     \
|           |
|     0     |
|           |
| _________ |
|  d        |
| -- th1(t) |
\ dt        /



