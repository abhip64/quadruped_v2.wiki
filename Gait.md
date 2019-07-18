Legged animals have the innate capability to adapt their locomotion patterns based on the terrain. 
Gait adopted for locomotion defines the sequence and timing for leg lifting, leg placing and body motion. Gait definition contains all the necessary information for constructing the locomotion sequence. The number of gait sequences a legged system with n legs can adopt is 2n!. The number of usable gaits out of this can be obtained by considering the physical constraints of the system. Legged systems can choose an appropriate gait based on the terrain and also to achieve optimum stability and speed. 

Major classifications of gaits are:
* Periodic and Non-Periodic
* Continuous and Discontinuous


We will go through each in greater detail.

### Periodic and Non-Periodic Gaits
Periodic gaits are those gaits in which timing and sequence associated with a particular action doesn't change across the different locomotion cycles. The same action always occurs at the same instant with respect to the start of a locomotion sequence. 
On the other hand non-periodic gaits do not have a predefined definition of the sequence or timing associated with leg motions. 
Each of these kinds of gaits have their advantages. Periodic gaits are suitable in case of known terrains with limited obstacles and hinderances. The gait execution can be carried out with relatively simple algorithms. 

Non-periodic gaits are more valuable in the case of unfamiliar environments. Following a standard periodic gait sequence under such a condition could jeopardise the stability of the system. Thus it is necessary to determine the foot placements and foot lifting sequence based on the information that the system has at hand at that particular instant. There are several criterions that can be used for determining foot holds and foot lifting sequence under such difficult environments. That will be covered later.
Animals use non-periodic gaits quite often to get around the environment. So it evident that any robotic system that has to be developed to traverse the environment should hold the capability to execute non-periodic gaits.

### Continuous and Discontinuous gaits  
Continuous gaits ensure that the body of the system always moves with a constant velocity. Wave gait is a great example for continuous gait. 
Discontinuous gaits moves the body intermittently. They are suitable for more unpredictable environments where it is necessary to analyse the outcome of each action before taking it. 

Another important kind of gait that is of relevance to us is crawl gait. It is a kind of discontinuous gait in which only one leg is in air at any instant of time. It is thus a statically stable gait. It is aimed at maximising stability of the system and is crucial for legged robots like quadruped where two legs cannot be simultaneously lifted together with ensuring static conditions.

**Majority of work done in this project pertains to periodic statically stable discontinuous gaits**