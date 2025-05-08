# Data 
Data are taken from WoS. The query was formulated by Irina Pavlova (ANR-Lab HSE University). The articles on the topic of well-being were included into the dataset, which have 50+ citations. We used WoS2Pajek program created by Vladimir Batagelj to process the WoS dataset, and obtained the following files with the following entities: 
```
*** WoS2Pajek 1.5 
by V. Batagelj, February 23, 2017 / March 23, 2007

WoS2Pajek parameters
WoS  dir:  C:\wos2pajek15 (1)
ML   dir:  c:\Python27\Lib\site-packages\MontyLingua-2.1\Python
Proj dir:  C:/Users/User/Desktop/WoS_WellBeing
WoS file:  C:/Users/User/Desktop/WoS_WellBeing/Merged_wellbeing_200325.txt
MaxNum  :  1000000
step    :  500
ISI name:  False
clean   :  True
keywords:  [True, True, True, False]
titles  :  True
index   :  True

>>> End of processing of WoS file
number of works      =  781983
number of authors    =  281664
number of journals   =  44347
number of keywords   =  20426
number of records    =  24975
number of duplicates =  1
clean WoS data  : clean.WoS
works + titles  : titles.csv
works index file: vtxIndex.txt

*** FILES:
year of publication partition: C:/Users/User/Desktop/WoS_WellBeing\Year.clu
described / cited only partition: C:/Users/User/Desktop/WoS_WellBeing\DC.clu
number of pages vector: C:/Users/User/Desktop/WoS_WellBeing\NP.vec
citation network: C:/Users/User/Desktop/WoS_WellBeing\Cite.net
works X journals network: C:/Users/User/Desktop/WoS_WellBeing\WJ.net
works X keywords network: C:/Users/User/Desktop/WoS_WellBeing\WK.net
works X authors  network: C:/Users/User/Desktop/WoS_WellBeing\WA.net
finished: Wed May  7 23:44:53 2025
time used:  0:09:05.068000
***
```