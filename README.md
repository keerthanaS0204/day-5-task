Question-Online Shopping Payment System/n
Concepts: Inheritance + Abstraction + Polymorphism
Create an abstract class Payment with:
   Abstract method process_payemnt(amount).
   Concrete method display_message() that prints "Payment Processing Started".
  Create three child classes:
   1.UPI
       -Apply a 2% transaction charge
   2.CreditCard
       -Apply a 5% transaction charge
   3.NetBanking
       -No transaction charge

  Requirements:
  1.Each child class must implement process_payment().
  2.Create objects for all payments methods.
  3.Call the same method using different objects.
  4.Display the final payment amount.
