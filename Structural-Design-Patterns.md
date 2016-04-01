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

## Decorator
<b> Short Description </b>
> <i> <u>use to extend or alter the functionality in real time</u></i>
in other words it's primary goal is to wrap objects and extend their functionalities without harming their structure

<b>It allows to:</b>
	1)  add functionality dynamically
	2) Alternative to Sub classing -  with Decorator you can add the changes in single object and other inherit it
	3) Flexible Design -> will provide flexible design that we allow us to extend  it support Open Close Principle;
	
<b>When to use:</b>	
	1) Legacy Systems - to add new functionality without worrying of using the existing spaghetti code;
	2) Add functionality to Control -  it is better to use decorator instead of inheritance of base class;
	3) Sealed Classes - decorate DP is helping to add functionallity to Sealed classes
	
<b>main part of Decorator DP </b>
<ul>
<li><b>Component</b> - it is base class for all component and base for the decorator, if we are speaking to animal classes    then this should be the animal base;</li>
<li><b>Concrete component</b>  - this is the object of current component implementation ;</li>
<li><b>Decorator</b>  - is base class for all concrete decorators  it's inheriting  from base component  so he can extend our concrete components, it'll store instance of component; </li>
<li> <b>Concrete Decorator</b>  - it's current  implementation of decorator</li>
</ul>
	 
<b>Consequences</b>
	1) Original Object is unaware of any decorations-
	2) There is no  one big feature-land  class with all the option in it
	3) Decorations can be composed together in  a mix and match fashion
	4) Can increase complexity of code 

##Facade
<b>Short Description </b>
> <i> <u>  A single class that represents an entire subsystem</u></i>
Façade is Dp that can provide single Interface from which we can access entire subsystem or api, 


<b>Structure</b>
<p> façade is separated between </p>
<ul>
<li><b>Caller</b> - façade that call the needed api methods;</li>
<li><b>API  methods </b>- methods that needs to be called;</li>
<li> </li>
</ul>	 
 
<b>Know Uses </b>
<ul>
<li><b>Data Access </b>-  wrap  the whole process instead of calling each methods;</li>
<li><b>File and IO </b> - there are many  options that are available when we are streaming however the major classes are wrappers which provide simplicity </li>
</ul>	 


##Flyweight 
<b>Short Description </b>
> <i> <u> this is pattern provides single object to multiple contexts</u></i>
 A flyweight is an object that minimizes memory use by sharing as much data as possible with other similar objects; it is a way to use objects in large numbers when a simple repeated representation would use an unacceptable amount of memory. Often some parts of the object state can be shared, and it is common practice to hold them in external data structures and pass them to the flyweight objects temporarily when they are used.

<b>Problems that solves:</b>
<ul>
<li>Reduce Storage costs for large number of objects</li>
<li>Share object to be used in multiple contexts simultaneuusly </li>
<li> Retain object oriented granualarity and flexability</li>
</ul>
 