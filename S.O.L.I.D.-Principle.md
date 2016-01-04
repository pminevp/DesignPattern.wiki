## S.O.L.I.D Principle 
***
SOLID are five basic principles which are helping the developer to create good software architecture. 
  SOLID stands for:
* **S** for SRP (Single responsibility principle)
* **O** for OCP (Open closed principle)
* **L** for LSP (Liskov substitution principle)
* **I** for ISP (Interface segregation principle)
* **D** for DIP ( Dependency inversion principle)


<h4>**S** Single responsibility principle</h4>

we'll look at the following example with which we'll going to understand this principle much better , revise the following code block:



`class Customer
    {
        public void Add()
        {
            try
            {
                // logic magic happens
            }
            catch (Exception ex)
            {
                System.IO.File.WriteAllText(@"c:\Error.txt", ex.ToString());
            }
        }
    } 
`

At first glance there is nothing bad in this class everything is at his place, however if we take look deeper in the code we can see that the method `Add()`is doing two completely different tasks:
1. **add logic** - this is the main task for which this class is created;
2. **Logging to event handler** - this is the **overload** task which is not connected to the main purpous of this class.

so to refactor in proper way this class we should split those two task in two separate objects

**Handler Object** - will be used for error handling:
 `class ErrorHandler
            { 
          void Add(exception ex)
            { 
              System.IO.File.WriteAllText(@"c:\Error.txt", ex.ToString());
            }   
      }` 

**Data Base Add** - will add data to database 

`class Customer
    {
        public void Add()
        {
            try
            {
                // logic magic happens
            }
            catch (Exception ex)
            {
                ErrorHandler.Add(ex);
            }
        }
    } 
`

<h4>**O** Open closed principle </h4>

<div>
 The Open Closed principle is standing that all classes should be <b>closed</b> for modifying and open for <b>extensions</b>
</div>
<div>
for example let's have three type of customers <i>Gold Customer</i><i>Silver Customer</i><i>Regular Customer</i> 
which are having different discounts for our products, so let's see the <b>Anti-pattern </b>
</div>

    class customers
    {
      decimal Discount(int customerType,decimal price)
       {
         
        if(customerType==1){         
            return price -50;  
          }
        else{
           return price -20;  
           }

    }

<div> 
so as you can see  in the code above if we get new customer type for example bronze, we need to change the logic to the class and after deploying we need to test all customer types all over again.
However if we use this principle we are going to split the class to base and extensions, in this way if we get new customer type, we are not going to modify any existing code, we are only going to implement the new extension to the existing customer.
let's now see the <b> pattern</b>
</div>

    //base customer class
    class Customer{
    {
       decimal Discount(decimal price){
          return price;
        }    
    }


    //Bronze customer Extension
    class BronzeCustomer:Customer{
    {
       decimal Discount(decimal price){
          return price-50;
        }    
    }

    //Gold customer Extension
    class GoldCustomer:Customer{
     {
       decimal Discount(decimal price){
           return price-50;
         }    
    }


<h4>**L** Liskov substitution principle </h4>
<div>
 Liskov substitution principle is standing that each <b>child class</b>  should be easily replaced by parent's 

so for example if we extend the customer classes with dealer one, the dealershould be able to see the discount, but not be able to get discounted value. so let's see the anti-pattern.
</div>

     //Dealercustomer Extension
    class DealerCustomer:Customer{
     {
       decimal Discount(decimal price){
           throw new Exception("access denied");
         }    

       decimal GetDiscount(){
           return 20;
        }
    }

 <div> so to implement Liskov principle we will extract interfaces for  both functionality <i>IAddDiscount</i> and     <i>IGetDiscount</i> </div>

reference to the detailed article <a href="http://www.codeproject.com/Articles/703634/SOLID-architecture-principles-using-simple-Csharp"> Code Project