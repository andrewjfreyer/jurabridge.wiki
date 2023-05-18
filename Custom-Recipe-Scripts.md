### Double Ristretto Custom Recipe

```
Topic:    jurabridge/command
Payload:    
          [
            ["msg", " MORNING!"],
            ["delay", 1000],
            ["msg", "  STEP 1"],
            ["delay", 2000],
            ["wait ready"],
            ["press espresso"],
            ["wait pump"],
            ["wait water", 30],
            ["interrupt"],
            ["msg", "  STEP 2"],
            ["delay", 2000],
            ["wait ready"],
            ["press espresso"],
            ["wait pump"],
            ["wait water", 30],
            ["interrupt"],
            ["msg", "    :)"],
            ["delay", 5000]
          ]

```

### Double Ristretto with Cup Pre-warming 

```
Topic:    jurabridge/command
Payload:    
          [
            ["msg", " MORNING!"],
            ["wait ready"],
            ["delay", 1000],
            ["msg", " PRE-WARM "],
            ["delay", 1000],
            ["press water"],
            ["delay", 4000],
            ["wait pump"],
            ["wait water", 100],
            ["msg", "   WAIT"],
            ["interrupt"],
            ["wait ready"],
            ["delay", 4000],
            ["msg", " EMPTY CUP"],
            ["delay", 3000],
            ["msg", " EMPTY 5"],
            ["delay", 1000],
            ["msg", " EMPTY 4"],
            ["delay", 1000],
            ["msg", " EMPTY 3"],
            ["delay", 1000],
            ["msg", " EMPTY 2"],
            ["delay", 1000],
            ["msg", " EMPTY 1"],
            ["delay", 3000],
            ["msg", " STEP 1/2"],
            ["delay", 3000],
            ["wait ready"],
            ["press espresso"],
            ["wait pump"],
            ["wait water", 30],
            ["interrupt"],
            ["msg", " STEP 2/2"],
            ["delay", 2000],
            ["wait ready"],
            ["press espresso"],
            ["wait pump"],
            ["wait water", 30],
            ["interrupt"],
            ["msg", "    :)"],
            ["delay", 5000]
          ]

```

### Cup Pre-Warming 

```
Topic:    jurabridge/command
Payload:    
          [
            ["msg", " MORNING!"],
            ["wait ready"],
            ["delay", 1000],
            ["msg", " PRE-WARM "],
            ["delay", 1000],
            ["press water"],
            ["delay", 4000],
            ["wait pump"],
            ["wait water", 100],
            ["msg", "   WAIT"],
            ["interrupt"],
            ["wait ready"],
            ["delay", 4000],
            ["msg", " EMPTY CUP"],
            ["delay", 5000]
          ]
```


### Short Cappuccino

```
Topic:    jurabridge/command
Payload:    
          [
            ["delay", 1000],
            ["msg", " STEP 1/3"],
            ["delay", 2000],
            ["wait ready"],
            ["press milk"],
            ["wait pump"],
            ["wait foam", 60, 0.23],
            ["interrupt"],
            ["wait ready"],
            ["msg", " STEP 2/3"],
            ["delay", 2000],
            ["wait ready"],
            ["press espresso"],
            ["wait pump"],
            ["wait water", 30],
            ["interrupt"],
            ["msg"," STEP 3/3"],
            ["delay", 2000],
            ["wait ready"],
            ["press espresso"],
            ["wait pump"],
            ["wait water", 30],
            ["interrupt"],
            ["msg", "    :)"],
            ["delay", 5000]
          ]

```


### Short Americano 

```
Topic:    jurabridge/command
Payload:    
          [
            ["delay", 1000],
            ["msg", " STEP 1/3"],
            ["delay", 2000],
            ["wait ready"],
            ["press water"],
            ["wait pump"],
            ["wait water", 60],
            ["interrupt"],
            ["wait ready"],
            ["msg", " STEP 2/3"],
            ["delay", 2000],
            ["wait ready"],
            ["press espresso"],
            ["wait pump"],
            ["wait water", 30],
            ["interrupt"],
            ["msg"," STEP 3/3"],
            ["delay", 2000],
            ["wait ready"],
            ["press espresso"],
            ["wait pump"],
            ["wait water", 30],
            ["interrupt"],
            ["msg", "    :)"],
            ["delay", 5000]
          ]

```