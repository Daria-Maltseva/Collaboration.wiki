Все файлы для анализа лежат здесь: 
`C:\Users\d_mal\YandexDisk-dmaltseva@hse.ru\Грант Коллаборация РНФ\Грант_PROCESSING\Данные\Данные eLibrary\Сети\02.05.2023`        
[[Прошлые версии|blockold]]

# Blockmodeling 
## Constrcution of network 
Open 'Ct'.net'
Network - Create Partition - Components - Weak (2)

```
Weak Components of N1 [>=2] (37790, comp.=4112)
==============================================================================
Dimension: 37790
The lowest value:     0
The highest value: 4112

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     13546   35.8455     13546   35.8455 77246_T_Sulimova_7082
         1        11    0.0291     13557   35.8746 358198_OV_Kubrjak_7028
         2         2    0.0053     13559   35.8799 894916_RH_Bekmansu_198
         3         2    0.0053     13561   35.8852 0_DG_Kerimova_359
         4         2    0.0053     13563   35.8904 0_EG_Romanova_850
         5     11516   30.4737     25079   66.3641 338635_NA_Karmaev_14619
         6         2    0.0053     25081   66.3694 0_AV_Sharonov_421
         7        23    0.0609     25104   66.4303 0_DV_Chipisht_none
         8        12    0.0318     25116   66.4620 0_SM_Tomarova_none
         9         2    0.0053     25118   66.4673 0_AA_Arbuzov_196
        10         2    0.0053     25120   66.4726 1013510_MV_Makin_none
        11         2    0.0053     25122   66.4779 0_AN_Zubenko_8019
        12         3    0.0079     25125   66.4858 0_AA_Garin_1025
        13         2    0.0053     25127   66.4911 0_IV_Mos'jako_none
        14         4    0.0106     25131   66.5017 0_TP_Vodop'ja_804
        15         6    0.0159     25137   66.5176 0_SR_Jarullin_198
        16         2    0.0053     25139   66.5229 0_AA_Jakovenk_1096
        17         2    0.0053     25141   66.5282 792698_MI_Eziev_2114
        18         2    0.0053     25143   66.5335 0_DV_Fokina_7811
        19         2    0.0053     25145   66.5388 0_GN_Kipariso_none
        20         2    0.0053     25147   66.5441 0_AA_Borgojak_1261
        21         5    0.0132     25152   66.5573 0_ID_Gatin_445
        22         2    0.0053     25154   66.5626 0_RT_Teuvazhu_741
        23         4    0.0106     25158   66.5732 34448_OV_Iljuhina_7016
        24         5    0.0132     25163   66.5864 0_I_Vendilo_none
        25         5    0.0132     25168   66.5996 339504_AM_Karjakin_963
        26         3    0.0079     25171   66.6076 0_AV_Kazantse_none
        27         3    0.0079     25174   66.6155 0_EA_Isanshin_Sc
        28         4    0.0106     25178   66.6261 0_SD_Sinjutin_1097
        29        17    0.0450     25195   66.6711 0_RE_Hugaeva_4758
        30         2    0.0053     25197   66.6764 0_EE_Schelkae_400
        31         2    0.0053     25199   66.6817 526426_LR_Shakirov_198
        32         4    0.0106     25203   66.6922 0_S_Grigorja_none
        33        13    0.0344     25216   66.7266 0_AS_Akbashev_none
        34        12    0.0318     25228   66.7584 0_MS_Abdulloe_1487
        35         3    0.0079     25231   66.7663 0_AV_Mihalina_340
        36         5    0.0132     25236   66.7796 0_AA_Pankov_5287
        37         2    0.0053     25238   66.7849 291262_EG_Voronkov_588
        38         2    0.0053     25240   66.7902 610139_IS_Salahutd_none
        39         3    0.0079     25243   66.7981 641040_OV_Mantsero_1161
        40         3    0.0079     25246   66.8060 821052_S_Karandas_421
        41         9    0.0238     25255   66.8298 1098796_EL_Ermolaev_7163
        42         2    0.0053     25257   66.8351 0_MI_Murzabek_14701
        43         3    0.0079     25260   66.8431 118714_TS_Mostahov_120_1432
        44         8    0.0212     25268   66.8642 629729_BV_Idzhaeva_6264
        45         2    0.0053     25270   66.8695 0_OI_Kuzubova_14461
        46         2    0.0053     25272   66.8748 0_AS_Bozhenev_856
        47         2    0.0053     25274   66.8801 1085223_TS_Demin_190
        48         2    0.0053     25276   66.8854 493508_NV_Mednis_1171
        49         2    0.0053     25278   66.8907 674668_OA_Vasil'ch_6809
        50         2    0.0053     25280   66.8960 0_OS_Smolents_none
        51         7    0.0185     25287   6

```
Operations - Network + Partition - Cluster (5)

