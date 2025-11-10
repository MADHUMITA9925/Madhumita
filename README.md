def are_anagrams(str1,str2):
    str1=str1.replace("","").lower()
    str2=str2.replace("","").lower()
    return sorted(str1)==sorted(str2)
s1="listen"
s2="listen"
if are_anagrams(s1,s2):
    print(f'"{s1}"and"{s2}"are are_anagrams.')
else:
    print(f'"{s1}"and"{s2}"and not are_anagrams.')
