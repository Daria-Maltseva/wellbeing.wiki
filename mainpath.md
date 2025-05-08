# Main path 
In this section, we present the results of the analysis of the Citation network `Cite.net`.     

## Network cleaning   
Description of network: 
```
1. C:\Users\d_mal\YandexDisk-dmaltseva@hse.ru\ANR-Lab НИРы и Проекты\2025_WellBeing\WoS_WellBeing\WoS_WellBeing\Cite.net (781983)
==============================================================================
Number of vertices (n): 781983
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines               1391807              0
----------------------------------------------------------
Number of loops                          31              0
Number of multiple lines               5343              0
----------------------------------------------------------

Density [loops allowed] = 0.00000228
Average Degree = 3.55968608
```
We remove loops and multiple lines (set all arc weights to 1). 
```
3. Simplification (Single Line) of N2 (781983)
==============================================================================
Number of vertices (n): 781983
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines               1386433              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00000227
Density2 [no loops allowed] = 0.00000227
Average Degree = 3.54594154
```
We tried to look at indegree and found a lot of `[ANONYMO` works. We need to remove them first. 
```
Network - Create partition - Vertex labels matching Regular Expression - ANONYMO
```
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    761979   97.4419    761979   97.4419 ADAMS_K(2004)8:475
         1     20004    2.5581    781983  100.0000 [ANONYMO(2019):2019
 ----------------------------------------------------------------
       Sum    781983  100.0000
```
I checked -- all the works in cluster 1 starts with characters `[ANONYMO`.    
```
Partition - Binarize Partition 
Operations - Network + Partition - Extract ... 
```
Cleaned network has 761979 nodes. 

Then we found the papers with `[No title captured]`. We cleaned the file from them as well by the same procedure.    
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    761978   99.9999    761978   99.9999 ADAMS_K(2004)8:475
         1         1    0.0001    761979  100.0000 [No title captured]
 ----------------------------------------------------------------
       Sum    761979  100.0000
```
Now we have 761978 nodes. It saved as `CiteClean.net`.     
```
Number of vertices (n): 761978
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines               1342617              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00000231
Density2 [no loops allowed] = 0.00000231
Average Degree = 3.52403088
```

## Most cited works by indegree 
These are top-50 authors. 
```
3. Input Degree of N6 (761978)
==============================================================================
Dimension: 761978
The lowest value:                         0.0000
The highest value:                     1540.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1       303                   1540.0000   DIENER_E(1985)49:71
         2       748                   1192.0000   RADLOFF_L(1977)1:385
         3       421                   1032.0000   WATSON_D(1988)54:1063
         4      2127                    765.0000   LAZARUS_R(1984):
         5      1053                    753.0000   HU_L(1999)6:1
         6      4444                    750.0000   BARON_R(1986)51:1173
         7       301                    735.0000   DIENER_E(1999)125:276
         8      3598                    719.0000   DIENER_E(1984)95:542
         9       395                    681.0000   RYFF_C(1989)57:1069
        10      4141                    642.0000   COHEN_J(1988)2ND:
        11       393                    618.0000   RYAN_R(2001)52:141
        12       394                    558.0000   RYFF_C(1995)69:719
        13      1495                    540.0000   WARE_J(1992)30:473
        14      4445                    496.0000   COHEN_S(1983)24:385
        15      2586                    488.0000   RYAN_R(2000)55:68
        16      5513                    469.0000   AIKEN_L(1991):
        17      1999                    465.0000   ZIGMOND_A(1983)67:361
        18      3072                    463.0000   DECI_E(2000)11:227
        19      2445                    427.0000   ROSENBER_M(1965)11:9781400876136
        20       287                    411.0000   BRADBURN_N(1969):
        21      2142                    396.0000   PODSAKOF_P(2003)88:879
        22      5392                    372.0000   COHEN_S(1985)98:310
        23       906                    365.0000   BAUMEIST_R(1995)117:497
        24      1827                    357.0000   NUNNALLY_J(1978):
        25      4212                    355.0000   CAMPBELL_A(1976):
        26      2897                    354.0000   SELIGMAN_M(2000)55:5
        27       826                    346.0000   LYUBOMIR_S(2005)131:803
        28      5887                    340.0000   FOLSTEIN_M(1975)12:189
        29      2873                    338.0000   DIENER_E(2000)55:34
        30      2878                    303.0000   FREDRICK_B(2001)56:218
        31      6387                    294.0000   MITTAL_V(2011)189:158
        32      3840                    292.0000   PREACHER_K(2008)40:879
        33     18144                    277.0000   ANDREW_F(1976):
        34     31723                    270.0000   BROWN_K(2003)84:822
        35      2573                    270.0000   MUTHEN_L(1998):
        36      2807                    259.0000   MASLACH_C(2001)52:397
        37      4829                    259.0000   BENTLER_P(1990)107:238
        38      8383                    248.0000   HOBFOLL_S(1989)44:513
        39      2559                    244.0000   KARASEK_R(1979)24:285
        40      3271                    239.0000   DEMEROUT_E(2001)86:499
        41     13456                    236.0000   COHEN_J(1992)112:155
        42      6618                    235.0000   SPIELBER_C(1983):
        43      1901                    230.0000   BRAUN_V(2021)18:328
        44      6263                    230.0000   KEYES_C(2002)82:1007
        45      2632                    228.0000   BANDURA_A(1997):118
        46      4472                    221.0000   CELLA_D(1993)11:570
        47        35                    218.0000   BROOKS_S(2020)395:912
        48      5169                    215.0000   CARVER_C(1989)56:267
        49     14444                    214.0000   BECK_A(1961)4:561
        50      2536                    211.0000   FORNELL_C(1981)18:39
--------------------------------------------------------
Sum (all values):                   1342617.0000
```
I made a partition by degree and extracted a subnetwork of these 50 nodes (clusters [211 - 1540]) to further get the full descriptions of these works. 
```
List of the works with descriptions 
TBD      
```

## Boundary problem 
Now we need to define the boundary for the further investigations. We go back to the `CiteClean.net`. Input degree partition shows that there are papers which are not cited (10570) at all (0), and 76% of works are cited 1, and 12% - 2 times inside the dataset.    
```
12. Input Degree Partition of N6 (761978)
==============================================================================
Dimension: 761978
The lowest value:     0
The highest value: 1540

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     10570    1.3872     10570    1.3872 JEMBERIE_W(2020)11:00714
         1    577065   75.7325    587635   77.1197 BRAITHWA_V(1986)41:353
         2     89452   11.7394    677087   88.8591 ANGUS_J(2006)25:137
         3     32668    4.2873    709755   93.1464 SINGH_A(2009)18:51
         4     16194    2.1253    725949   95.2716 ADAMS_K(2004)8:475
         5      9392    1.2326    735341   96.5042 VENKATES_A(2020)369:m1379
         6      5893    0.7734    741234   97.2776 STUCKLER_D(2009)374:315
         7      4124    0.5412    745358   97.8188 MALLIORI_M(2013)382:392
         8      3000    0.3937    748358   98.2125 CDC_C(2020)69:343
         9      2135    0.2802    750493   98.4927 BEUTEL_M(2017)17:x
        10      1654    0.2171    752147   98.7098 WILLETT_W(2019)393:447
```    
We select 3 as a threshold. 
```
Partition - Binarize Partition - [3-*]
```
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    677087   88.8591    677087   88.8591 ANGUS_J(2006)25:137
         1     84891   11.1409    761978  100.0000 ADAMS_K(2004)8:475
 ----------------------------------------------------------------
       Sum    761978  100.0000
```
677087 is the N of nodes from clusters 0-2. We need to include into our network the rest N of nodes (84891).    
Another foundation to include nodes to the boundary network is based on partition `DC.clu`, where we have hits (1) and cited only (0) publications. We have `DC.clu` in a set of files obtained by WoS2Pajek. 
```
14. C:\Users\d_mal\YandexDisk-dmaltseva@hse.ru\ANR-Lab НИРы и Проекты\2025_WellBeing\WoS_WellBeing\WoS_WellBeing\DC.clu (781983)
==============================================================================
Dimension: 781983
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    757009   96.8063    757009   96.8063         1
         1     24974    3.1937    781983  100.0000        23
 ----------------------------------------------------------------
       Sum    781983  100.0000
```
Oops. It turned out that DC.clu file is of another dimension (as we removed 20004 nodes as anonyms). We need to reduce DC.clu as well. 
```
DC.clu as the first 
Partition for ANON - Binarized C3 - as the second 
Partitions - extract Subpartition - Second from First - [1]
```
```
6. Extracting from C14 vertices determined by C4 [1] (761979)
==============================================================================
Dimension: 761979
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    737008   96.7229    737008   96.7229         1
         1     24971    3.2771    761979  100.0000        23
 ----------------------------------------------------------------
       Sum    761979  100.0000
```
The same procedure to remove 1 node ([No title captured]). 
```
  Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    737007   96.7229    737007   96.7229 ADAMS_K(2004)8:475
         1     24971    3.2771    761978  100.0000 TYRRELL_C(2020)12:S214
 ----------------------------------------------------------------
       Sum    761978  100.0000
```
 Save this as `DC_clen.clu`. 

We need to take all the nodes on the intersection of the 2 partitions: 
```
Partition DC_clean (761978)
Partition of Indegree (13. Binarized C12 [3-*] (761978)
Partitions - Max
```
```
18. Max of C13 and C17 (761978)
==============================================================================
Dimension: 761978
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    659478   86.5482    659478   86.5482 ANGUS_J(2006)25:137
         1    102500   13.4518    761978  100.0000 ADAMS_K(2004)8:475
 ----------------------------------------------------------------
       Sum    761978  100.0000

```
 102500 is the number of works in `CiteB.net` (saved). 













