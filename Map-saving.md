
## Responsible Person(s)
-----
> Mark<br>
-----

## How do we save the map inside this module?
------
original .doc file: https://docs.google.com/document/d/13AGG8FmTJ0Luw_m7Jf484FBKUMH4slGhUZiaVNmHt88/edit?usp=sharing

The following research is about mapping on an embedded system like the Arduino due. An efficient map is important because of the lag of storage capacity on an embedded system. The main map will run on a server so it can be used by multiple autonomous robots. While this does not require optimal storage, the part of the map that is stored on the robot ( in a certain radius around the robot) does.

The basic map will only have 3 types of information. A position can be occupied, unoccupied or unknown. Additional data can be added in a future state of the mapping module and should be taken into account.

## Table of Contents
------
1. [What is the impact of storing additional environment data ](#What-is-the-impact-of-storing-additional-environment-data)
2. [What datatypes store the data most efficiently](#What-datatypes-store-the-data-most-efficiently)
3. [What format yield information most efficiently](#What-format-yield-information-most-efficiently)
    1. [Key value](#Key-value)
    1. [Octree](#Octree)
    1. [Grid with compression](#Grid-with-compression)
    1. [Map format testing](#Map-format-testing)
4. [Which filter or combination of filters is most suited to create accurate map data](#Which-filter-or-combination-of-filters-is-most-suited-to-create-accurate-map-data)
5. [Sources](#Sources)

### What is the impact of storing additional environment data?
------
When storing additional environment data, there are two types of data options. You can have extra options beside occupied, unoccupied and unknow, like the location of other robots. This way collisions between different robots in the swarm can be avoided. Or a route from point A to B through the map (a position on the route is automatic unoccupied). This types of information will increase the quantity of options.

The impact of additional environment data is larger when multiple types of information within each position is stored. Perhaps you want to store things like the terrain type or height besides if it is occupied.

### What datatypes store the data most efficiently?
------
For storing the data as efficiently as possible we need to take a look at the different data types. The size of each data type can depend on the platform so a integer can be represented as 2 bytes instead of 4 bytes [7]. We will focus on a 32 bit size, because where using the Arduino due which uses a 32 bit arm processor.

List with possible data types for storing map data [7].

| **Data type** | **32 bit size** | 64 bit size | **Sign** | **Range** |
| --- | --- | --- | --- | --- |
| Integer | 4 bytes | 4 bytes | signed | -2,147,483,648..2,147,483,647 |
| Integer | 2 bytes | 2 bytes | signed | -32,768..32,767 |
| Float | 4 bytes | 4 bytes | n/a | -3,4E38..3.4E38 |
| Boolean | 1 byte | 1 byte | n/a | 0..1 |
| Character | 1 byte | 1 byte | unsigned | 0 .. 255 |
| Double | 8 bytes | 8 bytes | n/a | -1.7E308..1.7E308 |
| Short | 2 bytes | 2 bytes | signed | -32,768..32,767 |
| Long | 4 bytes | 8 bytes | signed | -2,147,483,648..2,147,483,647 |

### What format yield information most efficiently?
------
There are multiple options for storing map data. In the next section will take a look at storing map data in a octree, grid with compression and key value.

#### Key value
( not researched yet/ research in progress, see trello cards)
https://trello.com/c/yDWYjrTg/59-research-how-to-implement-a-key-value-data-structure

#### Octree
( not researched yet/ research in progress, see trello cards)
https://trello.com/c/XgPnegHt/54-research-how-to-implement-a-octree-11

#### Grid with compression

A method to store the data as efficient as possible is compression. When compressing the data the 2d grid will be smaller and less memory heavy. In the following section two methods of compression will be explained. Both the SM & VLB method will be used for arrays [1].

#### The Supreme Minimum (SM)

In the SM method allocating memory will be normal,  only the data will be stored in chunks of 64-bits[1]. So multiple integers (data of cells in the grid) can be stored in a chunk of 64-bits. The size of each integer depends on the size of the maximum integer, according to this method an integer will take 10 bits at most [1]. In the mapping module only a few integers are required foreach state of a grid cell. This amount will start with only three options and will probably need no more than 10 options so we only need chunks of 4 bits long foreach cell. The maximum number will be 1111(15). A string of 64 bits can than hold a total of 16 numbers of 4 bits what can represent 16 cells. This string can then be stored in one cell. 

In the example below we take a 4 x 4 grid, where A the normal grid is and AA the compressed grid. In this example we are using 4 bits foreach number so the largest number is 15.

![.](https://github.com/MarkGasse/image/blob/master/1.PNG) 

![.](https://github.com/MarkGasse/image/blob/master/compressed.png)

#### Variable Length Blocks (VLB)

In the previous method smaller numbers won’t use all bits that are available for a number. The VLB method only uses the needed space and won’t waste a bit, which gives an opportunity to store more integers depending on the previous integers [1]. This brings the problem that the sizes of each integer can variable so some bits need to be used to store the length of each integer. So assuming the max integer will be 10 bits long, we need a max of 4 bits to store the length of a integer [1]. This way the bits required to store the same data in a array as the SM method  can be larger or smaller, this depends however on the size difference of each number.

In the example below we take a 4 x 4 grid, where B the normal grid is and BB the compressed grid. In this example where using  a maximum of 4 bits foreach number so the largest number is 15 and the bit size required for giving the length of each number is 3 bits long.

![.](https://github.com/MarkGasse/image/blob/master/2.PNG) 

The strings are read from right to left. First the length of the integer will be given and after that the integer is given.

![.](https://github.com/MarkGasse/image/blob/master/3.PNG) 

#### Compressing efficiency

The efficiency of compressing the 2d grid data depends on the what for data is stored. This can be calculated with the following formula:

e=(bits allocated-bit used)/(bits allocated)
*Bits allocated* is the total bits required for storage of data and *bit used* is the total bits required after storage. The efficiency in this formula is *e*, where the number 1 is most efficient and 0 is least efficient [1].

With the SM method the efficiency only depends on the max bit size, while the VLB method efficiency depends on the size of each integer.

SM formula [1]:

e=(64 ×rc-maxS ×rc)/64


The size of the grid/matrix (row x column) is *rc* and the size of the largest number is *maxS*.

VLB formula [1]:

e=(64 × rc - ∑_(i=1)^g▒〖(b_i+k)× f_i 〗  )/(64 x rc)
	
#### Conclusion compression

For mapping is the SM method the most efficient compression, because mapping does not require a wide range of numbers. Since where only using small numbers, (roughly the same bit length) the benefits of the VLB method are inapplicable. This is proofed when we fill in an example in the formulas of the two methods.

If we take a grid of 100 x 100 and the max integer length is 4 bits. The efficiency with the SM method:  
(64 ×10000-4 ×10000)/(64 ×10000)=0,9375 

The compression will make the 2d grid considerable smaller and each number will be 2, 3 or 4 bits long depending on the required data for the mapping module.

### Map format testing

In the following section we compare the different map types, by testing them with a random map.

( not researched yet/ research in progress, see trello cards)
https://trello.com/b/5MPe8mXO/mapping-2d

#### Grid(2D array)

#### Grid(2D array with compression)

#### Key value

#### Octree

#### Conclusion map format

### Which filter or combination of filters is most suited to create accurate map data?
--------
When creating map you are almost certain to get some noise from incoming data like sensors and current location. While making the map these errors become greater and the map becomes less accurate. To prevent as much noise as possible we’ll need to use a filter. In the table we will have a small summary of some filters [2][3][4][5][6]. 

| - | Kalman | EM | Occupancy grids |
| --- | --- | --- | --- |
| **representation** | Landmark location | obstacles mark| Occupancy grids |
| **uncertainty** | Posterior poses and map | Most likely map | Posterior map |
| **Sensor noise** | Gaussian |	any| any |
| **Map cycles** | yes| yes | - |

##### Future research
------
	* Map saving multiple robots
	* In depth noise filter research

## Sources
------
[1] Crysttian A. Paixão (2015, 23 February). Matrix compression methods. retrieved op 22 March 2019, from https://peerj.com/preprints/849/

[2] Thrun, S.(2002, February). Robot Mapping: A Survey. retrieved op 24 March 2019, van https://pdfs.semanticscholar.org/cbe0/46f24f31aace8b61b36e41392a93225029e0.pdf

[3] Gamini Dissanayake, M.W.M. , Newman, P., Clark, S., Durrant-Whyte, Hugh F., & Csorba, M.(2001, June). A Solution to the Simultaneous Localization and Map Building (SLAM) Problem. retrieved op 24 March 2019, from https://roboticsclub.org/redmine/projects/colony/repository/revisions/1635/raw/branches/scout/SLAM/IEEEXplore.pdf 

[4] A. Wan, E.(2000, February). The Unscented Kalman Filter For Nonlinear Estimation. retrieved op 24 March 2019, from https://www.researchgate.net/publication/3873439_The_Unscented_Kalman_Filter_for_Nonlinear_Estimation

[5] Thrun, S.(2003, September). Learning Occupancy Grid Maps with Forward Sensor Models. retrieved op 24 March 2019, from https://roboticsclub.org/redmine/projects/colonyscout/repository/revisions/master/raw/docs/Research/nps424A.pdf 

[6] Welch, G., & Bishop, G.(1995). An introduction to het Kalman Filter. retrieved op 24 March 2019, from http://byron.soe.ucsc.edu/projects/SeaSlug/Documents/Publications/Kalman%20Filtering/An%20Introduction%20to%20the%20Kalman%20Fiter2.pdf

[7] ARM MBED OS. (z.d.). C Data Types - Handbook | Mbed. Geraadpleegd op 2 april 2019, van https://os.mbed.com/handbook/C-Data-Types