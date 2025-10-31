# Add-digits
class Solution(object):     def addDigits(self, num):         # Keep adding digits until a single-digit number remains         while num >= 10:             total = 0             for digit in str(num):                 total += int(digit)             num = total         return num         
