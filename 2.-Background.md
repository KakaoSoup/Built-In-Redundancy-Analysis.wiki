# **[Spec]**

## **[Repair Rate]**

![image](https://github.com/KakaoSoup/Built-In-Redundancy-Analysis/assets/96875348/82b819d9-4476-4357-8bed-1f40f3f7c9da)

Repair rate and Normalized repair rate are defined in (1) and (2).
The repair rate is defined as the ratio of repaired memory to tested memory.
Normalized repair rate is defined as the ratio of repaired memory to repairable memory.
Normalized repair rate is useful for comparing repair rates between different BIRAs.
Also, if the normalized repair rate is 100%, the BIRA can be said to have an optimal repair rate.



## **[Hardware Overhead]**

Hardware overhead refers to the additional hardware required to implement BIRA in memory.
Minimizing this overhead is essential for creating a more cost-effective BIRA, so algorithms need to be developed to achieve this goal.



## **[Analysis Speed]**

Analysis speed refers to the speed of the process of finding a repair solution that can cover all faults through BIRA.
This is also an important factor because the faster it is, the faster memory repair can be completed.




***

# **[Faults]**

## **[Pivot Fault]**

A pivot fault is a fault that does not share a row address or column address with other pivot faults.
A pivot fault is stored as a pivot fault if the fault in the corresponding order does not share a row address or column address.
CAM receives the fault information from BIST and sequentially stores its information.
And the faults stored in the CAM must be covered by spares.



## **[Non-pivot Fault]**

A non-pivot fault is a fault that shares a row address or column address with the pivot fault stored in the Pivot CAM (PCAM) during the process of sequentially receiving memory fault information and storing it in the CAM.
In this case, it is stored as a fault dependent on the pivot fault, and the address is stored using a pointer and descriptor,
so information about the fault can be stored efficiently from a hardware overhead perspective.



## **[Must Repair Line]**

Must repair line indicates a line that must be repaired unconditionally with information on the relevant faults.
Depending on the spare structure, the rules for determining must repair line vary.
For example, if the number of extra column cells that can be allocated in one block is 2, and if the number of faults sharing a row is 3 or more, it is designated as a must-repair line.
The generally expressed expression is as following equation (3).

![image](https://github.com/KakaoSoup/Built-In-Redundancy-Analysis/assets/96875348/0f18f99c-152d-4564-b3cf-cb43b8be93cb)


***

# **[Spares]**

![image](https://github.com/KakaoSoup/Built-In-Redundancy-Analysis/assets/96875348/180e0ee0-f7dd-485d-801c-ef07271fe84f)

In the case of Cost-Efficient spare structures [2], spares can be classified from various perspectives.
Spares can be divided according to length, coverage area, and direction.

## **[Length]**

First, in the case of length, it is divided into single and double.
### [Single]
A single is a spare that can cover one memory bank per spare.
### [Double]
A double can cover two memory banks per spare.

## **[Coverage]**

Second, the scope of coverage can be divided into local, common, and global.

### [Local]
A local spare is a spare that can cover only one block per spare, and the blocks that can be covered are predetermined.
### [Common]
A common spare is a spare that can cover two adjacent memory blocks.
Therefore, local and common spares have the advantage of fast access speed because their physical location is close to the memory block.
And if you use a lot of common spares, the BIRA can repair problems more efficiently, so the repair rate increases.
### [Global]
In the case of a global spare, it is a spare that can cover all lines of memory.
However, the access speed is slow due to the physical distance from the memory block, but the repair rate increases because all locations can be accessed.

