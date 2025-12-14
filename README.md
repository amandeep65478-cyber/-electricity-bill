# -electricity-bill
units =int(input('enter your number of units which is consumed'))
if (units<= 50):
     amount = units *2.60
     supercharge = 25
     
     
elif(units<=100):
  amount = units *3.25
  supercharge = 35
    
elif(units<=200):
  amount = units *5.26
  supercharge = 45
  
else:
  amount = units*8.25
  supercharge = 75
  
total = amount + supercharge
print('electricity bill =',total)
