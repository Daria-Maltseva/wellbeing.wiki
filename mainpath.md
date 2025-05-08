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
```
Number of vertices (n): 102500
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                596379              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00005676
Density2 [no loops allowed] = 0.00005676
Average Degree = 11.63666341
```

## Search Path Count 
### Strong components 
```
Dimension: 102500
The lowest value:   0
The highest value: 23

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    102449   99.9502    102449   99.9502 ADAMS_K(2004)8:475
         1         6    0.0059    102455   99.9561 BATAT_W(2021)32:87
         2         3    0.0029    102458   99.9590 BERDAHL_J(2018)74:422
         3         2    0.0020    102460   99.9610 CHENG_C(2009)65:51
         4         2    0.0020    102462   99.9629 MCLEAN_K(2010)20:166
         5         2    0.0020    102464   99.9649 HAKANEN_J(2008)22:224
         6         2    0.0020    102466   99.9668 SANDERSO_T(2010)62:640
         7         2    0.0020    102468   99.9688 KELLOWAY_E(2010)24:260
         8         2    0.0020    102470   99.9707 UMBERSON_D(2020)82:404
         9         2    0.0020    102472   99.9727 RAVENS-S_U(2008)17:10
        10         2    0.0020    102474   99.9746 JEBELLI_H(2019)145:0001729
        11         2    0.0020    102476   99.9766 SCHAUFEL_W(2020)17:ijerph17249495
        12         2    0.0020    102478   99.9785 CRABTREE_J(2010)66:553
        13         2    0.0020    102480   99.9805 SHACKLET_R(2019)229:10
        14         2    0.0020    102482   99.9824 FIORILLO_A(2020)63:89
        15         2    0.0020    102484   99.9844 SINGH_C(2020)186:12328
        16         2    0.0020    102486   99.9863 DUFFEE_J(2016)137:2016-0339
        17         2    0.0020    102488   99.9883 BRYCE_R(2016)21:258
        18         2    0.0020    102490   99.9902 MICHAUD_D(2016)139:1443
        19         2    0.0020    102492   99.9922 O'NEILL_B(2012)34:S339
        20         2    0.0020    102494   99.9941 MELIS_R(2008)63:283
        21         2    0.0020    102496   99.9961 LAPILLON_A(2013)162:S7
        22         2    0.0020    102498   99.9980 JOSEPH_S(2010)30:830
        23         2    0.0020    102500  100.0000 KAHNEMAN_D(2004)306:1776
 ----------------------------------------------------------------
       Sum    102500  100.0000
```
![image](https://github.com/user-attachments/assets/c545e898-f66b-4a4d-9557-445a4c042ebd)

Also save the file as `CiteB_SC.net` to get the descriptions of the papers. But generally, it is seen that the majority of cases of mutual citing is because of being published in the same issue.     

### SPC network 
We go back to `CiteB.net` and use the `Preprint transformation` function. Now we have 51 more nodes in the network. 
```
10. Preprint Transformation of N8 (102551)
==============================================================================
Number of vertices (n): 102551
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                596444              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00005671
Density2 [no loops allowed] = 0.00005671
Average Degree = 11.63214401
```
Then we do the following
```
Network - Acyclic network - Create weighted network + Vector - Traversal weights - Search path count (SPC)
```
We get a network `11. Citation weights SPC [flow] of N10 (102551)` with the following line weights: 
```
11. Citation weights SPC [flow] of N10 (102551)
==============================================================================
Lowest value of line:               0.00000000
Highest value of line:              0.28417724

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                0.0000]            0      0.0000            0    0.0000
 (                0.0000 ...                0.0316]       596319     99.9790       596319   99.9790
 (                0.0316 ...                0.0632]           76      0.0127       596395   99.9918
 (                0.0632 ...                0.0947]           20      0.0034       596415   99.9951
 (                0.0947 ...                0.1263]           14      0.0023       596429   99.9975
 (                0.1263 ...                0.1579]            8      0.0013       596437   99.9988
 (                0.1579 ...                0.1895]            4      0.0007       596441   99.9995
 (                0.1895 ...                0.2210]            1      0.0002       596442   99.9997
 (                0.2210 ...                0.2526]            1      0.0002       596443   99.9998
 (                0.2526 ...                0.2842]            1      0.0002       596444  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                   596444    100.0000
```
Now we search for the Main Path: 
```
Network - Acyclic network - Create (Sub)Network - Main paths - Global search - Standard 
```
We get a network of 54 nodes. 
![image](https://github.com/user-attachments/assets/8d30ad8e-57bc-4dbd-8202-19f5cc7e92b8)
Visualization through `LAYERS2.mcr`. 

Now lets try with Key Routes: 
```
Network - Acyclic network - Create (Sub)Network - Main paths - Global search - Key-Route [1-100]  
```
We get a network of 139 nodes.     
![image](https://github.com/user-attachments/assets/02ba9aaf-632f-47c7-b4e7-f2eca9ec34a9)

SPC, Main path and Key-Routes are saved as files. We need to extract the description to them from the file `titles`.
```
wdir <- "C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/ANR-Lab НИРы и Проекты/2025_WellBeing/WoS_WellBeing/Obtained_networks"
setwd(wdir)
wdir

list.files(path = ".", pattern = NULL, all.files = FALSE,
           full.names = FALSE, recursive = FALSE,
           ignore.case = FALSE, include.dirs = FALSE, no.. = FALSE)

list.files(path = ".", pattern = NULL, all.files = FALSE,
           full.names = FALSE, recursive = FALSE,
           ignore.case = FALSE, include.dirs = FALSE, no.. = FALSE)

description <- function(netFile,csvFile,T){
  f <- function(L){
    s <- unlist(strsplit(L,"[[:space:]]+"))
    if(s[1]=="") t <- s[3] else t <- s[2]
    t <- substr(t,2,nchar(t)-1)
    if(substr(t,1,1)=="=") t <- substr(t,2,nchar(t))
    return(t)
  }
  net <- file(netFile,"r")
  L <- readLines(net,n=1)       
  n <- as.integer(unlist(strsplit(L,"[[:space:]]+"))[2])
  S <- readLines(net,n=n);  close(net)
  N <- gsub("&#39;","'",unlist(lapply(S,f)))
  nn <- length(N); tit <- character(nn); aut <- character(nn); jrn <- character(nn);
  cod <- character(nn); wos <- integer(nn); yer <- integer(nn)
  for(k in 1:nn){j <- which(T$name==N[k]); 
  tit[k] <- ifelse(length(j)==0,NA,T$title[j])
  aut[k] <- ifelse(length(j)==0,NA,T$author[j])
  wos[k] <- ifelse(length(j)==0,NA,T$WoSline[j])
  jrn[k] <- ifelse(length(j)==0,NA,T$journal[j])
  cod[k] <- ifelse(length(j)==0,NA,T$code[j])
  yer[k] <- ifelse(length(j)==0,NA,T$year[j])
  #    cat(k,yer[k],tit[k],'\n'); flush.console()
  if(is.na(yer[k])){
    l <- regexpr("(",N[k],fixed=TRUE)[1]+1
    r <- regexpr(")",N[k],fixed=TRUE)[1]-1
    yer[k] <- as.integer(substr(N[k],l,r))
  }
  }
  D <- data.frame(name=as.character(N),WoSline=wos,author=as.character(aut),
                  title=as.character(tit),journal=as.character(jrn),year=yer,code=as.character(cod))
  write.csv2(D,file=csvFile,fileEncoding="UTF-8",row.names=FALSE,quote=FALSE)
  return(D)
}
T <- read.csv('titles.csv',sep=";",colClasses="character")
T$code <- 1
d <- description(netFile = 'MainPath.net', csvFile = 'titles_MainPath.csv', T = T)

T <- read.csv('titles.csv',sep=";",colClasses="character")
T$code <- 1
d <- description(netFile = 'KeyRoutes1-100.net', csvFile = 'titles_KeyRoutes1-100.csv', T = T)

T <- read.csv('titles.csv',sep=";",colClasses="character")
T$code <- 1
d <- description(netFile = 'Cite_Top-50.net', csvFile = 'titles_Cite_Top-50.csv', T = T)

T <- read.csv('titles.csv',sep=";",colClasses="character")
T$code <- 1
d <- description(netFile = 'CiteB_SC.net', csvFile = 'titles_CiteB_SC.csv', T = T)
```


 
 
















