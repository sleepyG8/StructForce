# StructForce
Today I am going to be going over my prefered method for discovering undocumented struct layouts. 

For anyone who has dealt with structs and walked them in either C or asm, you know the struct size is
very important when it comes to walking it and pulling data. Well what if you dont know the struct size?

a lot of times you can pull the first entry no problem, but what about walking each entry? You need to know
the struct typedef layout, which just tells C the size of the structure. In asm, you must manually define the
struct size.

After enough fighting with struct sizes, I discovered a good way to enumerate possible struct sizes using just 
a loop and some ASM.

# Getting Started

To begin, I wrote a custom format, and then followed up with some asm to walk the format. In the ASM I pass in rcx
as the buffer and rdx as the iteration number. 

My asm function is called bruteWalk and it recieves rcx, rdx and returns a known first entry.

```bash
    int num = 0;                      
    for (int i=0; i < 100; i++) {
    num = bruteWalk(allocated, i);            // returns offset of exec
    if (num && num < 5000) {
    printf("struct Size: %lu\n", i);
    printf("%u\n", num);
    }
    }
```

With allocated being the buffer to our structure to walk and passing in i as rdx, we can return each iteration of our struct 
until we get some data that makes sense. 

For example in this loop my struct size is 92. This loop returns the following, notice that entry 0 and 92 are good iterations.
Your job as the user is to filter out any bad results.

```bash
struct Size: 0                                                                                                        
1000
struct Size: 1
3959422979
struct Size: 4
1004
struct Size: 8
92
struct Size: 44
2583716974
struct Size: 45
2224685156
struct Size: 46
3867449856
struct Size: 47
2296808602
struct Size: 48
2424891012
struct Size: 49
3851454694
struct Size: 50
2330300552
struct Size: 51
2676680080
struct Size: 54
struct Size: 54
159
struct Size: 89
3959422976
struct Size: 92
1004
struct Size: 93
4026531843
struct Size: 96
1008
struct Size: 97
3087007747
```

Thats all for this one, remeber you can always brute force struct sizes if you dont know it in advance.
