
## Exercism Examples

Split words using multiple separators without empty entries:
```csharp
var words = phrase.Split(new[] { ' ', '-' }, StringSplitOptions.RemoveEmptyEntries);
```

Return strings that are anagrams given a list:
```csharp
return (
            from s in potentialMatches
            let str = s.ToUpper()
            where
                !str.Equals(_baseWord)
                && str.Length == _baseWord.Length
                && _baseWord.OrderBy(c => c).SequenceEqual(str.OrderBy(c => c))
            select s
        ).ToArray();     
```

Bitwise operations:
```csharp
enum Permission : byte
{
    None = 0b_0000_0000,
    Read = 0b_0000_0001,
    Write = 0b_0000_0010,
    Delete = 0b_0000_0100,
    All = Read | Write | Delete
}

#set a bit to 1
return current | grant;

#set a bit to 0
return current & ~revoke;

# check if a bit is 0
return (current & check) == check;
```

Increment last item in a list:
```csharp
# ^n is the same as length - n
_birdsPerDay[^1]++;
```