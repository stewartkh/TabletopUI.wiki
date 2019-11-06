The Catalog holds all the words which will be used in random generators. It is organized as an XML file, like this:

```
<Catalog>  
    /<Entry/>  
        /<name/>shortsword/<//name/>  
        /<tag/>noun/<//tag/>  
        /<tag/>weapon/<//tag/>  
        /<tag/>canBeMetal/<//tag/>  
    /<//Entry/>  
/<//Catalog/>
```

Each Entry is a word for the generators. Words will be selected based on their tags.
A list of the current tags will be kept on this page:

noun  
adjective  
weapon  
material  
canBeMetal  