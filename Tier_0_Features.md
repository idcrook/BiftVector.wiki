## Initializers

```swift
 BiftVector(size: 0)                                    
 BiftVector(bitlist: [1,0,1,0,0,1,0,1,0,0,1,0,1,0,0,1]) 
 BiftVector(bitstring: "1010010100101001" )             
 BiftVector(intVal: 8675309)                            
 BiftVector(intVal: 8675309, size: 24)                  
 BiftVector(textString: "hello")                        
 BiftVector(hexString: "decafBAD")                      
 bv2 = b1.copy()                                        
```

## Display

```swift
print(bv)                                      
let d = bv.description                         
led dd = bv.debugDescription                   
let i = Int(bv)  // may return an array of Ints
```

## Accessing and setting bits / slices

```swift
let bit_1_or_0 = bv[M]                 
//let sliceBv = bv[M:N]                  
for bit in biftvec { print ("\(bit)") }
let bvSlice = biftvec[2..<32]
print ("Size of bvSlice = \(bvSlice.length)")
```