# Tests de tessellation, récap :

## RTX Pro 45000 Blackwell :

- Conversion "normale" :

```c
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

- Conversion avec meshioplusplus, et,
- En dupliquant (dans le .vtu) le geometrical avec le nom physical.
```html
<DataArray type="Int32" Name="gmsh:geometrical" format="ascii">
<DataArray type="Int32" Name="gmsh:physical" format="ascii">
```

```c
  CAMERA: 0.000000,0.000000,-96.969696|0.999736,0.001125,0.001032,0.022894|122.501938|55.000000
  Chukrut       | cell:     94 080 | vert:   399 960 | BVH:    40 405 504 B <=> 38.5"Mo" | FPS : 25 (with sample min:0.400 max:0.800)
  Chukrut_T0    | cell:  4 515 840 | vert:   784 080 | BVH:   146 241 024 B <=> 139"Mo"  | 
  Chukrut_T1    | cell:  4 592 640 | vert:   799 680 | BVH:   148 854 784 B <=> 142"Mo"  | FPS : 95
//Chukrut_T2    | cell:  4 592 640 | vert:   799 680 | BVH:   148 854 784 B <=> 142"Mo"  |

  CAMERA: -0.045264,0.076417,0.476666|0.295558,-0.646615,0.292017,-0.639735|2.141773|55.000000
  Kyoto         | cell:  6 533 341 | vert: 9 665 591 | BVH:   986 493 696 B <=> 940"Mo"  | FPS : 16 (with sample min:0.006 max:0.010)
  Kyoto_T0      | cell: 52 266 550 | vert: 8 762 550 | BVH: 1 713 151 104 B <=> 1633"Mo" | 
  Kyoto_T1      | cell: 52 266 728 | vert: 8 762 550 | BVH: 1 713 151 104 B <=> 1633"Mo" | FPS : 38
//Kyoto_T2      | cell: 52 266 728 | vert: 8 762 550 | BVH:   

  CAMERA: -0.500000,-0.500000,-0.500000|0.745338,0.546799,0.377823,-0.052259|2.078461|55.000000
  PML           | cell:      8 000 | vert:     9 261 | BVH:     1 005 952 B <=> 982"Ko"  | FPS : 14 (with sample 0.005)
  PML_T0        | cell:    384 000 | vert:    68 921 | BVH:    14 154 752 B <=> 13.5"Mo" | FPS : 35 (solution lost, i added transparency to simulate difficulty)
//PML_T1        | cell:    384 000 | vert:    68 921 |

("je l'ai refait, avec une conversion geo1-sol6 en geo1-sol1, donc un hexahedron ordre 1 lineaire")
  PML_LINEAR    | cell:  1 728 000 | vert: 2 744 000 | BVH:   218 179 712 B <=> 208"Mo" 
  PML_LINEAR_T0 | cell: 82 944 000 | vert:13 997 521 | BVH: 2 806 257 280 B <=> 2676"Mo"
//PML_LINEAR_T1 | cell: 82 944 000 | vert:13 997 521 |
```

- Juste avec meshioplusplus :

```c
  CAMERA: -0.500000,-0.500000,-0.200000|-0.023163,0.346306,0.937498,0.025166|1.428542|55.000000
  high_tet20    | cell:     60 828 | vert:   292 810 | BVH:    23 444 224 B | FPS : 69 (with sample min:0.006 max:0.010)
  high_tet20_T0 | cell:    486 624 | vert:    89 360 | BVH:    16 516 480 B | FPS : 208
//high_tet20_T1 | cell:    486 624 | vert:    89 360 | BVH:    16 516 480 B |

  CAMERA: -0.500000,-0.500000,-0.200000|-0.186145,0.363673,0.909944,-0.071374|1.428542|55.000000
  high_hex64    | cell:     57 600 | vert: 1 644 169 | BVH:    80 235 008 B | FPS : 13 (with sample min:0.006 max:0.010)
  high_hex64_T0 | cell:  2 764 800 | vert:   500 625 | BVH:    89 446 784 B | FPS : 183
//high_hex64_T1 | cell:  2 764 800 | vert:   500 625 | BVH:    89 446 784 B |
```