Все файлы для анализа лежат здесь: 
`C:\Users\d_mal\YandexDisk-dmaltseva@hse.ru\Грант Коллаборация РНФ\Грант_PROCESSING\Данные\Данные eLibrary\Сети\02.05.2023`

# Блокмоделинг: общая структура  
Для изучения общей структуры сети коллабораций можно использовать сеть `Ct'.net` - третья сеть коллаборации по Ньюману. Думаю, что нужно убрать связи ниже определенного порогового значения, чтобы сеть стала нормального размера, подходящего для блокмоделинга (только нужно, чтобы это был единый main component). 
Веса связей в сети Ct'.net: 
```
7. Ct'_net  (37790)
==============================================================================
Lowest value of line:               0.03571429
Highest value of line:             63.50000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                0.0357]            0      0.0000            0    0.0000
 (                0.0357 ...                3.3759]        32385     98.0621        32385   98.0621
 (                3.3759 ...                6.7162]          473      1.4322        32858   99.4943
 (                6.7162 ...               10.0564]           90      0.2725        32948   99.7668
 (               10.0564 ...               13.3966]           40      0.1211        32988   99.8880
 (               13.3966 ...               16.7368]           15      0.0454        33003   99.9334
 (               16.7368 ...               20.0771]           10      0.0303        33013   99.9637
 (               20.0771 ...               23.4173]            5      0.0151        33018   99.9788
 (               23.4173 ...               26.7575]            2      0.0061        33020   99.9849
 (               26.7575 ...               30.0977]            0      0.0000        33020   99.9849
 (               30.0977 ...               33.4380]            3      0.0091        33023   99.9939
 (               33.4380 ...               36.7782]            1      0.0030        33024   99.9970
 (               36.7782 ...               40.1184]            0      0.0000        33024   99.9970
 (               40.1184 ...               43.4587]            0      0.0000        33024   99.9970
 (               43.4587 ...               46.7989]            0      0.0000        33024   99.9970
 (               46.7989 ...               50.1391]            0      0.0000        33024   99.9970
 (               50.1391 ...               53.4793]            0      0.0000        33024   99.9970
 (               53.4793 ...               56.8196]            0      0.0000        33024   99.9970
 (               56.8196 ...               60.1598]            0      0.0000        33024   99.9970
 (               60.1598 ...               63.5000]            1      0.0030        33025  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                    33025    100.000
```
При трешхолде в 3.5 получается сеть из 1022 узлов: 
```
3. All Degree Partition of N9 (37790)
==============================================================================
Dimension: 37790
The lowest value:  0
The highest value: 9

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     36768   97.2956     36768   97.2956 358198_OV_Kubrjak_7028
         1       860    2.2757     37628   99.5713 339504_AM_Karjakin_963
         2       112    0.2964     37740   99.8677 938246_AS_Tabakova_400
         3        33    0.0873     37773   99.9550 205951_LV_Klimenko_322
         4        10    0.0265     37783   99.9815 545485_LV_Rozhkova_605
         5         1    0.0026     37784   99.9841 170040_AV_Serikov_322_1432
         6         2    0.0053     37786   99.9894 767943_TK_Rostovsk_924_1432_1488_4812_5350_13701
         7         1    0.0026     37787   99.9921 504328_MV_Morev_815
         8         2    0.0053     37789   99.9974 74486_SG_Maksimov_258_7082
         9         1    0.0026     37790  100.0000 429210_SI_Samygin_14461
 ----------------------------------------------------------------
       Sum     37790  100.0000
```
Подойдет ли это для непрямого подхода или надо меньше узлов? Можно попробовать 4. 
Думаю, что нужно использовать для расчета расстояний индекс, учитывающий веса связей (D5 или D6). 

## Network reduction

Open _Ct'.net_
It is too big for blockmodeling (N of vertices is 37790), so we need to reduce it to appropriate size

We used ps-cores approach
* Number of neighbours: ps-cores - the criterion is the sum of the weights 
* make a cut in respect to ps-core
* look to the structure

We selected this approach:

```
* Network - Create Vector - Generalized core - Sum - All
* Vector - Info - Look at the distribution of line weights - Choose how to cut (we selected 4)
* Vector - Make partition - By intervals - Selected threshold (choose the threshold so that it the number of nodes will be manageable) 
* Operations - Network + Partition - Extract
```
As a result we have a network with 1027 vertices