```
==============================================================================
2. Extracting N1 according to C1 [5] (11516)
==============================================================================
Number of vertices (n): 11516
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0           5343
Number of lines with value#1              0          16289
----------------------------------------------------------
Total number of lines                     0          21632
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00032623
Density2 [no loops allowed] = 0.00032626
Average Degree = 3.75686002
```

**Reduce according to ps-cores**      
Number of neighbours: ps-cores - the criterion is the sum of the weights        

Network - Create Vector - Generalized core - Sum - All      
Vector - Info - Look at the distribution of line weights - Choose how to cut      

```
=============================================================================
Dimension: 11516
The lowest value:                         0.2500
The highest value:                       63.5000
--------------------------------------------------------
Sum (all values):                     20134.1500

Arithmetic mean:                          1.7484
Median:                                   1.0000
Standard deviation:                       2.3628
 2.5% Quantile:                           0.3333
 5.0% Quantile:                           0.4000
95.0% Quantile:                           5.1000
97.5% Quantile:                           7.0000

       Vector Values                                 Frequency       Freq%     CumFreq  CumFreq%
------------------------------------------------------------------------------------------------
 (                       ...                0.2500]          0      0.0000           0    0.0000
 (                0.2500 ...                1.8718]       8277     71.8739        8277   71.8739
 (                1.8718 ...                3.4936]       2067     17.9489       10344   89.8229
 (                3.4936 ...                5.1154]        598      5.1928       10942   95.0156
 (                5.1154 ...                6.7372]        266      2.3098       11208   97.3255
 (                6.7372 ...                8.3590]        107      0.9291       11315   98.2546
 (                8.3590 ...                9.9808]         44      0.3821       11359   98.6367
 (                9.9808 ...               11.6026]         42      0.3647       11401   99.0014
 (               11.6026 ...               13.2244]         34      0.2952       11435   99.2966
 (               13.2244 ...               14.8462]         25      0.2171       11460   99.5137
 (               14.8462 ...               16.4679]         15      0.1303       11475   99.6440
 (               16.4679 ...               18.0897]         15      0.1303       11490   99.7742
 (               18.0897 ...               19.7115]          7      0.0608       11497   99.8350
 (               19.7115 ...               21.3333]          2      0.0174       11499   99.8524
 (               21.3333 ...               22.9551]          0      0.0000       11499   99.8524
 (               22.9551 ...               24.5769]          2      0.0174       11501   99.8697
 (               24.5769 ...               26.1987]          0      0.0000       11501   99.8697
 (               26.1987 ...               27.8205]          0      0.0000       11501   99.8697
 (               27.8205 ...               29.4423]          3      0.0261       11504   99.8958
 (               29.4423 ...               31.0641]          1      0.0087       11505   99.9045
 (               31.0641 ...               32.6859]          4      0.0347       11509   99.9392
 (               32.6859 ...               34.3077]          0      0.0000       11509   99.9392
 (               34.3077 ...               35.9295]          2      0.0174       11511   99.9566
 (               35.9295 ...               37.5513]          0      0.0000       11511   99.9566
 (               37.5513 ...               39.1731]          0      0.0000       11511   99.9566
 (               39.1731 ...               40.7949]          3      0.0261       11514   99.9826
 (               40.7949 ...               42.4167]          0      0.0000       11514   99.9826
 (               42.4167 ...               44.0385]          0      0.0000       11514   99.9826
 (               44.0385 ...               45.6603]          0      0.0000       11514   99.9826
 (               45.6603 ...               47.2821]          0      0.0000       11514   99.9826
 (               47.2821 ...               48.9039]          0      0.0000       11514   99.9826
 (               48.9039 ...               50.5256]          0      0.0000       11514   99.9826
 (               50.5256 ...               52.1474]          0      0.0000       11514   99.9826
 ```
