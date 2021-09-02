# Function Defaults
> This page is separate from the main **XBS Language** page as it will go into more detail than necessary on that page.
Default parameters for functions are simple to make, and allow the code to set parameters that weren't sent into a function. Usage below:
```
func <Name>(<...Parameters>){<Code>}<Object>
```
It's fine if the usage above didn't make sense/wasn't clear enough. Here is an easy to understand example that should point you in the right direction.
```
func sqrt(Number,Power){ #Create a function with the Number & "Power" parameters.
    send Number^(1/Power) #Return the Number to the power of 1/Power (Essentially Sqrt)
} {
    Power=2; #Create a default parameter for Power and make it 2. If Power isn't set, it will be defaulted to this value.
};
log(sqrt(4));
```
***
### Typed XBS
> This is a feature that is **only** available in `Typed XBS`. To use this feature, please make sure you're using Typed XBS.
    In Typed XBS, function defaults are different from the regular XBS. They are also much better in my opinion, because it doesn't require another object at the end of a function.
```
func <Name>(<...Parameters>){<Code>}
```
Example:
```
func Add(a=1,b=2){
    send a+b;
}

log(Add(1));
```