```Extracting N21 according to C21 [2] (1027)
==============================================================================
Number of vertices (n): 1027
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0            192
Number of lines with value#1              0           1865
----------------------------------------------------------
Total number of lines                     0           2057
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00390053
Density2 [no loops allowed] = 0.00390433
Average Degree = 4.00584226
```

## Indirect blockmodeling
```
* Cluster - Create complete cluster`
* Operations - Network + Cluster - Dissimilarity* - Network based - d5 - Corrected Euclidean 
```
Get the dendrogram - look at the amount of subgroups 
```
* Hierarchy: close clusters (close all clusters smaller than 25)   
* Hierarchy - Make partition 
* File - Network - Export as Matrics - Using Partition + Permutation 
```

* [matrix_ps_more-more_black_line.pdf](https://github.com/Daria-Maltseva/Collaboration/files/11419314/matrix_ps_more-more_black_line.pdf)
* [dendra_ps.pdf](https://github.com/Daria-Maltseva/Collaboration/files/11419321/dendra_ps.pdf)
* [matrix_ps_more-more_black.pdf](https://github.com/Daria-Maltseva/Collaboration/files/11419327/matrix_ps_more-more_black.pdf)
* ![matrix_general3](https://user-images.githubusercontent.com/47077350/236775205-f1a09e49-091d-4061-ad53-ea77630c156e.png)
* [matrix_ps.pdf](https://github.com/Daria-Maltseva/Collaboration/files/11419325/matrix_ps.pdf)

# Блокмоделинг: структуры в динамике 
Чтобы построить блокмоделинг в динамике, нужно выделить временные периоды на основании сети `WA_clean.net` и файла с разделением публикаций по годам `year_RNF.clu`. 

We choose 4 main periods:
* 1.2010-2012
* 2.2013-2015
* 3.2016-2018
* 4.2019-2021

## Разделение сети на сети по периодам 
В качестве референса - как делать такое разделение - можно смотреть на описание построения [reduced networks](https://github.com/bavla/SocNet/wiki/Reduce). Суть в том, что у нас двумодальная сеть, а кластеринг по годам относится только к первому mode (works). Соответственно, нужно создать constant partition, соответствующий второму mode, у которого все значения будут одинаковыми [1]. И потом Fuse partitions -- и экстрагировать двумодальную подсеть, где будут работы с определенными кластерами по годам и авторы, которые этим работам соответствуют (для этого делаем input degree partition). 

### Networks preparation
The logic is as follow:
1.'WA_clean.net' - to reduce according to the periods from partition 'year_RNF.clu'
2. We need to normalize networks by Newman normalization with macros 'norm2.mcr' and 'norm2p.mcr'
3. To reduce normalized networks with ps-cores approach
4. Indirect blockmodeling 

Open WA_clean.net' and 'year_RNF.clu'
```
* Partition - Create constant partition (37790)
* Partitions - Fuse partitons year_RNF(1) + constant (2)
```
```
Fusion of C1 and C2 (113022)
==============================================================================
Dimension: 113022
The lowest value:  2010
The highest value: 2022

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
      2010      4561    4.0355      4561    4.0355         1
      2011      5478    4.8468     10039    8.8823        26
      2012      6218    5.5016     16257   14.3839       338
      2013      6328    5.5989     22585   19.9828      1525
      2014      7135    6.3129     29720   26.2958      6092
      2015      8260    7.3083     37980   33.6041     12012
      2016      8536    7.5525     46516   41.1566     21830
      2017      7314    6.4713     53830   47.6279     28672
      2018      6818    6.0325     60648   53.6603     41555
      2019      5884    5.2061     66532   58.8664     48881
      2020      4898    4.3337     71430   63.2001     56403
      2021      3802    3.3639     75232   66.5640     60038
      2022     37790   33.4360    113022  100.0000     75233
 ----------------------------------------------------------------
       Sum    113022  100.0000
```
The cluster 2022 - is not a year - it is authors
```
* Operations - Network + Partition - Extract - Subnetwork Induced by Union of Selected clusters [2010-2012,2022]
```
```
==============================================================================
Info on 2-Mode Network 7. Extracting N1 according to C3 [2010-2012,2022] [2-Mode] (54047)
==============================================================================
2-Mode Network.
Number of vertices (n): 54047
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 20662              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=16257, Cols=37790
Density [2-Mode] = 0.00003363
Average Degree = 0.76459378

