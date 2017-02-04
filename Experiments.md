In this part, we describe 

## Benchmark

## Setup

## Results

### For k2

### For k1 and k3

```
for keyspace = 4,5,7; do
  for rwRatio = 0.5, 1, 4, 9; do
    begin figure
      x axis: issueDelay
      y axis: otherDelay
      values: for (k1,k2,k3) = (1,0,0), (2,0,0), (2,0,1); do
        three lines for bv, fv, and sv, respectively 
    end figure
```