DT format is a flatten version of the standard javascript object(ST). Values in DT are always a primitives. Keys represent place of that primitives. Keys looks like a folder path ('root/sub_object/property').



## Why DT is not using dot notation instead?
There are two simple reasons:
- Dot notation in javascript represent objects,sub-objects, and properties. Using same approach for showing the keys could bring some cognitive problems: Is it an object or it's just the key? Clear separation can improve readability;
- Source of inspiration for DT format is exactly folder-file structure and everyone know how to use it;



## Creation of DT objects
DT object looks like standard flat javascript object. Object with keys and values. Differences are coming with object nestling. Expample:
```js
// Standard JS object
let movie = {
                name : 'The LEGO Batman'
              , details : {
                            director : 'Chris McKay'
                          , stars : [
                                       Will Arnett
                                     , Michael Cera
                                     , Rosario Dawson
                                   ] 
            }}

// DT format for this

```


## Benefits
 - Creation of deep nested objects by using just strings;
 - Search in all object structure by using strings or regular expressions;
 - Fast object clone and serialization operations;
 - Flatten object works great with key/value stores like Redis;