```
We have cluster with 16257 works, now we need to reduce the number of authors

Network - 2-mode network - partition into 2 modes

```
2-Mode partition of N7 (54047)
==============================================================================
Dimension: 54047
The lowest value:  1
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1     16257   30.0794     16257   30.0794 15485609
         2     37790   69.9206     54047  100.0000 358198_OV_Kubrjak_7028
 ----------------------------------------------------------------
       Sum     54047  100.0000
```
Partition - Binarize [1]

```
Binarized C13 [1] (54047)
==============================================================================
Dimension: 54047
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     37790   69.9206     37790   69.9206 358198_OV_Kubrjak_7028
         1     16257   30.0794     54047  100.0000 15485609
 ----------------------------------------------------------------
       Sum     54047  100.0000
```

Input degree partition

```
==============================================================================
15. Input Degree Partition of N7 (54047)
==============================================================================
Dimension: 54047
The lowest value:   0
The highest value: 41

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     43508   80.5003     43508   80.5003 15485609
         1      7014   12.9776     50522   93.4779 358198_OV_Kubrjak_7028
         2      1592    2.9456     52114   96.4235 761530_IB_Skudnova_322
         3       727    1.3451     52841   97.7686 339504_AM_Karjakin_963
         4       400    0.7401     53241   98.5087 144343_ZM_Saraliev_196_7082
         5       230    0.4256     53471   98.9343 639685_EV_Zajtseva_290
         6       153    0.2831     53624   99.2173 165135_NE_Markova_1432
         7       106    0.1961     53730   99.4135 733678_NV_Zybunovs_7082
         8        68    0.1258     53798   99.5393 76803_AA_Bezrukov_4728
         9        53    0.0981     53851   99.6374 74247_SG_Klimova_1432
        10        43    0.0796     53894   99.7169 493242_AV_Rostova_1017
        11        32    0.0592     53926   99.7761 278084_VF_Bondaren_2237_4093_6548
        12        25    0.0463     53951   99.8224 501347_SV_Guzenina_5246
        13        15    0.0278     53966   99.8501 170040_AV_Serikov_322_1432
        14        14    0.0259     53980   99.8760 488745_LS_Jakovlev_7082
        15        10    0.0185     53990   99.8945 663495_EJU_Krasova_199_4812
        16         7    0.0130     53997   99.9075 73018_VI_Dobren'k_2541
        17         6    0.0111     54003   99.9186 205951_LV_Klimenko_322
        18         6    0.0111     54009   99.9297 77019_SA_Kravchen_901_2541
        19         7    0.0130     54016   99.9426 277051_EI_Boev_919_3262
        20         7    0.0130     54023   99.9556 251544_DM_Rogozin_1432_7082
        21         2    0.0037     54025   99.9593 633423_NP_Goncharo_258_7082
        22         3    0.0056     54028   99.9648 782230_IS_Romanych_4812_14612
        23         4    0.0074     54032   99.9722 638404_JAV_Evseeva_11
        24         2    0.0037     54034   99.9759 371428_RN_Lunkin_743
        25         3    0.0056     54037   99.9815 497755_VI_Savinkov_5_1432_2990_4812
        26         2    0.0037     54039   99.9852 73093_EV_Jakimova_11
        28         1    0.0019     54040   99.9870 681658_OA_Simonova_11_421
        29         2    0.0037     54042   99.9907 225688_LV_Girko_11
        30         1    0.0019     54043   99.9926 75266_NV_Dulina_306_1000
        32         1    0.0019     54044   99.9944 584282_VB_Bokareva_1107
        34         1    0.0019     54045   99.9963 1382_ZHT_Toschenk_5_5350
        36         1    0.0019     54046   99.9981 616306_NP_Romanova_1056
        41         1    0.0019     54047  100.0000 72610_MK_Gorshkov_1432_14554
 ----------------------------------------------------------------
       Sum     54047  100.0000

