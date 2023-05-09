# Сеть коллаборации 2 Cn 
## Построение 
Используем оригинальную сеть `WA_clean.net`. В этом подходе работаем с нормализованной сетью.      
Macro `norm2.mcr`, при использовании указываем количество в первом mode (75232)     
-- Transposed Network as 1st netw (from 1st netw - Transposed WAr Simpl)    
-- Normalized Network N as 2nd netw (by norm2.mcr) Networks    
-- Multiply Networks -> Cn.net     
```
12. Cn (37790)
==============================================================================
Number of vertices (n): 37790
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1          14161              0
Number of lines with value#1          89679              0
----------------------------------------------------------
Total number of lines                103840              0
----------------------------------------------------------
Number of loops                       37790              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.00007271
Average Degree = 5.49563377
```
## Collaborativeness index
move the diagonal of Cn to a vector (get loops) = total contribution (in sense of fractional approach). Топ-50 авторов: 
```
==============================================================================
7. Loops from N12 (37790)
==============================================================================
Dimension: 37790
The lowest value:                         0.1250
The highest value:                      120.1667

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1     29089                    120.1667   129623_VA_Il'in_815
         2     21323                    113.5000   442046_JUV_Stavropo_259_808
         3      6905                    112.8333   767943_TK_Rostovsk_924_1432_1488_4812_5350_13701
         4     33205                    107.3667   137655_GE_Zborovsk_290_1255_7366_14141
         5     22956                    107.2083   1382_ZHT_Toschenk_5_5350
         6     34150                    105.0881   72232_JUG_Volkov_322_1432_3455_14829
         7      2679                     96.0000   73093_EV_Jakimova_11
         8      6521                     95.0000   664648_FA_Igebaeva_704
         9     25909                     93.6667   331427_SA_Il'inyh_1068
        10      5925                     93.0000   752877_MA_Jadova_11_6375
        11      3675                     90.7917   77019_SA_Kravchen_901_2541
        12      4064                     88.5000   638404_JAV_Evseeva_11
        13     13835                     87.7833   71622_ON_Janitsky_198_1074_1432
        14     21906                     87.6667   251886_IV_Trotsuk_421_425
        15      4448                     87.1012   72610_MK_Gorshkov_1432_14554
        16      5307                     84.2690   429210_SI_Samygin_14461
        17     26211                     82.1190   74486_SG_Maksimov_258_7082
        18      2981                     77.5000   622383_AJU_Dolgov_11_421_14032
        19     35933                     72.8286   75266_NV_Dulina_306_1000
        20     35433                     71.5000   1034608_EL_Ushkova_11
        21     24240                     65.8000   156083_NG_Hajrulli_791
        22     19933                     65.4381   674856_NH_Gafiatul_322_761
        23     12790                     64.0833   259120_PA_Ambarova_290
        24     26206                     63.5333   73979_HV_Dzutsev_1432_4812
        25     11569                     62.4214   478776_MM_Shahbano_436_1432
        26     36188                     62.0452   287431_AV_Verescha_322_1432_14461
        27     24093                     61.8333   504328_MV_Morev_815
        28     12028                     61.5333   251544_DM_Rogozin_1432_7082
        29     19370                     61.0000   616965_AP_Abramov_919
        30     23233                     60.2500   77363_OB_Bozhkov_1432
        31     25659                     59.1667   71905_NE_Tihonova_421_1432
        32      8958                     57.8667   265785_VP_Babintse_340_1279_6227
        33     27663                     56.4583   72609_AL_Andreev_353_1432
        34     32928                     55.7679   133364_NV_Romanovs_5_1432_5350_15073
        35     22558                     55.5000   478189_FI_Sharkov_804_901_7082
        36     23567                     55.3333   628773_EV_Kargapol_306_639_1161_13831
        37     22546                     55.0833   182860_VG_Nikolaev_11_421
        38     12428                     53.6667   380361_AV_Mahijano_359_6388
        39     37787                     52.8429   0_SA_Gurov_340
        40     21336                     52.8333   851131_MD_Napso_13851
        41     32885                     52.3333   392710_LV_Namrueva_1432_6264
        42     16547                     51.8667   127074_RN_Abramov_421_1432
        43     21494                     51.5000   415159_NV_Prokazin_7082
        44     10554                     50.8333   427272_RM_Sadykov_211_835_1432
        45      3953                     50.5190   472150_MI_Cherepan_258
        46     11379                     50.5000   111380_FE_Sheregi_150_353_1432_3356_8022_17492
        47     31758                     50.4286   497528_GS_Shirokal_1432_1539_4686
        48     29888                     50.0500   800637_OV_Rogach_1074_4812
        49     18679                     50.0000   812650_VA_Sushko_2541
        50     35229                     49.9524   145046_OE_Nojanzin_258_7082
--------------------------------------------------------
Sum (all values):                     75228.0000

Arithmetic mean:                          1.9907
Median:                                   1.0000
Standard deviation:                       4.5182
 2.5% Quantile:                           0.2500
 5.0% Quantile:                           0.2500
95.0% Quantile:                           7.5000
97.5% Quantile:                          12.5000

       Vector Values                                 Frequency       Freq%     CumFreq  CumFreq%
------------------------------------------------------------------------------------------------
 (                       ...                0.1250]        154      0.4075         154    0.4075
 (                0.1250 ...               40.1389]      37557     99.3834       37711   99.7909
 (               40.1389 ...               80.1528]         62      0.1641       37773   99.9550
 (               80.1528 ...              120.1667]         17      0.0450       37790  100.0000
------------------------------------------------------------------------------------------------
  Total                                                  37790    100.0000
```
self-sufficiency [v] = total [v] (total contribution) / indegree [v] (author`s N of works). Алгоритм:   
```
select the WA_clean 
-- Network/Create Vector/Centrality/Degree/Input
-- Network/2-Mode Network/Partition into 2 Modes
select the 2-Mode partition
-- Operations /Vector+Partition/Extract SubVector [2]
-- File/Vector/Change Label [author's total N of works]
select the Total contribution vector as First
select the author's total N of works vector as Second
-- Vectors/Divide (First/Second)
-- File/Vector/Change Label [self-sufficiency]
```
collaborativeness = 1 - self-sufficiency
```
select the Collaboration Cn network
-- Vector/Create Constant Vector [OK]     
   Constant [1.0000] vector (37790) - по 1.0000   
select the self-sufficiency vector as Second
-- Vectors/Subtract (First-Second) (1 - self-suff. = collaborativeness]
-- File/Vector/Change Label [collaborativeness]
```
Ordering
```
Order by Total contribution:
-- select the Total contribution vector
-- Vector/Make Permutation - те, у кого больше, оказались с самыми высокими значениями permutation, поэтому: 
-- Permutation/Mirror Permutation - сделали их на первых местах 
-- Operations/Network+Permutation/Reorder Network - по этому permutation изменили порядок сети 
-- File/Network/Change Label: Reordered Collaboration 2 [Cn]]
-- Operations/Vector+Permutation/Reorder Vector - изменили порядок вектора self-contribution 
-- File/Vector/Change Label [Ordered self-contribution]
...
select the author's total N of works
Operations/Vector+Permutation/Reorder Vector - то же самое с вектором  author's total N of works 
File/Vector/Change Label [Ordered author's total N of works]
...
select the collaborativeness vector 
Operations/Vector+Permutation/Reorder Vector
File/Vector/Change Label [Ordered collaborativness]
...
the result is a table of 
- ordered self contribution 
- ordered total N of works 
- ordered collaborativeness
Save them as vectors 
Save the reordered network    
Insert into Excel 
```
File [Collaborativness](https://github.com/Daria-Maltseva/Collaboration/blob/main/Collaborativness.xlsx) 
Векторы также сохранены в файлы, нужно сделать распределение по ним.     
`Ordered collaborativness`     
`Ordered author's total N of works`     
`Ordered self-contribution`     
