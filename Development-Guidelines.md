# Controlling structures

Every controlling structure should have the following form
```
structure()
{
   ...
}

```

# Instructions

Every instruction should contain a general description of the function and parameters if needed.
```
//General description
if()
{
   ...
}

```

# Line Length
If a function call exceeds the maximum line length, for example:
```
int sum = Math.sum(param1, param2, param3, param4, param5, param6, ...);
```
you should add some linebreaks to make it look like the following:
```
int sum = Math.sum(
    param1,
    param2,
    param3,
    param4,
    param5,
    param6,
    ...
);
```