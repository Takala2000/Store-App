class coffeeApp:

  def _init_(self):
    
    self.menu = {"Espreso": 2.00,"Latte": 3.50, "Cappuccino": 4.00}
        
    self.sale = 0
        
    self.last_orde = None
        
    def show_menu(self):
          print("\n--- Coffee Menu ---")  
          for coffee,price in self.menu.items():
              print(f"{coffee}:R{price}")
              
              def take_order(self):
                  self.show_menu()
                  choice = input("\n Enter coffee name: ")
                  if choice in self.menu:
                      
                      price = self.menu[choice]
                      print(f"{choice} served! ")
                      self.sale += price
                      self.last_order = (choice,price)
                      
                  else:
                      
                      print("X coffee not availabe! ")
                      
                      def print_receipt(self):
                      
                        if not self.last_order:
                          
                          print("\n No order found to print receipt!")
                          return
                          
                          coffee,price = self.last_order
                          print("\n------RECEIPT----")
                          print(f"Items: {coffee}")
                          print(f"price: R{price}")
                          print("----------------")
                          print("Thank you for your purchase! ")
                          
                          def view_sales(self):
                              print(f"\n Total sales: R {self.sales}")
                              
                              def run(self):
                                  while True:
                                      print("\n= = = Coffee App Menu = = =")
                                      
                                      
                                      print ("1. Show Menu")
                                      print("2.oder coffee ")
                                      print("3. print receipt")
                                      print("4.view sales ")
                                      print("5. Exit")
                                      
                                      option = input ("choose option: ")
                                      if option == "1":
                                          self.show_menu()
                                      elif option == "2" :
                                              self.take_order()
                                          
                                      elif option == "3" :
                                          self.print_receipt()
                                          
                                      elif option == "4" :
                                              self.view_sale()
                                              
                                      elif option == "5" :
                                                  print("Goodbye! ")
                                                  
                                                  break
                                                  
                                                  
                                      else:
                                                  
                                                  print("Invalid choice!")
                                                  
                                                  
app = coffeeApp()
 #app.run()
                                                  
                                                  
                          
