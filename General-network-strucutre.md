## Network reduction

Open _Ct'.net_
It is too big for blockmodeling, so we need to reduce it to appropriate size

We used ps-cores approach
* Number of neighbours: ps-cores - the criterion is the sum of the weights 
* make a cut in respect to ps-core
* look to the structure
We selected this approach:

`Network - Create Vector - Generalized core - Sum - All`
`Vector - Info - Look at the distribution of line weights - Choose how to cut (we selected 4) `
`Vector - Make partition - By intervals - Selected threshold (choose the threshold so that it the number of nodes will be manageable) `
`Operations - Network + Partition - Extract`

