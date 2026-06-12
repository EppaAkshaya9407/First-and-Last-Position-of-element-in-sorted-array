# First-and-Last-Position-of-element-in-sorted-array
nums = list(map(int, input("Enter the numbers: ").split()))
target = int(input("Enter the target: "))
n = len(nums)
a = -1
b = -1
if target not in nums:
    print([a, b])
else:
    for i in range(n):
        if nums[i] == target:
            if a == -1:
                a = i
            b = i
    print([a, b])
