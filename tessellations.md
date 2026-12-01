# Tests de tessellation, récap :

## RTX Pro 45000 Blackwell :

```c
  Chukrut       | cell:     94 080 | vert:   399 960 | BVH:    40 405 504 B <=> 38.5"Mo"
  Chukrut_T0    | cell:  4 515 840 | vert:   784 080 | "erreur conversion .vtu > .msh"
  Chukrut_T1    | cell:  4 592 640 | vert:   799 680 |
//Chukrut_T2    | cell:  4 592 640 | vert:   799 680 |

  Kyoto         | cell:  6 533 341 | vert: 9 665 591 | BVH:   986 493 696 B <=> 940"Mo"
  Kyoto_T0      | cell: 52 266 550 | vert: 8 762 550 | "erreur conversion .vtu > .msh"
  Kyoto_T1      | cell: 52 266 728 | vert: 8 762 550 |
//Kyoto_T2      | cell: 52 266 728 | vert: 8 762 550 |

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

  high_hex20 > "est en réalité un hex27" ...
  hex27 : "erreur tessellation (paraview)", TRIQUADRATIC HEXAHEDRON, 'error CELL TYPE 29 not supported'
  tet20 : "erreur conversion .msh > .vtu", KeyError: 'tetra20'
  hex64 : "erreur conversion .msh > .vtu", KeyError: 'hexahedron64'
```

les erreurs .vtu > .msh c'est :
```bash
File "/usr/lib/python3/dist-packages/meshio/gmsh/_gmsh41.py", line 473, in _write_entities
    physical_tag = tag_data["gmsh:physical"][matching_cell_block[0]][0]
                   ~~~~~~~~^^^^^^^^^^^^^^^^^
KeyError: 'gmsh:physical'
```
j'ai tenté de coutourer en exportant pour gmsh 2.2, et ça exporte, mais LVRC ne prends pas en charge gmsh 2.2

## RTX 3060 TI LHR :

(je me suis trompé, j'ai fait les premiers report de BVH sur l'autre PC... bon je les laisse au cas où)

```c
  Chukrut       | cell:     94 080 | vert:   399 960 | BVH:    48 710 272 B
  Chukrut_T0    | cell:  4 515 840 | vert:   784 080 | "erreur conversion .vtu > .msh"
  Chukrut_T1    | cell:  4 592 640 | vert:   799 680 |
//Chukrut_T2    | cell:  4 592 640 | vert:   799 680 |

  Kyoto         | cell:  6 533 341 | vert: 9 665 591 | BVH: 1 256 692 224 B
  Kyoto_T0      | cell: 52 266 550 | vert: 8 762 550 | "erreur conversion .vtu > .msh"
  Kyoto_T1      | cell: 52 266 728 | vert: 8 762 550 |
//Kyoto_T2      | cell: 52 266 728 | vert: 8 762 550 |

  PML           | cell:      8 000 | vert:     9 261 | BVH:     1 156 224 B
  PML_T0        | cell:    384 000 | vert:    68 921 | "erreur conversion .vtu > .msh"
//PML_T1        | cell:    384 000 | vert:    68 921 |

  low_tet10     | cell:         52 | vert:       130 | BVH:        13 440 B
  low_tet10_T0  | cell:        416 | vert:       130 | BVH:        20 992 B
  low_tet10_T1  | cell:      1 364 | vert:       384 | BVH:        63 232 B
  low_tet10_T2  | cell:      3 276 | vert:       874 | BVH:       150 784 B
  low_tet10_T3  | cell:      3 684 | vert:       982 | BVH:       172 416 B
//low_tet10_T4  | cell:      3 684 | vert:       982 | BVH:       172 416 B

  high_tet10    | cell:     60 828 | vert:    89 360 | BVH:    11 639 552 B
  high_tet10_T0 | cell:    486 624 | vert:    89 360 | BVH:    20 454 528 B
//high_tet10_T1 | cell:    486 624 | vert:    89 360 | BVH:    20 454 528 B

  low_hex20     | cell:         36 | vert:       264 | BVH:        23 296 B
  low_hex20_T0  | cell:      1 728 | vert:       441 | BVH:        77 440 B
  low_hex20_T1  | cell:      4 608 | vert:     1 065 | BVH:       201 728 B
  low_hex20_T2  | cell:     23 110 | vert:     4 727 | BVH:     1 033 728 B
//low_hex20_T3  | cell:     23 110 | vert:     4 727 | BVH:     1 033 728 B

  high_hex20 > "est en réalité un hex27" ...
  hex27 : "erreur tessellation (paraview)", TRIQUADRATIC HEXAHEDRON, 'error CELL TYPE 29 not supported'
  tet20 : "erreur conversion .msh > .vtu", KeyError: 'tetra20'
  hex64 : "erreur conversion .msh > .vtu", KeyError: 'hexahedron64'
```