```

Input degree as first, binarized degree as second 
Partitions - Max of two partitions

```
Max of C15 and C14 (54047)
==============================================================================
Dimension: 54047
The lowest value:   0
The highest value: 41

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     27251   50.4209     27251   50.4209 894916_RH_Bekmansu_198
         1     23271   43.0570     50522   93.4779 15485609
         2      1592    2.9456     52114   96.4235 761530_IB_Skudnova_322
         3       727    1.3451     52841   97.7686 339504_AM_Karjakin_963
         4       400    0.7401     53241   98.5087 144343_ZM_Saraliev_196_7082
         5       230    0.4256     53471   98.9343 639685_EV_Zajtseva_290
         6       153    0.2831     53624   99.2173 165135_NE_Markova_1432
         7       106    0.1961     53730   99.4135 733678_NV_Zybunovs_7082
         8        68    0.1258     53798   99.5393 76803_AA_Bezrukov_4728
         9        53    0.0981     53851   99.6374 74247_SG_Klimova_1432
        10        43    0.0796     53894   99.7169 493242_AV_Rostova_1017
        11        32    0.0592     53926   99.7761 278084_VF_Bondaren_2237_4093_6548
        12        25    0.0463     53951   99.8224 501347_SV_Guzenina_5246
        13        15    0.0278     53966   99.8501 170040_AV_Serikov_322_1432
        14        14    0.0259     53980   99.8760 488745_LS_Jakovlev_7082
        15        10    0.0185     53990   99.8945 663495_EJU_Krasova_199_4812
        16         7    0.0130     53997   99.9075 73018_VI_Dobren'k_2541
        17         6    0.0111     54003   99.9186 205951_LV_Klimenko_322
        18         6    0.0111     54009   99.9297 77019_SA_Kravchen_901_2541
        19         7    0.0130     54016   99.9426 277051_EI_Boev_919_3262
        20         7    0.0130     54023   99.9556 251544_DM_Rogozin_1432_7082
        21         2    0.0037     54025   99.9593 633423_NP_Goncharo_258_7082
        22         3    0.0056     54028   99.9648 782230_IS_Romanych_4812_14612
        23         4    0.0074     54032   99.9722 638404_JAV_Evseeva_11
        24         2    0.0037     54034   99.9759 371428_RN_Lunkin_743
        25         3    0.0056     54037   99.9815 497755_VI_Savinkov_5_1432_2990_4812
        26         2    0.0037     54039   99.9852 73093_EV_Jakimova_11
        28         1    0.0019     54040   99.9870 681658_OA_Simonova_11_421
        29         2    0.0037     54042   99.9907 225688_LV_Girko_11
        30         1    0.0019     54043   99.9926 75266_NV_Dulina_306_1000
        32         1    0.0019     54044   99.9944 584282_VB_Bokareva_1107
        34         1    0.0019     54045   99.9963 1382_ZHT_Toschenk_5_5350
        36         1    0.0019     54046   99.9981 616306_NP_Romanova_1056
        41         1    0.0019     54047  100.0000 72610_MK_Gorshkov_1432_14554
 ----------------------------------------------------------------
       Sum     54047  100.0000
```
Operations - Network+ Partition - Extract (1-*)
```
==============================================================================
Info on 2-Mode Network 18. Extracting N7 according to C16 [1-*] (26796)
==============================================================================
2-Mode Network.
Number of vertices (n): 26796
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 20662              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=16257, Cols=10539
Density [2-Mode] = 0.00012060
Average Degree = 1.54217047
```

Save 'rWA_2010-2012.net'

## Newman normalization
[collab3]
(https://github.com/Daria-Maltseva/Collaboration/wiki/collab3)

Используем сеть коллаборации по Ньюману.
Сеть rWA_2010-2013 Info - Rows (
* Нормализуем сети:
* -- Стандартным образом - Play macro2.mcr (то, что мы использовали для построения сети Cn)
* -- По Ньюману - Play macro2p.mcr
* Транспонируем стандартно нормализованную сеть и выбираем как первую:
* -- Normalized netw N - Transpose - > Transposed norm netw N - as 1st network Выбираем нормализованную по Ньюману сеть как вторую:
* -- Normalized 2-mode netw N' - as 2nd network
* Убираем петли: Arcs -> Edges - Bidirectional only - SUM values
* Получаем сеть Ct'_1.net

```
C:\Users\Dmitriy Kim\Downloads\archive\Dynamics\Ct'_1.net (10539)
==============================================================================
Number of vertices (n): 10539
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0           1905
Number of lines with value#1              0           2920
----------------------------------------------------------
Total number of lines                     0           4825
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00008688
Density2 [no loops allowed] = 0.00008689
Average Degree = 0.91564665

