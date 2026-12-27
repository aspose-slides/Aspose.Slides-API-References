---
title: JsonObject
second_title: Aspose.Slides for C++ API Reference
description: JsonObject class
type: docs
weight: 40
url: /system.text.json.nodes/jsonobject/
---
## JsonObject class




```cpp
class JsonObject : public System::Text::Json::Nodes::JsonNode,
                   public System::Collections::Generic::IDictionary<String, System::SharedPtr<JsonNode>>,
                   public System::Collections::Generic::IList<Collections::Generic::KeyValuePair<String, System::SharedPtr<JsonNode>>>
```

## Methods

| Method | Description |
| --- | --- |
| virtual void [_add_range](../../system.collections.generic/ilist/_add_range/)(std::initializer_list\<T\>) | Adds a range of elements to the collection. |
| void [Add](./add/)(const [String](../../system/string/)&, const [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>&) override |  |
| void [Add](./add/)(const [Collections::Generic::KeyValuePair](../../system.collections.generic/keyvaluepair/)\<[String](../../system/string/), [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>\>&) override |  |
| virtual void [Add](../../system.collections.generic/idictionary/add/)(const TKey&, const TValue&) | Adds key-value pair into container. |
| virtual void [Add](../../system.collections.generic/icollection/add/)(const T&) | Adds element into collection. |
| virtual void [Add](../../system.collections.generic/icollection/add/)(const T&) | Adds element into collection. |
| [System::SharedPtr](../../system/sharedptr/)\<[JsonArray](../jsonarray/)\> [AsArray](../jsonnode/asarray/)() |  |
| [System::SharedPtr](../../system/sharedptr/)\<[JsonObject](./)\> [AsObject](../jsonnode/asobject/)() |  |
| [System::SharedPtr](../../system/sharedptr/)\<[JsonValueBase](../jsonvaluebase/)\> [AsValue](../jsonnode/asvalue/)() |  |
| [iterator](../../system.collections.generic/ienumerable/iterator/) [begin](../../system.collections.generic/ienumerable/begin/)() | Gets iterator pointing to the first element (if any) of the collection. This iterator can't be used to change a referenced object because [GetEnumerator()](../../system.collections.generic/ienumerable/getenumerator/) returns a copy-object of T. |
| [const_iterator](../../system.collections.generic/ienumerable/const_iterator/) [begin](../../system.collections.generic/ienumerable/begin/)() const | Gets iterator pointing to the first element (if any) of the const-qualified instance of the collection. |
| [iterator](../../system.collections.generic/ienumerable/iterator/) [begin](../../system.collections.generic/ienumerable/begin/)() | Gets iterator pointing to the first element (if any) of the collection. This iterator can't be used to change a referenced object because [GetEnumerator()](../../system.collections.generic/ienumerable/getenumerator/) returns a copy-object of T. |
| [const_iterator](../../system.collections.generic/ienumerable/const_iterator/) [begin](../../system.collections.generic/ienumerable/begin/)() const | Gets iterator pointing to the first element (if any) of the const-qualified instance of the collection. |
| [const_iterator](../../system.collections.generic/ienumerable/const_iterator/) [cbegin](../../system.collections.generic/ienumerable/cbegin/)() const | Gets iterator pointing to the first const-qualified element (if any) of the collection. |
| [const_iterator](../../system.collections.generic/ienumerable/const_iterator/) [cbegin](../../system.collections.generic/ienumerable/cbegin/)() const | Gets iterator pointing to the first const-qualified element (if any) of the collection. |
| [const_iterator](../../system.collections.generic/ienumerable/const_iterator/) [cend](../../system.collections.generic/ienumerable/cend/)() const | Gets iterator pointing right after the last const-qualified element (if any) of the collection. |
| [const_iterator](../../system.collections.generic/ienumerable/const_iterator/) [cend](../../system.collections.generic/ienumerable/cend/)() const | Gets iterator pointing right after the last const-qualified element (if any) of the collection. |
| void [Clear](./clear/)() override | Deletes all elements from collection. |
| virtual **bool** [Contains](../../system.collections.generic/icollection/contains/)(const T&) const | Checks if element is present in collection. |
| virtual **bool** [Contains](../../system.collections.generic/icollection/contains/)(const T&) const | Checks if element is present in collection. |
| **bool** [ContainsKey](./containskey/)(const [String](../../system/string/)&) const override | Checks if container contains key. |
| void [CopyTo](../../system.collections.generic/idictionary/copyto/)([ArrayPtr](../../system/arrayptr/)\<[KeyValuePair](../../system.collections.generic/keyvaluepair/)\<TKey, TValue\>\>, int) override | Copies dictionary contents into existing array elements. |
| virtual void [CopyTo](../../system.collections.generic/icollection/copyto/)([System::ArrayPtr](../../system/arrayptr/)\<T\>, int) | Copies all collection elements to existing array elements. |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonObject](./)\> [Create](./create/)([JsonElement](../../system.text.json/jsonelement/), [Nullable](../../system/nullable/)\<[JsonNodeOptions](../jsonnodeoptions/)\>) |  |
| [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [DeepClone](../jsonnode/deepclone/)() |  |
| static **bool** [DeepEquals](../jsonnode/deepequals/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>, [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| [iterator](../../system.collections.generic/ienumerable/iterator/) [end](../../system.collections.generic/ienumerable/end/)() | Gets iterator pointing right after the last element (if any) of the collection. This iterator can't be used to change a referenced object because [GetEnumerator()](../../system.collections.generic/ienumerable/getenumerator/) returns a copy-object of T. |
| [const_iterator](../../system.collections.generic/ienumerable/const_iterator/) [end](../../system.collections.generic/ienumerable/end/)() const | Gets iterator pointing right after the last element (if any) of the const-qualified instance of the collection. |
| [iterator](../../system.collections.generic/ienumerable/iterator/) [end](../../system.collections.generic/ienumerable/end/)() | Gets iterator pointing right after the last element (if any) of the collection. This iterator can't be used to change a referenced object because [GetEnumerator()](../../system.collections.generic/ienumerable/getenumerator/) returns a copy-object of T. |
| [const_iterator](../../system.collections.generic/ienumerable/const_iterator/) [end](../../system.collections.generic/ienumerable/end/)() const | Gets iterator pointing right after the last element (if any) of the const-qualified instance of the collection. |
| virtual **bool** [Equals](../../system/object/equals/)([ptr](../../system/object/ptr/)) | Compares objects using C# [Object.Equals](../../system/object/equals/) semantics. |
| static std::enable_if\<[IsSmartPtr](../../system/issmartptr/)\<T1\>::value&&[IsSmartPtr](../../system/issmartptr/)\<T2\>::value, **bool**\>::type [Equals](../../system/object/equals/)(T1 const&, T2 const&) | Compares reference type objects in C# style. |
| static std::enable_if\<\![IsSmartPtr](../../system/issmartptr/)\<T1\>::value&&\![IsSmartPtr](../../system/issmartptr/)\<T2\>::value, **bool**\>::type [Equals](../../system/object/equals/)(T1 const&, T2 const&) | Compares value type objects in C# style. |
| static **bool** [Equals](../../system/object/equals/)(**float** const&, **float** const&) | Emulates C#-style floating point comparison where two NaNs are considered equal even though according to IEC 60559:1989 NaN is not equal to any value, including NaN. |
| static **bool** [Equals](../../system/object/equals/)(**double** const&, **double** const&) | Emulates C#-style floating point comparison where two NaNs are considered equal even though according to IEC 60559:1989 NaN is not equal to any value, including NaN. |
| virtual **bool** [FastCast](../../system/object/fastcast/)(const Details::FastRttiBase&, void \*\*) const | For internal purposes only. |
| **int32_t** [get_Count](./get_count/)() const override | Gets number of elements in collection. |
| **bool** [get_IsFixedSize](../../system.collections.generic/idictionary/get_isfixedsize/)() const | Checks if collection size is fixed. |
| **bool** [get_IsFixedSize](../../system.collections.generic/ilist/get_isfixedsize/)() | Checks whether the collection is of fixed size. |
| **bool** [get_IsSynchronized](../../system.collections.generic/idictionary/get_issynchronized/)() const | Checks if container is thread-safe. |
| [Nullable](../../system/nullable/)\<[JsonNodeOptions](../jsonnodeoptions/)\> [get_Options](../jsonnode/get_options/)() |  |
| [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [get_Parent](../jsonnode/get_parent/)() |  |
| [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [get_Root](../jsonnode/get_root/)() |  |
| [SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\> [get_SyncRoot](../../system.collections.generic/icollection/get_syncroot/)() const | Gets the object the collection is being synchronized through. |
| [SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\> [get_SyncRoot](../../system.collections.generic/icollection/get_syncroot/)() const | Gets the object the collection is being synchronized through. |
| [Collections::Generic::KeyValuePair](../../system.collections.generic/keyvaluepair/)\<[String](../../system/string/), [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>\> [GetAt](./getat/)(**int32_t**) |  |
| Detail::SmartPtrCounter \* [GetCounter](../../system/object/getcounter/)() | Gets reference counter data structure associated with the object. |
| **int32_t** [GetElementIndex](../jsonnode/getelementindex/)() |  |
| [System::SharedPtr](../../system/sharedptr/)\<[Collections::Generic::IEnumerator](../../system.collections.generic/ienumerator/)\<[Collections::Generic::KeyValuePair](../../system.collections.generic/keyvaluepair/)\<[String](../../system/string/), [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>\>\>\> [GetEnumerator](./getenumerator/)() override | Gets enumerator. |
| virtual **int32_t** [GetHashCode](../../system/object/gethashcode/)() const | Analog of C# [Object.GetHashCode()](../../system/object/gethashcode/) method. Enables hashing of custom objects. |
| [String](../../system/string/) [GetPath](../jsonnode/getpath/)() |  |
| [String](../../system/string/) [GetPropertyName](../jsonnode/getpropertyname/)() |  |
| virtual const [TypeInfo](../../system/typeinfo/)& [GetType](../../system/object/gettype/)() const | Gets actual type of object. Analog of C# [System.Object.GetType()](../../system/object/gettype/) call. |
| T [GetValue](../jsonnode/getvalue/)() |  |
| [JsonValueKind](../../system.text.json/jsonvaluekind/) [GetValueKind](../jsonnode/getvaluekind/)() |  |
| virtual TValue [GetValueOrDefault](../../system.collections.generic/idictionary/getvalueordefault/)(const TKey&) const | Returns value if found; or **Value()** otherwise. |
| virtual TValue [GetValueOrDefault](../../system.collections.generic/idictionary/getvalueordefault/)(const TKey&, const TValue&) const | Returns value if found; or **defaultValue** otherwise. |
| virtual TValue [GetValueOrNull](../../system.collections.generic/idictionary/getvalueornull/)(const TKey&) const | Returns value if found; or **null** otherwise, make sense only for reference types. |
|  [ICollection](../../system.collections.generic/icollection/icollection/)() | Default constructor. |
|  [ICollection](../../system.collections.generic/icollection/icollection/)(const [ICollection](../../system.collections.generic/icollection/)&) | Copy constructor. |
|  [ICollection](../../system.collections.generic/icollection/icollection/)([ICollection](../../system.collections.generic/icollection/)&&) | Move constructor. |
|  [ICollection](../../system.collections.generic/icollection/icollection/)() | Default constructor. |
|  [ICollection](../../system.collections.generic/icollection/icollection/)(const [ICollection](../../system.collections.generic/icollection/)&) | Copy constructor. |
|  [ICollection](../../system.collections.generic/icollection/icollection/)([ICollection](../../system.collections.generic/icollection/)&&) | Move constructor. |
| [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [idx_get](./idx_get/)(const [String](../../system/string/)&) const override | Getter function. |
| [Collections::Generic::KeyValuePair](../../system.collections.generic/keyvaluepair/)\<[String](../../system/string/), [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>\> [idx_get](./idx_get/)(**int32_t**) const override |  |
| [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [idx_get](../jsonnode/idx_get/)(**int32_t**) |  |
| [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [idx_get](../jsonnode/idx_get/)([String](../../system/string/)) |  |
| virtual T [idx_get](../../system.collections.generic/ilist/idx_get/)(int) const | Gets element at specified index. |
| void [idx_set](./idx_set/)(const [String](../../system/string/)&, [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) override |  |
| void [idx_set](./idx_set/)(**int32_t**, [Collections::Generic::KeyValuePair](../../system.collections.generic/keyvaluepair/)\<[String](../../system/string/), [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>\>) override |  |
| void [idx_set](../jsonnode/idx_set/)(**int32_t**, [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| void [idx_set](../jsonnode/idx_set/)([String](../../system/string/), [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| virtual void [idx_set](../../system.collections.generic/idictionary/idx_set/)(const TKey&, TValue) | Setter function. |
| virtual void [idx_set](../../system.collections.generic/ilist/idx_set/)(int, T) | Sets element at specified index. |
| **int32_t** [IndexOf](./indexof/)(const [String](../../system/string/)&) const |  |
| virtual int [IndexOf](../../system.collections.generic/ilist/indexof/)(const T&) const | Gets index of first appearance of item in container. |
| void [Insert](./insert/)(**int32_t**, [String](../../system/string/), [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| virtual void [Insert](../../system.collections.generic/ilist/insert/)(int, const T&) | Inserts element into specified position, shifting other elements. |
| virtual **bool** [Is](../../system/object/is/)(const [TypeInfo](../../system/typeinfo/)&) const | Check if object represents an instance of type described by targetType. Analog of C# 'is' operator. |
|  [JsonObject](./jsonobject/)([Nullable](../../system/nullable/)\<[JsonNodeOptions](../jsonnodeoptions/)\>) |  |
|  [JsonObject](./jsonobject/)([System::SharedPtr](../../system/sharedptr/)\<[Collections::Generic::IEnumerable](../../system.collections.generic/ienumerable/)\<[Collections::Generic::KeyValuePair](../../system.collections.generic/keyvaluepair/)\<[String](../../system/string/), [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>\>\>\>, [Nullable](../../system/nullable/)\<[JsonNodeOptions](../jsonnodeoptions/)\>) |  |
| T [LINQ_Aggregate](../../system.collections.generic/ienumerable/linq_aggregate/)(const [Func](../../system/func/)\<T, T, T\>&) | Applies an accumulator function over a sequence. |
| T [LINQ_Aggregate](../../system.collections.generic/ienumerable/linq_aggregate/)(const [Func](../../system/func/)\<T, T, T\>&) | Applies an accumulator function over a sequence. |
| **bool** [LINQ_All](../../system.collections.generic/ienumerable/linq_all/)(std::function\<**bool**(T)\>) | Determines whether all elements of a sequence satisfy a condition. |
| **bool** [LINQ_All](../../system.collections.generic/ienumerable/linq_all/)(std::function\<**bool**(T)\>) | Determines whether all elements of a sequence satisfy a condition. |
| **bool** [LINQ_Any](../../system.collections.generic/ienumerable/linq_any/)() | Determines whether a sequence contains any elements. |
| **bool** [LINQ_Any](../../system.collections.generic/ienumerable/linq_any/)(std::function\<**bool**(T)\>) | Determines whether any element of a sequence exists or satisfies a condition. |
| **bool** [LINQ_Any](../../system.collections.generic/ienumerable/linq_any/)() | Determines whether a sequence contains any elements. |
| **bool** [LINQ_Any](../../system.collections.generic/ienumerable/linq_any/)(std::function\<**bool**(T)\>) | Determines whether any element of a sequence exists or satisfies a condition. |
| T [LINQ_Average](../../system.collections.generic/ienumerable/linq_average/)() | Computes the average of a sequence of numeric values. |
| ResultType [LINQ_Average](../../system.collections.generic/ienumerable/linq_average/)(const [Func](../../system/func/)\<T, ResultType\>&) | Computes the average of a sequence of values that are obtained by invoking a transform function on each element of the input sequence. |
| ResultType [LINQ_Average](../../system.collections.generic/ienumerable/linq_average/)(const [Func](../../system/func/)\<Source, ResultType\>&) |  |
| T [LINQ_Average](../../system.collections.generic/ienumerable/linq_average/)() | Computes the average of a sequence of numeric values. |
| ResultType [LINQ_Average](../../system.collections.generic/ienumerable/linq_average/)(const [Func](../../system/func/)\<T, ResultType\>&) | Computes the average of a sequence of values that are obtained by invoking a transform function on each element of the input sequence. |
| ResultType [LINQ_Average](../../system.collections.generic/ienumerable/linq_average/)(const [Func](../../system/func/)\<Source, ResultType\>&) |  |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<ResultType\>\> [LINQ_Cast](../../system.collections.generic/ienumerable/linq_cast/)() | Casts the elements to the specified type. |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<Result\>\> [LINQ_Cast](../../system.collections.generic/ienumerable/linq_cast/)() |  |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<ResultType\>\> [LINQ_Cast](../../system.collections.generic/ienumerable/linq_cast/)() | Casts the elements to the specified type. |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<T\>\> [LINQ_Concat](../../system.collections.generic/ienumerable/linq_concat/)([SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<T\>\>) | Concatenates two sequences. |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<T\>\> [LINQ_Concat](../../system.collections.generic/ienumerable/linq_concat/)([SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<T\>\>) | Concatenates two sequences. |
| **bool** [LINQ_Contains](../../system.collections.generic/ienumerable/linq_contains/)(T) | Determines if a sequence contains a specified value. |
| **bool** [LINQ_Contains](../../system.collections.generic/ienumerable/linq_contains/)(T) | Determines if a sequence contains a specified value. |
| int [LINQ_Count](../../system.collections.generic/ienumerable/linq_count/)() | Returns the number of elements in the sequence (calculated via direct counting). |
| int [LINQ_Count](../../system.collections.generic/ienumerable/linq_count/)(const [Func](../../system/func/)\<T, **bool**\>&) | Returns the number of elements in the sequence that satisfy the specified condition. |
| int [LINQ_Count](../../system.collections.generic/ienumerable/linq_count/)() | Returns the number of elements in the sequence (calculated via direct counting). |
| int [LINQ_Count](../../system.collections.generic/ienumerable/linq_count/)(const [Func](../../system/func/)\<T, **bool**\>&) | Returns the number of elements in the sequence that satisfy the specified condition. |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<T\>\> [LINQ_Distinct](../../system.collections.generic/ienumerable/linq_distinct/)() | Returns distinct elements from a sequence by using the default equality comparer to compare values. |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<T\>\> [LINQ_Distinct](../../system.collections.generic/ienumerable/linq_distinct/)() | Returns distinct elements from a sequence by using the default equality comparer to compare values. |
| T [LINQ_ElementAt](../../system.collections.generic/ienumerable/linq_elementat/)(int) | Returns the element at a specified index in a sequence. |
| T [LINQ_ElementAt](../../system.collections.generic/ienumerable/linq_elementat/)(int) | Returns the element at a specified index in a sequence. |
| T [LINQ_ElementAtOrDefault](../../system.collections.generic/ienumerable/linq_elementatordefault/)(int) | Returns the element at a specified index in a sequence. |
| T [LINQ_ElementAtOrDefault](../../system.collections.generic/ienumerable/linq_elementatordefault/)(int) | Returns the element at a specified index in a sequence. |
| T [LINQ_First](../../system.collections.generic/ienumerable/linq_first/)() | Returns the first element of a sequence. |
| T [LINQ_First](../../system.collections.generic/ienumerable/linq_first/)(const [Func](../../system/func/)\<T, **bool**\>&) | Returns the first element of a sequence that satisfy the specified condition. |
| T [LINQ_First](../../system.collections.generic/ienumerable/linq_first/)() | Returns the first element of a sequence. |
| T [LINQ_First](../../system.collections.generic/ienumerable/linq_first/)(const [Func](../../system/func/)\<T, **bool**\>&) | Returns the first element of a sequence that satisfy the specified condition. |
| T [LINQ_FirstOrDefault](../../system.collections.generic/ienumerable/linq_firstordefault/)() | Returns the first element of a sequence, or a default value if the sequence is empty. |
| T [LINQ_FirstOrDefault](../../system.collections.generic/ienumerable/linq_firstordefault/)(std::function\<**bool**(T)\>) | Returns the first element of the sequence that satisfies a condition or a default value if no such element is found. |
| T [LINQ_FirstOrDefault](../../system.collections.generic/ienumerable/linq_firstordefault/)() | Returns the first element of a sequence, or a default value if the sequence is empty. |
| T [LINQ_FirstOrDefault](../../system.collections.generic/ienumerable/linq_firstordefault/)(std::function\<**bool**(T)\>) | Returns the first element of the sequence that satisfies a condition or a default value if no such element is found. |
| [System::SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<[System::SharedPtr](../../system/sharedptr/)\<[System::Linq::IGrouping](../../system.linq/igrouping/)\<Key, T\>\>\>\> [LINQ_GroupBy](../../system.collections.generic/ienumerable/linq_groupby/)([System::Func](../../system/func/)\<T, Key\>) | Groups the elements of a sequence. |
| [System::SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<[System::SharedPtr](../../system/sharedptr/)\<[System::Linq::IGrouping](../../system.linq/igrouping/)\<Key, Element\>\>\>\> [LINQ_GroupBy](../../system.collections.generic/ienumerable/linq_groupby/)([System::Func](../../system/func/)\<T, Key\>, [System::Func](../../system/func/)\<T, Element\>) | Groups the elements of a sequence. |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<[SharedPtr](../../system/sharedptr/)\<[System::Linq::IGrouping](../../system.linq/igrouping/)\<Key, Source\>\>\>\> [LINQ_GroupBy](../../system.collections.generic/ienumerable/linq_groupby/)([System::Func](../../system/func/)\<Source, Key\>) |  |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<[SharedPtr](../../system/sharedptr/)\<[System::Linq::IGrouping](../../system.linq/igrouping/)\<Key, Element\>\>\>\> [LINQ_GroupBy](../../system.collections.generic/ienumerable/linq_groupby/)([System::Func](../../system/func/)\<Source, Key\>, [System::Func](../../system/func/)\<Source, Element\>) |  |
| [System::SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<[System::SharedPtr](../../system/sharedptr/)\<[System::Linq::IGrouping](../../system.linq/igrouping/)\<Key, T\>\>\>\> [LINQ_GroupBy](../../system.collections.generic/ienumerable/linq_groupby/)([System::Func](../../system/func/)\<T, Key\>) | Groups the elements of a sequence. |
| [System::SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<[System::SharedPtr](../../system/sharedptr/)\<[System::Linq::IGrouping](../../system.linq/igrouping/)\<Key, Element\>\>\>\> [LINQ_GroupBy](../../system.collections.generic/ienumerable/linq_groupby/)([System::Func](../../system/func/)\<T, Key\>, [System::Func](../../system/func/)\<T, Element\>) | Groups the elements of a sequence. |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<[SharedPtr](../../system/sharedptr/)\<[System::Linq::IGrouping](../../system.linq/igrouping/)\<Key, Source\>\>\>\> [LINQ_GroupBy](../../system.collections.generic/ienumerable/linq_groupby/)([System::Func](../../system/func/)\<Source, Key\>) |  |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<[SharedPtr](../../system/sharedptr/)\<[System::Linq::IGrouping](../../system.linq/igrouping/)\<Key, Element\>\>\>\> [LINQ_GroupBy](../../system.collections.generic/ienumerable/linq_groupby/)([System::Func](../../system/func/)\<Source, Key\>, [System::Func](../../system/func/)\<Source, Element\>) |  |
| T [LINQ_Last](../../system.collections.generic/ienumerable/linq_last/)() | Returns the last element of a sequence. |
| T [LINQ_Last](../../system.collections.generic/ienumerable/linq_last/)() | Returns the last element of a sequence. |
| T [LINQ_LastOrDefault](../../system.collections.generic/ienumerable/linq_lastordefault/)() | Returns the last element of a sequence, or a default value if the sequence is empty. |
| T [LINQ_LastOrDefault](../../system.collections.generic/ienumerable/linq_lastordefault/)() | Returns the last element of a sequence, or a default value if the sequence is empty. |
| T [LINQ_Max](../../system.collections.generic/ienumerable/linq_max/)() | Returns maximal element of the sequence. |
| ResultType [LINQ_Max](../../system.collections.generic/ienumerable/linq_max/)(const [Func](../../system/func/)\<T, ResultType\>&) | Invokes a transform function on each element of a generic sequence and returns the maximum resulting value. |
| ResultType [LINQ_Max](../../system.collections.generic/ienumerable/linq_max/)(const [Func](../../system/func/)\<Source, ResultType\>&) |  |
| T [LINQ_Max](../../system.collections.generic/ienumerable/linq_max/)() | Returns maximal element of the sequence. |
| ResultType [LINQ_Max](../../system.collections.generic/ienumerable/linq_max/)(const [Func](../../system/func/)\<T, ResultType\>&) | Invokes a transform function on each element of a generic sequence and returns the maximum resulting value. |
| ResultType [LINQ_Max](../../system.collections.generic/ienumerable/linq_max/)(const [Func](../../system/func/)\<Source, ResultType\>&) |  |
| T [LINQ_Min](../../system.collections.generic/ienumerable/linq_min/)() | Returns minimal element of the sequence. |
| ResultType [LINQ_Min](../../system.collections.generic/ienumerable/linq_min/)(const [Func](../../system/func/)\<T, ResultType\>&) | Invokes a transform function on each element of a generic sequence and returns the minimum resulting value. |
| ResultType [LINQ_Min](../../system.collections.generic/ienumerable/linq_min/)(const [Func](../../system/func/)\<Source, ResultType\>&) |  |
| T [LINQ_Min](../../system.collections.generic/ienumerable/linq_min/)() | Returns minimal element of the sequence. |
| ResultType [LINQ_Min](../../system.collections.generic/ienumerable/linq_min/)(const [Func](../../system/func/)\<T, ResultType\>&) | Invokes a transform function on each element of a generic sequence and returns the minimum resulting value. |
| ResultType [LINQ_Min](../../system.collections.generic/ienumerable/linq_min/)(const [Func](../../system/func/)\<Source, ResultType\>&) |  |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<ResultType\>\> [LINQ_OfType](../../system.collections.generic/ienumerable/linq_oftype/)() | Filters the elements of the sequence based on the specified type. |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<Result\>\> [LINQ_OfType](../../system.collections.generic/ienumerable/linq_oftype/)() |  |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<ResultType\>\> [LINQ_OfType](../../system.collections.generic/ienumerable/linq_oftype/)() | Filters the elements of the sequence based on the specified type. |
| [SharedPtr](../../system/sharedptr/)\<[Linq::IOrderedEnumerable](../../system.linq/iorderedenumerable/)\<T\>\> [LINQ_OrderBy](../../system.collections.generic/ienumerable/linq_orderby/)(const [Func](../../system/func/)\<T, Key\>&) | Sorts the elements of a sequence in ascending order according to the key values selected by keySelector. |
| [SharedPtr](../../system/sharedptr/)\<[Linq::IOrderedEnumerable](../../system.linq/iorderedenumerable/)\<Source\>\> [LINQ_OrderBy](../../system.collections.generic/ienumerable/linq_orderby/)(const [Func](../../system/func/)\<Source, Key\>&) |  |
| [SharedPtr](../../system/sharedptr/)\<[Linq::IOrderedEnumerable](../../system.linq/iorderedenumerable/)\<T\>\> [LINQ_OrderBy](../../system.collections.generic/ienumerable/linq_orderby/)(const [Func](../../system/func/)\<T, Key\>&) | Sorts the elements of a sequence in ascending order according to the key values selected by keySelector. |
| [SharedPtr](../../system/sharedptr/)\<[Linq::IOrderedEnumerable](../../system.linq/iorderedenumerable/)\<Source\>\> [LINQ_OrderBy](../../system.collections.generic/ienumerable/linq_orderby/)(const [Func](../../system/func/)\<Source, Key\>&) |  |
| [SharedPtr](../../system/sharedptr/)\<[Linq::IOrderedEnumerable](../../system.linq/iorderedenumerable/)\<T\>\> [LINQ_OrderByDescending](../../system.collections.generic/ienumerable/linq_orderbydescending/)(const [Func](../../system/func/)\<T, Key\>&) | Sorts the elements of a sequence in descending order according to the key values selected by keySelector. |
| [SharedPtr](../../system/sharedptr/)\<[Linq::IOrderedEnumerable](../../system.linq/iorderedenumerable/)\<Source\>\> [LINQ_OrderByDescending](../../system.collections.generic/ienumerable/linq_orderbydescending/)(const [Func](../../system/func/)\<Source, Key\>&) |  |
| [SharedPtr](../../system/sharedptr/)\<[Linq::IOrderedEnumerable](../../system.linq/iorderedenumerable/)\<T\>\> [LINQ_OrderByDescending](../../system.collections.generic/ienumerable/linq_orderbydescending/)(const [Func](../../system/func/)\<T, Key\>&) | Sorts the elements of a sequence in descending order according to the key values selected by keySelector. |
| [SharedPtr](../../system/sharedptr/)\<[Linq::IOrderedEnumerable](../../system.linq/iorderedenumerable/)\<Source\>\> [LINQ_OrderByDescending](../../system.collections.generic/ienumerable/linq_orderbydescending/)(const [Func](../../system/func/)\<Source, Key\>&) |  |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<T\>\> [LINQ_Reverse](../../system.collections.generic/ienumerable/linq_reverse/)() | Inverts the order of the elements in a sequence. |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<T\>\> [LINQ_Reverse](../../system.collections.generic/ienumerable/linq_reverse/)() | Inverts the order of the elements in a sequence. |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<ResultType\>\> [LINQ_Select](../../system.collections.generic/ienumerable/linq_select/)(const [Func](../../system/func/)\<T, ResultType\>&) | Transforms elements of a sequence. |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<ResultType\>\> [LINQ_Select](../../system.collections.generic/ienumerable/linq_select/)(const [Func](../../system/func/)\<T, **int32_t**, ResultType\>&) | Transforms each element of a sequence into a new form by incorporating the element's index. |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<Result\>\> [LINQ_Select](../../system.collections.generic/ienumerable/linq_select/)(const [Func](../../system/func/)\<Source, Result\>&) |  |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<Result\>\> [LINQ_Select](../../system.collections.generic/ienumerable/linq_select/)(const [Func](../../system/func/)\<Source, **int32_t**, Result\>&) |  |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<ResultType\>\> [LINQ_Select](../../system.collections.generic/ienumerable/linq_select/)(const [Func](../../system/func/)\<T, ResultType\>&) | Transforms elements of a sequence. |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<ResultType\>\> [LINQ_Select](../../system.collections.generic/ienumerable/linq_select/)(const [Func](../../system/func/)\<T, **int32_t**, ResultType\>&) | Transforms each element of a sequence into a new form by incorporating the element's index. |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<Result\>\> [LINQ_Select](../../system.collections.generic/ienumerable/linq_select/)(const [Func](../../system/func/)\<Source, Result\>&) |  |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<Result\>\> [LINQ_Select](../../system.collections.generic/ienumerable/linq_select/)(const [Func](../../system/func/)\<Source, **int32_t**, Result\>&) |  |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<ResultType\>\> [LINQ_SelectMany](../../system.collections.generic/ienumerable/linq_selectmany/)(const [Func](../../system/func/)\<T, [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<ResultType\>\>\>&) | Projects each element of a sequence and combines the resulting sequences into one sequence. |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<Result\>\> [LINQ_SelectMany](../../system.collections.generic/ienumerable/linq_selectmany/)(const [Func](../../system/func/)\<Source, [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<Result\>\>\>&) |  |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<ResultType\>\> [LINQ_SelectMany](../../system.collections.generic/ienumerable/linq_selectmany/)(const [Func](../../system/func/)\<T, [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<ResultType\>\>\>&) | Projects each element of a sequence and combines the resulting sequences into one sequence. |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<Result\>\> [LINQ_SelectMany](../../system.collections.generic/ienumerable/linq_selectmany/)(const [Func](../../system/func/)\<Source, [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<Result\>\>\>&) |  |
| **bool** [LINQ_SequenceEqual](../../system.collections.generic/ienumerable/linq_sequenceequal/)([SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<T\>\>, const [SharedPtr](../../system/sharedptr/)\<[IEqualityComparer](../../system.collections.generic/iequalitycomparer/)\<T\>\>&) | Compares two sequences. |
| **bool** [LINQ_SequenceEqual](../../system.collections.generic/ienumerable/linq_sequenceequal/)([SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<T\>\>) | Compares two sequences. |
| **bool** [LINQ_SequenceEqual](../../system.collections.generic/ienumerable/linq_sequenceequal/)([SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<T\>\>, const [SharedPtr](../../system/sharedptr/)\<[IEqualityComparer](../../system.collections.generic/iequalitycomparer/)\<T\>\>&) | Compares two sequences. |
| **bool** [LINQ_SequenceEqual](../../system.collections.generic/ienumerable/linq_sequenceequal/)([SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<T\>\>) | Compares two sequences. |
| T [LINQ_Single](../../system.collections.generic/ienumerable/linq_single/)() | Returns the single elemet of the sequence and throws an exception if there are zero or more than one element. |
| T [LINQ_Single](../../system.collections.generic/ienumerable/linq_single/)(const [Func](../../system/func/)\<T, **bool**\>&) | Returns the single elemet of the sequence that satisfies a condition and throws an exception if there are zero or more than one such elements. |
| T [LINQ_Single](../../system.collections.generic/ienumerable/linq_single/)() | Returns the single elemet of the sequence and throws an exception if there are zero or more than one element. |
| T [LINQ_Single](../../system.collections.generic/ienumerable/linq_single/)(const [Func](../../system/func/)\<T, **bool**\>&) | Returns the single elemet of the sequence that satisfies a condition and throws an exception if there are zero or more than one such elements. |
| T [LINQ_SingleOrDefault](../../system.collections.generic/ienumerable/linq_singleordefault/)() | Returns the single elemet of the sequence or default value if there are zero or more than one element. |
| T [LINQ_SingleOrDefault](../../system.collections.generic/ienumerable/linq_singleordefault/)(const [Func](../../system/func/)\<T, **bool**\>&) | Returns the single elemet of the sequence that satisfies a condition or default value if there are zero or more than one such elements. |
| T [LINQ_SingleOrDefault](../../system.collections.generic/ienumerable/linq_singleordefault/)() | Returns the single elemet of the sequence or default value if there are zero or more than one element. |
| T [LINQ_SingleOrDefault](../../system.collections.generic/ienumerable/linq_singleordefault/)(const [Func](../../system/func/)\<T, **bool**\>&) | Returns the single elemet of the sequence that satisfies a condition or default value if there are zero or more than one such elements. |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<T\>\> [LINQ_Skip](../../system.collections.generic/ienumerable/linq_skip/)(**int32_t**) | Skip a specified number of contiguous elements from the start of a sequence and returns rest. |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<T\>\> [LINQ_Skip](../../system.collections.generic/ienumerable/linq_skip/)(**int32_t**) | Skip a specified number of contiguous elements from the start of a sequence and returns rest. |
| T [LINQ_Sum](../../system.collections.generic/ienumerable/linq_sum/)() | Computes the sum of all elelments in the sequence. |
| ResultType [LINQ_Sum](../../system.collections.generic/ienumerable/linq_sum/)(const [Func](../../system/func/)\<T, ResultType\>&) | Computes the sum of all elelments in the sequence. |
| ResultType [LINQ_Sum](../../system.collections.generic/ienumerable/linq_sum/)(const [Func](../../system/func/)\<Source, ResultType\>&) |  |
| T [LINQ_Sum](../../system.collections.generic/ienumerable/linq_sum/)() | Computes the sum of all elelments in the sequence. |
| ResultType [LINQ_Sum](../../system.collections.generic/ienumerable/linq_sum/)(const [Func](../../system/func/)\<T, ResultType\>&) | Computes the sum of all elelments in the sequence. |
| ResultType [LINQ_Sum](../../system.collections.generic/ienumerable/linq_sum/)(const [Func](../../system/func/)\<Source, ResultType\>&) |  |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<T\>\> [LINQ_Take](../../system.collections.generic/ienumerable/linq_take/)(**int32_t**) | Returns a specified number of contiguous elements from the start of a sequence. |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<T\>\> [LINQ_Take](../../system.collections.generic/ienumerable/linq_take/)(**int32_t**) | Returns a specified number of contiguous elements from the start of a sequence. |
| [System::ArrayPtr](../../system/arrayptr/)\<T\> [LINQ_ToArray](../../system.collections.generic/ienumerable/linq_toarray/)() | Creates an array from a sequence. |
| [System::ArrayPtr](../../system/arrayptr/)\<T\> [LINQ_ToArray](../../system.collections.generic/ienumerable/linq_toarray/)() | Creates an array from a sequence. |
| [SharedPtr](../../system/sharedptr/)\<[List](../../system.collections.generic/list/)\<T\>\> [LINQ_ToList](../../system.collections.generic/ienumerable/linq_tolist/)() | Creates a List\<T\> from a sequence. |
| [SharedPtr](../../system/sharedptr/)\<[List](../../system.collections.generic/list/)\<T\>\> [LINQ_ToList](../../system.collections.generic/ienumerable/linq_tolist/)() | Creates a List\<T\> from a sequence. |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<T\>\> [LINQ_Where](../../system.collections.generic/ienumerable/linq_where/)(std::function\<**bool**(T)\>) | Filters a sequence based on the specified predicate. |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<T\>\> [LINQ_Where](../../system.collections.generic/ienumerable/linq_where/)(std::function\<**bool**(T)\>) | Filters a sequence based on the specified predicate. |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<TResult\>\> [LINQ_Zip](../../system.collections.generic/ienumerable/linq_zip/)([SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<TSecond\>\>, const [Func](../../system/func/)\<T, TSecond, TResult\>&) | Applies a specified function to the corresponding elements of two sequences, producing a sequence of the results. |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<TResult\>\> [LINQ_Zip](../../system.collections.generic/ienumerable/linq_zip/)([SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<TSecond\>\>, const [Func](../../system/func/)\<TFirst, TSecond, TResult\>&) |  |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<TResult\>\> [LINQ_Zip](../../system.collections.generic/ienumerable/linq_zip/)([SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<TSecond\>\>, const [Func](../../system/func/)\<T, TSecond, TResult\>&) | Applies a specified function to the corresponding elements of two sequences, producing a sequence of the results. |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<TResult\>\> [LINQ_Zip](../../system.collections.generic/ienumerable/linq_zip/)([SharedPtr](../../system/sharedptr/)\<[IEnumerable](../../system.collections.generic/ienumerable/)\<TSecond\>\>, const [Func](../../system/func/)\<TFirst, TSecond, TResult\>&) |  |
| void [Lock](../../system/object/lock/)() | Implements C# lock() statement locking. Call directly or use [LockContext](../../system/lockcontext/) sentry object. |
| virtual [ptr](../../system/object/ptr/) [MemberwiseClone](../../system/object/memberwiseclone/)() const | Analog of C# [Object.MemberwiseClone()](../../system/object/memberwiseclone/) method. Enables cloning custom types. |
|  [Object](../../system/object/object/)() | Creates object. Initializes all internal data structures. |
|  [Object](../../system/object/object/)([Object](../../system/object/) const&) | Copy constructor. Doesn't copy anything, really, just initializes new object and enables copy constructing subclasses. |
| [Object](../../system/object/)& [operator=](../../system/object/operator_equal/)([Object](../../system/object/) const&) | Assignment operator. Doesn't copy anything, really, just initializes new object and enables copy constructing subclasses. |
| [ICollection](../../system.collections.generic/icollection/)& [operator=](../../system.collections.generic/icollection/operator_equal/)([ICollection](../../system.collections.generic/icollection/)&&) | Move assignment operator. |
| [ICollection](../../system.collections.generic/icollection/)& [operator=](../../system.collections.generic/icollection/operator_equal/)(const [ICollection](../../system.collections.generic/icollection/)&) | Move assignment operator. |
| [ICollection](../../system.collections.generic/icollection/)& [operator=](../../system.collections.generic/icollection/operator_equal/)([ICollection](../../system.collections.generic/icollection/)&&) | Move assignment operator. |
| [ICollection](../../system.collections.generic/icollection/)& [operator=](../../system.collections.generic/icollection/operator_equal/)(const [ICollection](../../system.collections.generic/icollection/)&) | Move assignment operator. |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [Parse](../jsonnode/parse/)([Utf8JsonReader](../../system.text.json/utf8jsonreader/)&, [Nullable](../../system/nullable/)\<[JsonNodeOptions](../jsonnodeoptions/)\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [Parse](../jsonnode/parse/)([String](../../system/string/), [Nullable](../../system/nullable/)\<[JsonNodeOptions](../jsonnodeoptions/)\>, [JsonDocumentOptions](../../system.text.json/jsondocumentoptions/)) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [Parse](../jsonnode/parse/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [Nullable](../../system/nullable/)\<[JsonNodeOptions](../jsonnodeoptions/)\>, [JsonDocumentOptions](../../system.text.json/jsondocumentoptions/)) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [Parse](../jsonnode/parse/)([System::SharedPtr](../../system/sharedptr/)\<[IO::Stream](../../system.io/stream/)\>, [Nullable](../../system/nullable/)\<[JsonNodeOptions](../jsonnodeoptions/)\>, [JsonDocumentOptions](../../system.text.json/jsondocumentoptions/)) |  |
| static **bool** [ReferenceEquals](../../system/object/referenceequals/)([ptr](../../system/object/ptr/) const&, [ptr](../../system/object/ptr/) const&) | Compares objects by reference. |
| static std::enable_if\<\![IsSmartPtr](../../system/issmartptr/)\<T\>::value, **bool**\>::type [ReferenceEquals](../../system/object/referenceequals/)(T const&, T const&) | Compares objects by reference. |
| static std::enable_if\<\![IsSmartPtr](../../system/issmartptr/)\<T\>::value, **bool**\>::type [ReferenceEquals](../../system/object/referenceequals/)(T const&, std::nullptr_t) | Reference-compares value type object with nullptr. |
| **bool** [ReferenceEquals](../../system/object/referenceequals/)([String](../../system/string/) const&, std::nullptr_t) | Specialization of [Object::ReferenceEquals](../../system/object/referenceequals/) for case of string and nullptr. |
| **bool** [ReferenceEquals](../../system/object/referenceequals/)([String](../../system/string/) const&, [String](../../system/string/) const&) | Specialization of [Object::ReferenceEquals](../../system/object/referenceequals/) for case of strings. |
| **bool** [Remove](./remove/)(const [String](../../system/string/)&) override | Removes key from container. |
| virtual **bool** [Remove](../../system.collections.generic/icollection/remove/)(const T&) | Deletes element from collection. |
| virtual **bool** [Remove](../../system.collections.generic/icollection/remove/)(const T&) | Deletes element from collection. |
| void [RemoveAt](./removeat/)(**int32_t**) override |  |
| virtual void [RemoveAt](../../system.collections.generic/ilist/removeat/)(int) | Removes element at specified index. |
| int [RemovedSharedRefs](../../system/object/removedsharedrefs/)(int) | Decreases shared reference count by specified value. |
| void [SetAt](./setat/)(**int32_t**, [String](../../system/string/), [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| void [SetAt](./setat/)(**int32_t**, [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| virtual void [SetTemplateWeakPtr](../../system/object/settemplateweakptr/)(**uint32_t**) | Set n'th template argument a weak pointer (rather than shared). Allows switching pointers in containers to weak mode. |
| int [SharedCount](../../system/object/sharedcount/)() const | Gets current value of shared reference counter. |
| [Object](../../system/object/) \* [SharedRefAdded](../../system/object/sharedrefadded/)() | Increments shared reference count. Shouldn't be called directly; instead, use smart pointers or ThisProtector. |
| int [SharedRefRemovedSafe](../../system/object/sharedrefremovedsafe/)() | Decrements and returns shared reference count. Shouldn't be called directly; instead, use smart pointers or ThisProtector. |
| static **bool** [to_Boolean](../jsonnode/to_boolean/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| static [Nullable](../../system/nullable/)\<**bool**\> [to_BooleanNullable](../jsonnode/to_booleannullable/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| static **uint8_t** [to_Byte](../jsonnode/to_byte/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| static [Nullable](../../system/nullable/)\<**uint8_t**\> [to_ByteNullable](../jsonnode/to_bytenullable/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| static char16_t [to_Char](../jsonnode/to_char/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| static [Nullable](../../system/nullable/)\<char16_t\> [to_CharNullable](../jsonnode/to_charnullable/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| static [DateTime](../../system/datetime/) [to_DateTime](../jsonnode/to_datetime/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| static [Nullable](../../system/nullable/)\<[DateTime](../../system/datetime/)\> [to_DateTimeNullable](../jsonnode/to_datetimenullable/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| static [DateTimeOffset](../../system/datetimeoffset/) [to_DateTimeOffset](../jsonnode/to_datetimeoffset/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| static [Nullable](../../system/nullable/)\<[DateTimeOffset](../../system/datetimeoffset/)\> [to_DateTimeOffsetNullable](../jsonnode/to_datetimeoffsetnullable/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| static [Decimal](../../system/decimal/) [to_Decimal](../jsonnode/to_decimal/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| static [Nullable](../../system/nullable/)\<[Decimal](../../system/decimal/)\> [to_DecimalNullable](../jsonnode/to_decimalnullable/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| static **double** [to_Double](../jsonnode/to_double/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| static [Nullable](../../system/nullable/)\<**double**\> [to_DoubleNullable](../jsonnode/to_doublenullable/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| static [Guid](../../system/guid/) [to_Guid](../jsonnode/to_guid/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| static [Nullable](../../system/nullable/)\<[Guid](../../system/guid/)\> [to_GuidNullable](../jsonnode/to_guidnullable/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| static **int16_t** [to_Int16](../jsonnode/to_int16/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| static [Nullable](../../system/nullable/)\<**int16_t**\> [to_Int16Nullable](../jsonnode/to_int16nullable/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| static **int32_t** [to_Int32](../jsonnode/to_int32/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| static [Nullable](../../system/nullable/)\<**int32_t**\> [to_Int32Nullable](../jsonnode/to_int32nullable/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| static **int64_t** [to_Int64](../jsonnode/to_int64/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| static [Nullable](../../system/nullable/)\<**int64_t**\> [to_Int64Nullable](../jsonnode/to_int64nullable/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [to_JsonNode](../jsonnode/to_jsonnode/)(**bool**) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [to_JsonNode](../jsonnode/to_jsonnode/)([Nullable](../../system/nullable/)\<**bool**\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [to_JsonNode](../jsonnode/to_jsonnode/)(**uint8_t**) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [to_JsonNode](../jsonnode/to_jsonnode/)([Nullable](../../system/nullable/)\<**uint8_t**\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [to_JsonNode](../jsonnode/to_jsonnode/)(char16_t) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [to_JsonNode](../jsonnode/to_jsonnode/)([Nullable](../../system/nullable/)\<char16_t\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [to_JsonNode](../jsonnode/to_jsonnode/)([DateTime](../../system/datetime/)) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [to_JsonNode](../jsonnode/to_jsonnode/)([Nullable](../../system/nullable/)\<[DateTime](../../system/datetime/)\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [to_JsonNode](../jsonnode/to_jsonnode/)([DateTimeOffset](../../system/datetimeoffset/)) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [to_JsonNode](../jsonnode/to_jsonnode/)([Nullable](../../system/nullable/)\<[DateTimeOffset](../../system/datetimeoffset/)\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [to_JsonNode](../jsonnode/to_jsonnode/)([Decimal](../../system/decimal/)) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [to_JsonNode](../jsonnode/to_jsonnode/)([Nullable](../../system/nullable/)\<[Decimal](../../system/decimal/)\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [to_JsonNode](../jsonnode/to_jsonnode/)(**double**) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [to_JsonNode](../jsonnode/to_jsonnode/)([Nullable](../../system/nullable/)\<**double**\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [to_JsonNode](../jsonnode/to_jsonnode/)([Guid](../../system/guid/)) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [to_JsonNode](../jsonnode/to_jsonnode/)([Nullable](../../system/nullable/)\<[Guid](../../system/guid/)\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [to_JsonNode](../jsonnode/to_jsonnode/)(**int16_t**) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [to_JsonNode](../jsonnode/to_jsonnode/)([Nullable](../../system/nullable/)\<**int16_t**\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [to_JsonNode](../jsonnode/to_jsonnode/)(**int32_t**) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [to_JsonNode](../jsonnode/to_jsonnode/)([Nullable](../../system/nullable/)\<**int32_t**\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [to_JsonNode](../jsonnode/to_jsonnode/)(**int64_t**) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [to_JsonNode](../jsonnode/to_jsonnode/)([Nullable](../../system/nullable/)\<**int64_t**\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [to_JsonNode](../jsonnode/to_jsonnode/)(**int8_t**) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [to_JsonNode](../jsonnode/to_jsonnode/)([Nullable](../../system/nullable/)\<**int8_t**\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [to_JsonNode](../jsonnode/to_jsonnode/)(**float**) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [to_JsonNode](../jsonnode/to_jsonnode/)([Nullable](../../system/nullable/)\<**float**\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [to_JsonNode](../jsonnode/to_jsonnode/)([String](../../system/string/)) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [to_JsonNode](../jsonnode/to_jsonnode/)(**uint16_t**) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [to_JsonNode](../jsonnode/to_jsonnode/)([Nullable](../../system/nullable/)\<**uint16_t**\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [to_JsonNode](../jsonnode/to_jsonnode/)(**uint32_t**) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [to_JsonNode](../jsonnode/to_jsonnode/)([Nullable](../../system/nullable/)\<**uint32_t**\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [to_JsonNode](../jsonnode/to_jsonnode/)(**uint64_t**) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\> [to_JsonNode](../jsonnode/to_jsonnode/)([Nullable](../../system/nullable/)\<**uint64_t**\>) |  |
| static **int8_t** [to_SByte](../jsonnode/to_sbyte/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| static [Nullable](../../system/nullable/)\<**int8_t**\> [to_SByteNullable](../jsonnode/to_sbytenullable/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| static **float** [to_Single](../jsonnode/to_single/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| static [Nullable](../../system/nullable/)\<**float**\> [to_SingleNullable](../jsonnode/to_singlenullable/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| static [String](../../system/string/) [to_String](../jsonnode/to_string/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| static **uint16_t** [to_UInt16](../jsonnode/to_uint16/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| static [Nullable](../../system/nullable/)\<**uint16_t**\> [to_UInt16Nullable](../jsonnode/to_uint16nullable/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| static **uint32_t** [to_UInt32](../jsonnode/to_uint32/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| static [Nullable](../../system/nullable/)\<**uint32_t**\> [to_UInt32Nullable](../jsonnode/to_uint32nullable/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| static **uint64_t** [to_UInt64](../jsonnode/to_uint64/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| static [Nullable](../../system/nullable/)\<**uint64_t**\> [to_UInt64Nullable](../jsonnode/to_uint64nullable/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| [String](../../system/string/) [ToJsonString](../jsonnode/tojsonstring/)([System::SharedPtr](../../system/sharedptr/)\<[JsonSerializerOptions](../../system.text.json/jsonserializeroptions/)\>) |  |
| [String](../../system/string/) [ToString](../jsonnode/tostring/)() const override | Analog of C# [Object.ToString()](../../system/object/tostring/) method. Enables converting custom objects to string. |
| **bool** [TryAdd](./tryadd/)([String](../../system/string/), [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>) |  |
| **bool** [TryAdd](./tryadd/)([String](../../system/string/), [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>, **int32_t**&) |  |
| **bool** [TryGetPropertyValue](./trygetpropertyvalue/)([String](../../system/string/), [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>&) |  |
| **bool** [TryGetPropertyValue](./trygetpropertyvalue/)([String](../../system/string/), [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](../jsonnode/)\>&, **int32_t**&) |  |
| virtual **bool** [TryGetValue](../../system.collections.generic/idictionary/trygetvalue/)(const TKey&, TValue&) const | Looks for value and retreives it if found. |
| static const [TypeInfo](../../system/typeinfo/)& [Type](../../system/object/type/)() | Implements C# typeof([System.Object](../../system/object/)) construct. |
| void [Unlock](../../system/object/unlock/)() | Implements C# lock() statement unlocking. Call directly or use [LockContext](../../system/lockcontext/) sentry object. |
| virtual [virtualized_iterator](../../system.collections.generic/ienumerable/virtualized_iterator/) \* [virtualizeBeginConstIterator](../../system.collections.generic/ienumerable/virtualizebeginconstiterator/)() const | Gets the implementation of begin const iterator for the current container. |
| virtual [virtualized_iterator](../../system.collections.generic/ienumerable/virtualized_iterator/) \* [virtualizeBeginConstIterator](../../system.collections.generic/ienumerable/virtualizebeginconstiterator/)() const | Gets the implementation of begin const iterator for the current container. |
| virtual [virtualized_iterator](../../system.collections.generic/ienumerable/virtualized_iterator/) \* [virtualizeBeginIterator](../../system.collections.generic/ienumerable/virtualizebeginiterator/)() | Gets the implementation of begin iterator for the current container. |
| virtual [virtualized_iterator](../../system.collections.generic/ienumerable/virtualized_iterator/) \* [virtualizeBeginIterator](../../system.collections.generic/ienumerable/virtualizebeginiterator/)() | Gets the implementation of begin iterator for the current container. |
| virtual [virtualized_iterator](../../system.collections.generic/ienumerable/virtualized_iterator/) \* [virtualizeEndConstIterator](../../system.collections.generic/ienumerable/virtualizeendconstiterator/)() const | Gets the implementation of end const iterator for the current container. |
| virtual [virtualized_iterator](../../system.collections.generic/ienumerable/virtualized_iterator/) \* [virtualizeEndConstIterator](../../system.collections.generic/ienumerable/virtualizeendconstiterator/)() const | Gets the implementation of end const iterator for the current container. |
| virtual [virtualized_iterator](../../system.collections.generic/ienumerable/virtualized_iterator/) \* [virtualizeEndIterator](../../system.collections.generic/ienumerable/virtualizeenditerator/)() | Gets the implementation of end iterator for the current container. |
| virtual [virtualized_iterator](../../system.collections.generic/ienumerable/virtualized_iterator/) \* [virtualizeEndIterator](../../system.collections.generic/ienumerable/virtualizeenditerator/)() | Gets the implementation of end iterator for the current container. |
| Detail::SmartPtrCounter \* [WeakRefAdded](../../system/object/weakrefadded/)() | Increments weak reference count. Shouldn't be called directly; instead, use smart pointers or ThisProtector. |
| void [WeakRefRemoved](../../system/object/weakrefremoved/)() | Decrements weak reference count. Shouldn't be called directly; instead, use smart pointers or ThisProtector. |
| void [WriteTo](./writeto/)([System::SharedPtr](../../system/sharedptr/)\<[Utf8JsonWriter](../../system.text.json/utf8jsonwriter/)\>, [System::SharedPtr](../../system/sharedptr/)\<[JsonSerializerOptions](../../system.text.json/jsonserializeroptions/)\>) override |  |
| virtual  [~ICollection](../../system.collections.generic/icollection/~icollection/)() | Destructor. |
| virtual  [~ICollection](../../system.collections.generic/icollection/~icollection/)() | Destructor. |
| virtual  [~Object](../../system/object/~object/)() | Destroys object. Frees all internal data structures. |
## See Also

* Class [JsonNode](../jsonnode/)
* Class [IDictionary](../../system.collections.generic/idictionary/)
* Class [IList](../../system.collections.generic/ilist/)
* Namespace [System::Text::Json::Nodes](../)
* Library [Aspose.Slides](../../)