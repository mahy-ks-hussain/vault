# CSharp and Dotnet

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

//set a bit to 1
return current | grant;

//set a bit to 0
return current & ~revoke;

//check if a bit is 0
return (current & check) == check;
```

Increment last item in a list:

```csharp
//^n is the same as length - n
_birdsPerDay[^1]++;
```

Check if a value is in a given range, without using and/or:

```csharp
return appointmentDate.Hour is >= 12 and < 18;  
```

Ternary operator:

```csharp
// variable = (condition) ? expressionTrue : expressionFalse;
return s_batteryLevel == 0 ? "Battery empty" : $"Battery at {s_batteryLevel}%";
```

Switch expression:

```csharp
return shirtNum switch  
{  
    1 => "goalie",  
    2 => "left back",  
    3 or 4 => "center back",  
    5 => "right back",  
    6 or 7 or 8 => "midfielder",  
    9 => "left wing",  
    10 => "striker",  
    11 => "right wing",  
    _ => throw new ArgumentOutOfRangeException(shirtNum.ToString())  
};
```

Explicitly handle arithmetic overflow and raise an exception:

```csharp
try  
{  
    checked  
    {  
        return (@base * multiplier).ToString();  
    }  
}  
catch (OverflowException)  
{  
    return "*** Too Big ***";  
}
```

Range operator:

```csharp
ReadOnlySpan<byte> reading = bytes[1..]; //range from 1 to end
```

```csharp
return str[(str.IndexOf(strStart) + strStart.Length)..str.IndexOf(strEnd)]; //start is inclusive, end is exclusive
```

Check if a word is an isogram (no repeating letters):

```csharp
var lowerLetters = word.ToLower().Where(char.IsLetter).ToList(); //make a list of letters in the word
return lowerLetters.Distinct().Count() == lowerLetters.Count; //if it's an isogram, there will only be one of each letter in the list
```

Get *n* of *Split* array:

```csharp
return logLine.Trim().Split('[', ']')[1].ToLower(); //also converts to lowercase char
```

Check if input is a pangram (contains a-z):

```csharp
var inputNorm = input.ToLower(); //normalize case
var inputStripped = new string(inputNorm.Where(char.IsLetter).ToArray()); //convert to list of letters
return "abcdefghijklmnopqrstuvwxyz".All(c => inputStripped.Contains(c)); //check if each letter is in a-z string
```

Using *ValueTuple* as a return type and as a parameter type:

```csharp
public static (bool IsNewYork, bool IsFake, string LocalNumber) Analyze(string phoneNumber)  
{  
    var numberSections = phoneNumber.Split('-');  
  
    return (  
        string.Equals(numberSections[0], "212", StringComparison.CurrentCulture), //IsNewYork
        string.Equals(numberSections[1], "555", StringComparison.CurrentCulture), //IsFake
        numberSections[2] //LocalNumber
    );  
}  
  
public static bool IsFake((bool IsNewYork, bool IsFake, string LocalNumber) phoneNumberInfo)  
{  
    return phoneNumberInfo.IsFake;  
}
```

Discarding a variable:

```csharp
for (var i = letters.Length - 1; i >= 0; i--)  
{  
    _ = reversed.Append(letters[i]);  
}
```

Generate a random float between 0.0 and 100.0

```csharp
return new Random().NextDouble() * 100.0;
```

Generate a number in a range (min is inclusive, max is exclusive):

```csharp
return new Random().Next(1, 19);
```

Tertiary statement: if the length is 0, make an array where all values are 1; otherwise, make an array that converts all the values to integers.

```csharp
var numOnlyGroups = numOnlyGroupsTemp.Length == 0
                ? Enumerable.Repeat(1, charOnlyGroups.Length).ToArray()
                : Array.ConvertAll(numOnlyGroupsTemp, int.Parse);
```

Replace characters in a string:

```csharp
foreach (var c in cleaned.Where(char.IsWhiteSpace))
{
    cleaned = cleaned.Replace(c, '_');
}
```

Omit certain characters from a string:

```csharp
var omissions = cleaned.ToCharArray();
omissions = Array.FindAll(
    omissions,
    c => (char.IsLetter(c) || Equals(c, '_')) && !char.IsBetween(c, 'α', 'ω'));
```

Converts a string from kebab case to camel case:

```csharp
string cleaned;
if (identifier.Contains('-'))
    {
        var parts = identifier.Split('-');
        parts[0] = parts[0].ToLower();
        for (var i = 1; i < parts.Length; i++)
        {
            parts[i] = parts[i].Length > 1
                    ? parts[i][.].ToUpper() + parts[i][1..]
                    : parts[i].ToUpper();
        }

        cleaned = string.Concat(parts);
    }
```
