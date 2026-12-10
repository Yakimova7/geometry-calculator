1: kth_smallest(lst, k)
kth_smallest([3, 1, 2], 1) == 1
kth_smallest([3, 1, 2], 3) == 3
kth_smallest([1, 1, 2], 2) == 1
kth_smallest([1], 0) вызывает ValueError
kth_smallest([1], 2) вызывает ValueError
исходный список не изменяется

2: caesar_cipher(text, shift)
Шифрует только латинские буквы, регистр сохраняется.
caesar_cipher("abc", 1) == "bcd"
caesar_cipher("xyz", 1) == "yza"
caesar_cipher("ABC", 1) == "BCD"
caesar_cipher("a b!", 1) == "b c!"
caesar_cipher("abc", 26) == "abc"
caesar_cipher("abc", -1) == "zab"