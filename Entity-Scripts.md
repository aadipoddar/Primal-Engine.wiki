![image](https://github.com/aadipoddar/Primal-Engine/assets/83405769/1f9bc076-f845-4681-a56b-4102757538f1)

A script is a brain of the entity.

![image](https://github.com/aadipoddar/Primal-Engine/assets/83405769/767ec781-2f61-4b77-a7c8-302933f3abc8)

Entity class is the base for entity script which is base for all other scripts.

If we add a script component we need 2 pieces of information -
* Entity (What Entity This Script belongs to)
* Creation function (That will create an instance of the script class and allocate memory)

Each script component will have a pointer to the game code script.

## Double - Indexed Arrays
![image](https://github.com/aadipoddar/Primal-Engine/assets/83405769/1464dcbb-f0b3-4b7c-af72-aad47b7f06e9)

If we use an array with holes like this than we would have to check for each slot whether it has a valid pointer to an instance of a script class.

### Problems
It works fine but has 2 disadvantages -
* Cache Misses
> The CPU reads a limited amount of memory each time it needs some data.
> EG- First 4 slots would be fetched by the CPU and only 2 of them contain useful information.
> Each time this occurs the CPU has to go to the main memory and fetch more data which is slow.

* Branch Mispredictions
> There does not have to be a regulatory in what slots contain valid pointers the CPU will often be unable to predict if this branch will be taken or not.
> If CPU predicts that this branch will be taken then update function is called and the CPU is running it in the pipeline and then it turns our that it was not a good prediction then all that work need to be thrown away.

### Solution
![image](https://github.com/aadipoddar/Primal-Engine/assets/83405769/22218d84-c6ab-4d0a-8794-c72a3c134aae)

We have a script array that is separate from this array of holes. Scripts are Game Code and not components. The Script array is a tight array as it does not have any empty slots.

We keep track of things by using the previous array as an ID mapping to the array of script pointers.
The Script IDs are indices into these ID mapping. For the ID mapping we will use generational IDs that we use for Game Entities as well.

***

### Tight Packing
We ensure that there are no empty spaces in the array by swapping the script pointer which we want to delete with the last one in the array. Then we delete the last script and update the indices.

### EG -
![image](https://github.com/aadipoddar/Primal-Engine/assets/83405769/26ef7092-ae27-42c0-bb5d-1768ad3778ab)

Suppose we want to Delete the Triangle script.
If we would remove this in here then there would be an empty spot in here which we don't want.

![image](https://github.com/aadipoddar/Primal-Engine/assets/83405769/26e1551d-679d-42c6-926c-deb5474959ad)

* We swap the triangle script pointer with the last one.
* We delete the triangle script.
* We update the indices.

We are left with a tightly packed array of script pointers and an ID mapping that tells us for what script ID what script pointer should be used.
We have ID mapping and Script IDs that why we call it double indexing.