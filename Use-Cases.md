> 为防编码问题，同时照顾对相关内容了解较浅的外国友人（这对我们来说应该大概或许是深入到血液中的 &doge ），除注释外，代码使用了全英语。考虑到用例也会涉及到很多类名和实际概念重名，中文反而更难说清，因此用例以全英文给出（就是懒不想写第二份）。若有难懂之处可以联系添加中文用例。

All the codes could be found in the solution directory `UseCases`.

# Use Cases

## `using`s

```csharp
using System.Diagnostics;
using System.Text.Json;
using YiJingFramework.PrimitiveTypes;
using YiJingFramework.PrimitiveTypes.GuaWithFixedCount;
using YiJingFramework.PrimitiveTypes.GuaWithFixedCount.Extensions;
```

## all types

```csharp
_ = new[] {
    typeof(GuaEmpty),
    typeof(GuaWith1Line),
    typeof(GuaWith2Lines),
    typeof(GuaTrigram),
    typeof(GuaWith4Lines),
    typeof(GuaWith5Lines),
    typeof(GuaHexagram),
    typeof(GuaWith7Lines),
    typeof(GuaWith8Lines),
    typeof(GuaWith9Lines)
};
```

## just use them like using Guas

```csharp
// create
_ = new GuaWith9Lines(
    Yinyang.Yin, Yinyang.Yin, Yinyang.Yang,
    Yinyang.Yin, Yinyang.Yang, Yinyang.Yin,
    Yinyang.Yang, Yinyang.Yin, Yinyang.Yin);

var trigram = new GuaTrigram(Yinyang.Yin, Yinyang.Yang, Yinyang.Yang);

// json (de)serializable
var serialized = JsonSerializer.Serialize(trigram);
var deserialized = JsonSerializer.Deserialize<GuaTrigram>(serialized);
Debug.Assert(trigram == deserialized);

// use as lists of lines
Debug.Assert(trigram.Count == 3);
Debug.Assert(trigram[0] == Yinyang.Yin);

// convert to strings and parse back
Console.WriteLine(GuaTrigram.Parse("101"));
// Output: 101

// Differences between GuaWithXxxLines and Gua:
// 1. GuaWithXxxLines does not provides ToBytes and FromBytes methods
// 2. If obj is an instance of Gua, GuaWithXxxLines.Equals((object)obj) will always return false 
//    * (It could return true when obj is GuaWithXxxLines)
//    * (Gua and GuaWithXxxLines should be regarded as completely unrelated types.)
```

## could be converted to Guas and back

```csharp
var gua = trigram.AsGua();
var c = gua.As<GuaTrigram>();
Debug.Assert(trigram == c);
```