```

## Network reduction

Open _Ct'_1.net_
It is too big for blockmodeling (N of vertices is 10539), so we need to reduce it to appropriate size

We used ps-cores approach
* Number of neighbours: ps-cores - the criterion is the sum of the weights 
* make a cut in respect to ps-core
* look to the structure

We selected this approach:

* Network - Create Vector - Generalized core - Sum - All
* Vector - Info - Look at the distribution of line weights - Choose how to cut (we selected 2)
```
ll Sum Pcore of N7 (10539)
==============================================================================
Dimension: 10539
The lowest value:                         0.0000
The highest value:                       11.0000
--------------------------------------------------------
Sum (all values):                      5488.1452

Arithmetic mean:                          0.5207
Median:                                   0.0000
Standard deviation:                       0.7600
 2.5% Quantile:                           0.0000
 5.0% Quantile:                           0.0000
95.0% Quantile:                           2.0000
97.5% Quantile:                           2.0000

       Vector Values                                 Frequency       Freq%     CumFreq  CumFreq%
------------------------------------------------------------------------------------------------
 (                       ...                0.0000]       5648     53.5914        5648   53.5914
 (                0.0000 ...                0.5790]        457      4.3363        6105   57.9277
 (                0.5790 ...                1.1579]       3618     34.3296        9723   92.2573
 (                1.1579 ...                1.7368]        186      1.7649        9909   94.0222
 (                1.7368 ...                2.3158]        395      3.7480       10304   97.7702
 (                2.3158 ...                2.8947]         57      0.5408       10361   98.3110
 (                2.8947 ...                3.4737]         94      0.8919       10455   99.2030
 (                3.4737 ...                4.0526]         36      0.3416       10491   99.5445
 (                4.0526 ...                4.6316]          8      0.0759       10499   99.6205
 (                4.6316 ...                5.2105]         16      0.1518       10515   99.7723
 (                5.2105 ...                5.7895]          9      0.0854       10524   99.8577
 (                5.7895 ...                6.3684]          4      0.0380       10528   99.8956
 (                6.3684 ...                6.9474]          0      0.0000       10528   99.8956
 (                6.9474 ...                7.5263]          1      0.0095       10529   99.9051
 (                7.5263 ...                8.1053]          4      0.0380       10533   99.9431
 (                8.1053 ...                8.6842]          0      0.0000       10533   99.9431
 (                8.6842 ...                9.2632]          2      0.0190       10535   99.9620
 (                9.2632 ...                9.8421]          0      0.0000       10535   99.9620
 (                9.8421 ...               10.4210]          2      0.0190       10537   99.9810
 (               10.4210 ...               11.0000]          2      0.0190       10539  100.0000
------------------------------------------------------------------------------------------------
  Total                                                  10539    100.0000
```

* Vector - Make partition - By intervals - Selected threshold (choose the threshold so that it the number of nodes will be manageable) 
```
==============================================================================
8. From Vector V4 [2] (10539)
==============================================================================
Dimension: 10539
The lowest value:  1
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1     10294   97.6753     10294   97.6753 358198_OV_Kubrjak_7028
         2       245    2.3247     10539  100.0000 144343_ZM_Saraliev_196_7082
 ----------------------------------------------------------------
       Sum     10539  100.0000
```
* Operations - Network + Partition - Extract
```
==============================================================================
8. Extracting N7 according to C8 [2] (245)
==============================================================================
Number of vertices (n): 245
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0             14
Number of lines with value#1              0            177
----------------------------------------------------------
Total number of lines                     0            191
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00636401
Density2 [no loops allowed] = 0.00639010
Average Degree = 1.55918367
```

Save rCt'_1.net with 245 vertices 

## Indirect blockmodeling

```
* Cluster - Create complete cluster`
* Operations - Network + Cluster - Dissimilarity* - Network based - d5 - Corrected Euclidean 
```
Get the dendrogram - look at the amount of subgroups 
```
* Hierarchy: close clusters (close all clusters smaller than 25)   
* Hierarchy - Make partition 
* File - Network - Export as Matrics - Using Partition + Permutation 
```


