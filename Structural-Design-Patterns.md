## Bridge 
<b> Short Description:</b>  
> <i> <u>Decouple an Abstraction from its implementation so the two can vary independently </u> </i>
<br/>
<div style="text-align:center;"> 
	In other words if we have interface that is  implemented in specific class  this means that the abstraction ( interface) and the current implementation ( the class) are coupled together  and if you make some changes in the interface you will need to do them in the current implementation; so we need abstraction between the implementation and the abstractor and the bridge DP Is actual this abstraction which is linking those two elements (abstraction and implementation) so they can change without affecting each other's work.
</div>


<b> When is used: </b>
<ul>
<li>Shapes</li>
<li>Drawing API </li>
<li>Object Persistence </li>

</ul>


## Adapter 

<b>Short Description: </b>
> <i> <u>Adapts the one interface to feature interfaces or classes and are also knower  as Wrappers </u> </i> 
<br/>
<b> Related  Patterns </b>
<ul>
<li><b>Repository </b> very common to the Adapter pattern</li>
<li> <b>Strategy</b>-if Adapter is passed by constructor to a class than that needs Strategy pattern</li>
<li><b>Facade</b>- Adapter and Facade are both wrappers however the Facade is attempting to simplify interfaces and often wraps more than one classes while Adapter is typically wraps a single Adaptee and is not concerned with interface simplifications;</li>
</ul>

## Composite 
<b> Short Description </b>
> <i><u>Compose objects to tree structures to represent part-whole hierarchies.</u> </i>
in other words it's tree-like structure that is storing in the same time leaf and other branches. 
Also with this pattern you can easely go trough each  tree leaf without a problem.


<b> Where to use</b>
<ul>
<li> Groups or collections - because with this pattern oyu can have group and single items in the same time </li>
<li>Trees</li>
<li>Distirbution</li>
</ul>