Vector - Make partition - By intervals - Selected threshold (we tried 4)

 ```
3. From Vector V1 [4] (11516)
==============================================================================
Dimension: 11516
The lowest value:  1
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1     10639   92.3845     10639   92.3845 338635_NA_Karmaev_14619
         2       877    7.6155     11516  100.0000 144343_ZM_Saraliev_196_7082
 ----------------------------------------------------------------
       Sum     11516  100.0000

 ```
* Operations - Network + Partition - Extract

 ```
==============================================================================
Number of vertices (n): 877
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0            189
Number of lines with value#1              0           1774
----------------------------------------------------------
Total number of lines                     0           1963
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------
Density1 [loops allowed]    = 0.00510448
Density2 [no loops allowed] = 0.00511030
Average Degree = 4.47662486
```

## Overall structure  

Now we got new reduced network, now we can do the blockmodeling, but we need to make the nodes more visible -- we can binarize or recode line values. 

### 1. Binarized network 
**Binarize network**     
Network - create new network - transform - line values - set all line values to 1
 ```
All line values of N3 set to 1 (877)
==============================================================================
Number of vertices (n): 877
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                     0           1963
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00510448
Density2 [no loops allowed] = 0.00511030
Average Degree = 4.47662486
 ```

**Blockmodeling - indirect approach**
For the binarized network of 944 nodes, we make a blockmodeling:      

* Cluster - Create complete cluster      
* Operations - Network + Cluster - Dissimilarity* - Network based - d5 - Corrected Euclidean      

Get the dendrogram - look at the amount of subgroups        
[Dendro binarized](dendro_bin.pdf)       

Then:     
* Hierarchy: close clusters (close all clusters smaller than 25)   
* Hierarchy - Make partition 
* File - Network - Export as Matrics - Using Partition + Permutation 

