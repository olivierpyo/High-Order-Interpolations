# Tests de tessellation, récap :

## RTX Pro 45000 Blackwell :

Conversion "normale" :

```c
  PML           | cell:      8 000 | vert:     9 261 | BVH:     1 005 952 B <=> 982"Ko"
  PML_T0        | cell:    384 000 | vert:    68 921 | "erreur conversion .vtu > .msh"
//PML_T1        | cell:    384 000 | vert:    68 921 |

  low_tet10     | cell:         52 | vert:       130 | BVH:        10 880 B
  low_tet10_T0  | cell:        416 | vert:       130 | BVH:        16 512 B
  low_tet10_T1  | cell:      1 364 | vert:       384 | BVH:        54 400 B
  low_tet10_T2  | cell:      3 276 | vert:       874 | BVH:       126 720 B
  low_tet10_T3  | cell:      3 684 | vert:       982 | BVH:       142 720 B
//low_tet10_T4  | cell:      3 684 | vert:       982 | BVH:       142 720 B

  high_tet10    | cell:     60 828 | vert:    89 360 | BVH:     9 613 184 B
  high_tet10_T0 | cell:    486 624 | vert:    89 360 | BVH:    16 516 480 B
//high_tet10_T1 | cell:    486 624 | vert:    89 360 | BVH:    16 516 480 B

  low_hex20     | cell:         36 | vert:       264 | BVH:        18 304 B
  low_hex20_T0  | cell:      1 728 | vert:       441 | BVH:        67 712 B
  low_hex20_T1  | cell:      4 608 | vert:     1 065 | BVH:       160 128 B
  low_hex20_T2  | cell:     23 110 | vert:     4 727 | BVH:       816 384 B
//low_hex20_T3  | cell:     23 110 | vert:     4 727 | BVH:       816 384 B
```

Conversion avec meshioplusplus, et,
En dupliquant (dans le .vtu) le geometrical avec le nom physical.
<DataArray type="Int32" Name="gmsh:geometrical" format="ascii">
<DataArray type="Int32" Name="gmsh:physical" format="ascii">

```c
  Chukrut       | cell:     94 080 | vert:   399 960 | BVH:    40 405 504 B <=> 38.5"Mo"
  Chukrut_T0    | cell:  4 515 840 | vert:   784 080 | BVH:   146 241 024 B <=> 139"Mo"
  Chukrut_T1    | cell:  4 592 640 | vert:   799 680 | BVH:   148 854 784 B <=> 142"Mo"
//Chukrut_T2    | cell:  4 592 640 | vert:   799 680 | BVH:   148 854 784 B <=> 142"Mo"

  Kyoto         | cell:  6 533 341 | vert: 9 665 591 | BVH:   986 493 696 B <=> 940"Mo"
  Kyoto_T0      | cell: 52 266 550 | vert: 8 762 550 | BVH:   
  Kyoto_T1      | cell: 52 266 728 | vert: 8 762 550 |
//Kyoto_T2      | cell: 52 266 728 | vert: 8 762 550 |
```

Juste avec meshioplusplus :

```c
  high_tet20    | cell:     60 828 | vert:   292 810 | BVH:    23 444 224 B
  high_tet20_T0 | cell:    486 624 | vert:    89 360 | BVH:    16 516 480 B
//high_tet20_T1 | cell:    486 624 | vert:    89 360 | BVH:    16 516 480 B

  high_hex64    | cell:     57 600 | vert: 1 644 169 | BVH:    80 235 008 B
  high_hex64_T0 | cell:  2 764 800 | vert:   500 625 | BVH:    89 446 784 B
//high_hex64_T1 | cell:  2 764 800 | vert:   500 625 | BVH:    89 446 784 B
```