# Flags

Flags lives in the sheepVM and are setted by the [compare instructioin](Instruction-Set.md#compare)

They are unique and every time the [compare instructioin](Instruction-Set.md#compare) gets called it overrides the old flags so when the [jump instructioin](Instruction-Set.md#jump) refers only to the most recent call of the [compare instructioin](Instruction-Set.md#compare)

## Flags Codess

The codes used to check the flags are:

| condition    | decimal | binary | sheepcode |
| ------------ | ------- | ------ | --------- |
| nothing      | 0       | 0      | #B        |
| equal        | 1       | 1      | #BE       |
| not equal    | 2       | 10     | #BEe      |
| grater then  | 3       | 11     | #BEE      |
| less equal   | 4       | 100    | #BEee     |
| grater equal | 5       | 101    | #BEeE     |
| less then    | 6       | 110    | #BEEe     |