![mat_4 groups](https://github.com/Daria-Maltseva/Collaboration/assets/47077350/7722867c-524d-4b77-8b25-9d066c368161)

We have 4 main groups: blue is a core group, green is semi-periphery, red is isolated group and yellow is periphery. 

**Shrink network**     
We got 6 clusters, so we decided to shrink the network to check the links between the groups
![matrix_bin_shrinked](https://github.com/Daria-Maltseva/Collaboration/assets/47077350/075f0fe7-12f7-46b7-84c9-31f12ac64e2a)

We think that the network with binarized line values and this number of clusters is better and we want to add this blockmodel result to the article.

### 2. Recoded network 

**Recode the line values**      
The distribution of the line values is the following. Line values are from 0.03571 to 65.5. 
```
==============================================================================
3. Extracting N2 according to C3 [2] (877)
==============================================================================
Lowest value of line:               0.03571429
Highest value of line:             63.50000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                0.0357]            0      0.0000            0    0.0000
 (                0.0357 ...                1.6630]         1194     60.8253         1194   60.8253
 (                1.6630 ...                3.2903]          293     14.9261         1487   75.7514
 (                3.2903 ...                4.9176]          194      9.8828         1681   85.6342
 (                4.9176 ...                6.5449]          137      6.9791         1818   92.6133
 (                6.5449 ...                8.1722]           49      2.4962         1867   95.1095
 (                8.1722 ...                9.7995]           24      1.2226         1891   96.3321
 (                9.7995 ...               11.4267]           19      0.9679         1910   97.3001
 (               11.4267 ...               13.0540]           17      0.8660         1927   98.1661
 (               13.0540 ...               14.6813]           11      0.5604         1938   98.7264
 (               14.6813 ...               16.3086]            6      0.3057         1944   99.0321
 (               16.3086 ...               17.9359]            4      0.2038         1948   99.2359
 (               17.9359 ...               19.5632]            5      0.2547         1953   99.4906
 (               19.5632 ...               21.1905]            2      0.1019         1955   99.5925
 (               21.1905 ...               22.8178]            2      0.1019         1957   99.6943
 (               22.8178 ...               24.4451]            1      0.0509         1958   99.7453
 (               24.4451 ...               26.0723]            0      0.0000         1958   99.7453
 (               26.0723 ...               27.6996]            0      0.0000         1958   99.7453
 (               27.6996 ...               29.3269]            0      0.0000         1958   99.7453
 (               29.3269 ...               30.9542]            0      0.0000         1958   99.7453
(               30.9542 ...               32.5815]            1      0.0509         1959   99.7962
 (               32.5815 ...               34.2088]            2      0.1019         1961   99.8981
 (               34.2088 ...               35.8361]            1      0.0509         1962   99.9491
 (               35.8361 ...               37.4634]            0      0.0000         1962   99.9491
 (               37.4634 ...               39.0907]            0      0.0000         1962   99.9491
 (               39.0907 ...               40.7180]            0      0.0000         1962   99.9491
 (               40.7180 ...               42.3452]            0      0.0000         1962   99.9491
 (               42.3452 ...               43.9725]            0      0.0000         1962   99.9491
 (               43.9725 ...               45.5998]            0      0.0000         1962   99.9491
 (               45.5998 ...               47.2271]            0      0.0000         1962   99.9491
 (               47.2271 ...               48.8544]            0      0.0000         1962   99.9491
 (               48.8544 ...               50.4817]            0      0.0000         1962   99.9491
 (               50.4817 ...               52.1090]            0      0.0000         1962   99.9491
 (               52.1090 ...               53.7363]            0      0.0000         1962   99.9491
 (               53.7363 ...               55.3635]            0      0.0000         1962   99.9491
 (               55.3635 ...               56.9908]            0      0.0000         1962   99.9491
 (               56.9908 ...               58.6181]            0      0.0000         1962   99.9491
 (               58.6181 ...               60.2454]            0      0.0000         1962   99.9491
 (               60.2454 ...               61.8727]            0      0.0000         1962   99.9491
 (               61.8727 ...               63.5000]            1      0.0509         1963  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                     1963    100.0000
````
We decided to choose the values of 0.5 and 4 as the dividing values:     

Transform - .. - line values - recode [0.5 4]. We got the following number of nodes of weights 1, 2, and 3:   
 ```
==============================================================================
12. Recoded N3 [0.5 4] (877)
==============================================================================
Lowest value of line:               1.00000000
Highest value of line:              3.00000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                1.0000]          721     36.7295          721   36.7295
 (                1.0000 ...                2.0000]          853     43.4539         1574   80.1834
 (                2.0000 ...                3.0000]          389     19.8166         1963  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                     1963    100.0000
 ```

**Blockmodeling - indirect approach**           
We made blockmodeling in the same way, and we got 7 clusters. 

[Dendro recoded](dendro_recoded.pdf)

![matrix_new_recoded2](https://github.com/Daria-Maltseva/Collaboration/assets/47077350/d1ba799b-b6ff-4e37-9c1f-25383d0cfdbd)

The distribution of the number of nodes in the obtained clusters is the following: 
```
==============================================================================
7. From Hierarchy H3 (877)
==============================================================================
Dimension: 877
The lowest value:  1
The highest value: 7

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1       555   63.2839       555   63.2839 144343_ZM_Saraliev_196_7082
         2       179   20.4105       734   83.6944 327777_OA_Zolotare_639_1432
         3        40    4.5610       774   88.2554 863513_VV_Uzunov_1432
         4        49    5.5872       823   93.8426 501487_JUR_Vishnevs_290
         5        24    2.7366       847   96.5792 646038_AP_Bandurin_633_13947
         6        17    1.9384       864   98.5177 723719_OV_Surtaeva_258
         7        13    1.4823       877  100.0000 74352_IA_Seleznev_1432
 ----------------------------------------------------------------
       Sum       877  100.0000
```

## Structure in dynamic 

We choose 4 main periods:
* 2010-2012
* 2013-2015
* 2016-2018
* 2019-2021      
We can construct WA networks for each period and make Ct' networks.      
However, as there are many authors in each period, we discussed that we can look at the blockmodels of the most productive authors.  

And here we have some questions: 
* Can we compare the **statistics of networks** constructed for each period if they don't have the same number of nodes? Like in the [article](http://patrickdoreian.com/wp-content/uploads/2017/12/Dynamics-of-Slovene-Science-2011.pdf) of Luka, Nusa, and Pat? 
* Did we understand you right that for comparisons of the networks in sense of **blockmodeling structures**, we need to have the networks of the same size for all periods? 
* * Should we analyze the networks with the same amount of 877 nodes in all 4 periods? 
* * Should we analyze the networks with the reduced size of nodes (the core) in all 4 periods? 
* * How to construct such networks? 

# August 2023 -- New try 
`C:\Users\d_mal\YandexDisk-dmaltseva@hse.ru\Грант Коллаборация РНФ\Грант_PROCESSING\Анализ данных\Анализ библио\Август 2023`

## Main component of Ct' network 
We take the `Ct' net` and look at it main component (larger than 2): 
```
3. Extracting N1 according to C3 [1] (11516)
==============================================================================
Number of vertices (n): 11516
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0           5343
Number of lines with value#1              0          16289
----------------------------------------------------------
Total number of lines                     0          21632
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------
Density1 [loops allowed]    = 0.00032623
Density2 [no loops allowed] = 0.00032626
Average Degree = 3.75686002
```
Distribution of distances: 
```
Distribution of Distances
==============================================================================
 Working...
 Number of unreachable pairs: 0
 Average distance among reachable pairs: 8.14082
 The most distant vertices: 939265_VS_Baturin_752 (11) and 0_KS-I_Aliev_none (4532). Distance is 24.
 Time spent:  0:00:09
```
Network - Create Vector - Generalized core - Sum - All       
Vector - Info - Look at the distribution of line weights - Choose how to cut         
Vector - Make partition - By intervals - Selected threshold     
[4] -> 877, MK = 727 nodes     
[5] -> 584, MK = 424 nodes      
[6] -> 388, MK = 214 nodes     

## Blockmodeling 
Binarized obtained network     
Complete cluster     
Operations -- Network + Cluster -- Dissimilarity (Corrected Euclidean)  
Dendrogram      
Hierarchy -- Close clusters 
Hierarchy -- Make partition 
File - Network - Export as Matrix - Using Partition + Permutation     

<img width="123" alt="image" src="https://github.com/Daria-Maltseva/Collaboration/assets/40298662/497139e0-2665-4301-8231-e0ecafd2e936">
<img width="467" alt="image" src="https://github.com/Daria-Maltseva/Collaboration/assets/40298662/7f58cf98-0ab7-4f99-8154-b2a00aa67979">

I tried with the weighted network, but didn't like the obtained result.     

## Temporal analysis 
Using **Islands approach**, we can extract 731 island in range [5, 200].        
Idea for the comparison: to make distributions of islands and compare them for 4 periods.      
