bandwidth=1000

print("server resoure allocator")
print(f"total available bandwidth: {bandwidth} Mbps")
try:
  user_input=int(input("enter number of conneted users: "))
  share=bandwidth/user_input
  print(f"share of per user is {share:.1f} Mbps")

except ZeroDivisionError:
  print("value must be greater than zero")

except ValueError:
  print("pls enter only number")
