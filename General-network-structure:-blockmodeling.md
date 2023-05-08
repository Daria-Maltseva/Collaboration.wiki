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
Get the dendrogram - look at the amount of subgroups, and have chosen 5 clusters. 
```
* Hierarchy: close clusters (close all clusters smaller than 25)   
* Hierarchy - Make partition 
* File - Network - Export as Matrics - Using Partition + Permutation 
```

[matrix_ps_more-more_black_line.pdf](https://github.com/Daria-Maltseva/Collaboration/files/11419314/matrix_ps_more-more_black_line.pdf)
[dendra_ps.pdf](https://github.com/Daria-Maltseva/Collaboration/files/11419321/dendra_ps.pdf)
[matrix_ps_more-more_black.pdf](https://github.com/Daria-Maltseva/Collaboration/files/11419327/matrix_ps_more-more_black.pdf)
![matrix_general3](https://user-images.githubusercontent.com/47077350/236775205-f1a09e49-091d-4061-ad53-ea77630c156e.png)

[matrix_ps.pdf](https://github.com/Daria-Maltseva/Collaboration/files/11419325/matrix_ps.pdf)
