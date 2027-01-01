nums =[5, 9, 3, 9, 7]
highest = nums[0]

for num in nums:
    if num > highest:
        highest = num

print("Largest: ",highest)
print("Index: ",nums.index(highest))
