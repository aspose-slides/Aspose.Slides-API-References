---
title: SortedList
second_title: Aspose.Slides for C++ API Reference
description: "Sorted list wrapping FlatMap structure. Objects of this class should only be allocated using System::MakeObject() function. Never create instance of this type on stack or using operator new, as it will result in runtime errors and/or assertion faults. Always wrap this class into System::SmartPtr pointer and use this pointer to pass it to functions as argument."
type: docs
weight: 612
url: /system.collections.generic/sortedlist/
---
## SortedList class


Sorted list wrapping FlatMap structure. Objects of this class should only be allocated using [System::MakeObject()](../../system/makeobject/) function. Never create instance of this type on stack or using operator new, as it will result in runtime errors and/or assertion faults. Always wrap this class into [System::SmartPtr](../../system/smartptr/) pointer and use this pointer to pass it to functions as argument.

```cpp
template<typename TKey,typename TValue>class SortedList : public System::Collections::Generic::SortedListHelper<TKey, TValue>,
                                                          public System::Collections::Generic::BaseDictionary<Detail::FlatMap<TKey, TValue, ComparerAdapter<TKey>>>
```


### Template parameters

| Parameter | Description |
| --- | --- |
| TKey | Key type. |
| TValue | Value type. <pre><code>#include&nbsp;&quot;system/collections/sorted_list.h&quot;<br>#include&nbsp;&quot;system/smart_ptr.h&quot;<br>#include&nbsp;&lt;iostream&gt;<br><br>int&nbsp;main()<br>{<br>&nbsp;&nbsp;//&nbsp;Create&nbsp;an&nbsp;instance&nbsp;of&nbsp;the&nbsp;SortedList&nbsp;class.<br>&nbsp;&nbsp;auto&nbsp;sortedList&nbsp;=&nbsp;System::MakeObject&lt;System::Collections::Generic::SortedList&lt;System::String,&nbsp;int&gt;&gt;();<br><br>&nbsp;&nbsp;//&nbsp;Fill&nbsp;the&nbsp;list.<br>&nbsp;&nbsp;sortedList-&gt;Add(u&quot;First&quot;,&nbsp;100);<br>&nbsp;&nbsp;sortedList-&gt;Add(u&quot;Second&quot;,&nbsp;241);<br>&nbsp;&nbsp;sortedList-&gt;Add(u&quot;Third&quot;,&nbsp;635);<br><br>&nbsp;&nbsp;//&nbsp;Print&nbsp;properties&nbsp;of&nbsp;the&nbsp;list.<br>&nbsp;&nbsp;std::cout&nbsp;&lt;&lt;<br>&nbsp;&nbsp;&nbsp;&nbsp;&quot;Count:&nbsp;&quot;&nbsp;&lt;&lt;&nbsp;sortedList-&gt;get_Count()&nbsp;&lt;&lt;&nbsp;std::endl&nbsp;&lt;&lt;<br>&nbsp;&nbsp;&nbsp;&nbsp;&quot;Capacity:&nbsp;&quot;&nbsp;&lt;&lt;&nbsp;sortedList-&gt;get_Capacity()&nbsp;&lt;&lt;&nbsp;std::endl;<br><br>&nbsp;&nbsp;//&nbsp;Print&nbsp;items.<br>&nbsp;&nbsp;std::cout&nbsp;&lt;&lt;&nbsp;&quot;Items:&quot;&nbsp;&lt;&lt;&nbsp;std::endl;<br>&nbsp;&nbsp;for&nbsp;(const&nbsp;auto&nbsp;&amp;item:&nbsp;sortedList)<br>&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;std::cout&nbsp;&lt;&lt;&nbsp;&#39;\t&#39;&nbsp;&lt;&lt;&nbsp;item.get_Key()&nbsp;&lt;&lt;&nbsp;&quot;&nbsp;-&nbsp;&quot;&nbsp;&lt;&lt;&nbsp;item.get_Value()&nbsp;&lt;&lt;&nbsp;std::endl;<br>&nbsp;&nbsp;}<br><br>&nbsp;&nbsp;return&nbsp;0;<br>}<br>/*<br>This&nbsp;code&nbsp;example&nbsp;produces&nbsp;the&nbsp;following&nbsp;output:<br>Count:&nbsp;3<br>Capacity:&nbsp;3<br>Items:<br>&nbsp;&nbsp;&nbsp;&nbsp;First&nbsp;-&nbsp;100<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Second&nbsp;-&nbsp;241<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Third&nbsp;-&nbsp;635<br>*/</code></pre> |
## Methods

| Method | Description |
| --- | --- |
| virtual void [Add](../idictionary/add/)(const TKey&, const TValue&) | Adds key-value pair into container. |
| virtual void [Add](../icollection/add/)(const T&) | Adds element into collection. |
| [iterator](../ienumerable/iterator/) [begin](../ienumerable/begin/)() | Gets iterator pointing to the first element (if any) of the collection. This iterator can't be used to change a referenced object because [GetEnumerator()](../ienumerable/getenumerator/) returns a copy-object of T. |
| [const_iterator](../ienumerable/const_iterator/) [begin](../ienumerable/begin/)() const | Gets iterator pointing to the first element (if any) of the const-qualified instance of the collection. |
| [const_iterator](../ienumerable/const_iterator/) [cbegin](../ienumerable/cbegin/)() const | Gets iterator pointing to the first const-qualified element (if any) of the collection. |
| [const_iterator](../ienumerable/const_iterator/) [cend](../ienumerable/cend/)() const | Gets iterator pointing right after the last const-qualified element (if any) of the collection. |
| virtual void [Clear](../icollection/clear/)() | Deletes all elements from collection. |
| virtual **bool** [Contains](../icollection/contains/)(const T&) const | Checks if element is present in collection. |
| virtual **bool** [ContainsKey](../idictionary/containskey/)(const TKey&) const | Checks if container contains key. |
| virtual **bool** [ContainsKey](../ireadonlydictionary/containskey/)(const TKey&) const | Checks if container contains key. |
| void [CopyTo](../idictionary/copyto/)([ArrayPtr](../../system/arrayptr/)\<[KeyValuePair](../keyvaluepair/)\<TKey, TValue\>\>, int) override | Copies dictionary contents into existing array elements. |
| [const_reverse_iterator](./const_reverse_iterator/) [crbegin](./crbegin/)() const | Gets a reverse iterator to the last const-qualified element of collection (first in reverse). |
| [const_reverse_iterator](./const_reverse_iterator/) [crend](./crend/)() const | Gets a reverse iterator for a non-existent const-qualified element before the start of the collection. |
| [iterator](../ienumerable/iterator/) [end](../ienumerable/end/)() | Gets iterator pointing right after the last element (if any) of the collection. This iterator can't be used to change a referenced object because [GetEnumerator()](../ienumerable/getenumerator/) returns a copy-object of T. |
| [const_iterator](../ienumerable/const_iterator/) [end](../ienumerable/end/)() const | Gets iterator pointing right after the last element (if any) of the const-qualified instance of the collection. |
| virtual **bool** [Equals](../../system/object/equals/)([ptr](../../system/object/ptr/)) | Compares objects using C# [Object.Equals](../../system/object/equals/) semantics. |
| static std::enable_if\<[IsSmartPtr](../../system/issmartptr/)\<T1\>::value&&[IsSmartPtr](../../system/issmartptr/)\<T2\>::value, **bool**\>::type [Equals](../../system/object/equals/)(T1 const&, T2 const&) | Compares reference type objects in C# style. |
| static std::enable_if\<\![IsSmartPtr](../../system/issmartptr/)\<T1\>::value&&\![IsSmartPtr](../../system/issmartptr/)\<T2\>::value, **bool**\>::type [Equals](../../system/object/equals/)(T1 const&, T2 const&) | Compares value type objects in C# style. |
| static **bool** [Equals](../../system/object/equals/)(**float** const&, **float** const&) | Emulates C#-style floating point comparison where two NaNs are considered equal even though according to IEC 60559:1989 NaN is not equal to any value, including NaN. |
| static **bool** [Equals](../../system/object/equals/)(**double** const&, **double** const&) | Emulates C#-style floating point comparison where two NaNs are considered equal even though according to IEC 60559:1989 NaN is not equal to any value, including NaN. |
| virtual **bool** [FastCast](../../system/object/fastcast/)(const Details::FastRttiBase&, void \*\*) const | For internal purposes only. |
| int [get_Capacity](./get_capacity/)() const | Gets current list capacity. |
| virtual int [get_Count](../icollection/get_count/)() const | Gets number of elements in collection. |
| virtual **int32_t** [get_Count](../ireadonlycollection/get_count/)() const | Gets number of elements in collection. |
| **bool** [get_IsFixedSize](../idictionary/get_isfixedsize/)() const | Checks if collection size is fixed. |
| virtual **bool** [get_IsReadOnly](../icollection/get_isreadonly/)() const | Checks if collection is read only. |
| **bool** [get_IsSynchronized](../idictionary/get_issynchronized/)() const | Checks if container is thread-safe. |
| virtual [SharedPtr](../../system/sharedptr/)\<[IList](../ilist/)\<TKey\>\> [get_Keys](./get_keys/)() const | Accesses key collection. |
| [SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\> [get_SyncRoot](../icollection/get_syncroot/)() const | Gets the object the collection is being synchronized through. |
| virtual [SharedPtr](../../system/sharedptr/)\<[IList](../ilist/)\<TValue\>\> [get_Values](./get_values/)() const | Accesses value collection. |
| Detail::SmartPtrCounter \* [GetCounter](../../system/object/getcounter/)() | Gets reference counter data structure associated with the object. |
| [IEnumeratorPtr](./ienumeratorptr/) [GetEnumerator](./getenumerator/)() override | Gets enumerator iterating through current list. |
| virtual **int32_t** [GetHashCode](../../system/object/gethashcode/)() const | Analog of C# [Object.GetHashCode()](../../system/object/gethashcode/) method. Enables hashing of custom objects. |
| virtual const [TypeInfo](../../system/typeinfo/)& [GetType](../../system/object/gettype/)() const | Gets actual type of object. Analog of C# [System.Object.GetType()](../../system/object/gettype/) call. |
| virtual TValue [GetValueOrDefault](../idictionary/getvalueordefault/)(const TKey&) const | Returns value if found; or **Value()** otherwise. |
| virtual TValue [GetValueOrDefault](../idictionary/getvalueordefault/)(const TKey&, const TValue&) const | Returns value if found; or **defaultValue** otherwise. |
| virtual TValue [GetValueOrNull](../idictionary/getvalueornull/)(const TKey&) const | Returns value if found; or **null** otherwise, make sense only for reference types. |
|  [ICollection](../icollection/icollection/)() | Default constructor. |
|  [ICollection](../icollection/icollection/)(const [ICollection](../icollection/)&) | Copy constructor. |
|  [ICollection](../icollection/icollection/)([ICollection](../icollection/)&&) | Move constructor. |
| virtual TValue [idx_get](../idictionary/idx_get/)(const TKey&) const | Getter function. |
| virtual TValue [idx_get](../ireadonlydictionary/idx_get/)(const TKey&) const | Getter function. |
| virtual void [idx_set](../idictionary/idx_set/)(const TKey&, TValue) | Setter function. |
| int [IndexOfKey](./indexofkey/)(TKey) const | Looks for specific key. |
| int [IndexOfValue](./indexofvalue/)(TValue) const | Looks for specific value. |
| virtual **bool** [Is](../../system/object/is/)(const [TypeInfo](../../system/typeinfo/)&) const | Check if object represents an instance of type described by targetType. Analog of C# 'is' operator. |
| T [LINQ_Aggregate](../ienumerable/linq_aggregate/)(const [Func](../../system/func/)\<T, T, T\>&) | Applies an accumulator function over a sequence. |
| **bool** [LINQ_All](../ienumerable/linq_all/)(std::function\<**bool**(T)\>) | Determines whether all elements of a sequence satisfy a condition. |
| **bool** [LINQ_Any](../ienumerable/linq_any/)() | Determines whether a sequence contains any elements. |
| **bool** [LINQ_Any](../ienumerable/linq_any/)(std::function\<**bool**(T)\>) | Determines whether any element of a sequence exists or satisfies a condition. |
| T [LINQ_Average](../ienumerable/linq_average/)() | Computes the average of a sequence of numeric values. |
| ResultType [LINQ_Average](../ienumerable/linq_average/)(const [Func](../../system/func/)\<T, ResultType\>&) | Computes the average of a sequence of values that are obtained by invoking a transform function on each element of the input sequence. |
| ResultType [LINQ_Average](../ienumerable/linq_average/)(const [Func](../../system/func/)\<Source, ResultType\>&) |  |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../ienumerable/)\<ResultType\>\> [LINQ_Cast](../ienumerable/linq_cast/)() | Casts the elements to the specified type. |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../ienumerable/)\<Result\>\> [LINQ_Cast](../ienumerable/linq_cast/)() |  |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../ienumerable/)\<T\>\> [LINQ_Concat](../ienumerable/linq_concat/)([SharedPtr](../../system/sharedptr/)\<[IEnumerable](../ienumerable/)\<T\>\>) | Concatenates two sequences. |
| **bool** [LINQ_Contains](../ienumerable/linq_contains/)(T) | Determines if a sequence contains a specified value. |
| int [LINQ_Count](../ienumerable/linq_count/)() | Returns the number of elements in the sequence (calculated via direct counting). |
| int [LINQ_Count](../ienumerable/linq_count/)(const [Func](../../system/func/)\<T, **bool**\>&) | Returns the number of elements in the sequence that satisfy the specified condition. |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../ienumerable/)\<T\>\> [LINQ_Distinct](../ienumerable/linq_distinct/)() | Returns distinct elements from a sequence by using the default equality comparer to compare values. |
| T [LINQ_ElementAt](../ienumerable/linq_elementat/)(int) | Returns the element at a specified index in a sequence. |
| T [LINQ_ElementAtOrDefault](../ienumerable/linq_elementatordefault/)(int) | Returns the element at a specified index in a sequence. |
| T [LINQ_First](../ienumerable/linq_first/)() | Returns the first element of a sequence. |
| T [LINQ_First](../ienumerable/linq_first/)(const [Func](../../system/func/)\<T, **bool**\>&) | Returns the first element of a sequence that satisfy the specified condition. |
| T [LINQ_FirstOrDefault](../ienumerable/linq_firstordefault/)() | Returns the first element of a sequence, or a default value if the sequence is empty. |
| T [LINQ_FirstOrDefault](../ienumerable/linq_firstordefault/)(std::function\<**bool**(T)\>) | Returns the first element of the sequence that satisfies a condition or a default value if no such element is found. |
| [System::SharedPtr](../../system/sharedptr/)\<[IEnumerable](../ienumerable/)\<[System::SharedPtr](../../system/sharedptr/)\<[System::Linq::IGrouping](../../system.linq/igrouping/)\<Key, T\>\>\>\> [LINQ_GroupBy](../ienumerable/linq_groupby/)([System::Func](../../system/func/)\<T, Key\>) | Groups the elements of a sequence. |
| [System::SharedPtr](../../system/sharedptr/)\<[IEnumerable](../ienumerable/)\<[System::SharedPtr](../../system/sharedptr/)\<[System::Linq::IGrouping](../../system.linq/igrouping/)\<Key, Element\>\>\>\> [LINQ_GroupBy](../ienumerable/linq_groupby/)([System::Func](../../system/func/)\<T, Key\>, [System::Func](../../system/func/)\<T, Element\>) | Groups the elements of a sequence. |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../ienumerable/)\<[SharedPtr](../../system/sharedptr/)\<[System::Linq::IGrouping](../../system.linq/igrouping/)\<Key, Source\>\>\>\> [LINQ_GroupBy](../ienumerable/linq_groupby/)([System::Func](../../system/func/)\<Source, Key\>) |  |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../ienumerable/)\<[SharedPtr](../../system/sharedptr/)\<[System::Linq::IGrouping](../../system.linq/igrouping/)\<Key, Element\>\>\>\> [LINQ_GroupBy](../ienumerable/linq_groupby/)([System::Func](../../system/func/)\<Source, Key\>, [System::Func](../../system/func/)\<Source, Element\>) |  |
| T [LINQ_Last](../ienumerable/linq_last/)() | Returns the last element of a sequence. |
| T [LINQ_LastOrDefault](../ienumerable/linq_lastordefault/)() | Returns the last element of a sequence, or a default value if the sequence is empty. |
| T [LINQ_Max](../ienumerable/linq_max/)() | Returns maximal element of the sequence. |
| ResultType [LINQ_Max](../ienumerable/linq_max/)(const [Func](../../system/func/)\<T, ResultType\>&) | Invokes a transform function on each element of a generic sequence and returns the maximum resulting value. |
| ResultType [LINQ_Max](../ienumerable/linq_max/)(const [Func](../../system/func/)\<Source, ResultType\>&) |  |
| T [LINQ_Min](../ienumerable/linq_min/)() | Returns minimal element of the sequence. |
| ResultType [LINQ_Min](../ienumerable/linq_min/)(const [Func](../../system/func/)\<T, ResultType\>&) | Invokes a transform function on each element of a generic sequence and returns the minimum resulting value. |
| ResultType [LINQ_Min](../ienumerable/linq_min/)(const [Func](../../system/func/)\<Source, ResultType\>&) |  |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../ienumerable/)\<ResultType\>\> [LINQ_OfType](../ienumerable/linq_oftype/)() | Filters the elements of the sequence based on the specified type. |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../ienumerable/)\<Result\>\> [LINQ_OfType](../ienumerable/linq_oftype/)() |  |
| [SharedPtr](../../system/sharedptr/)\<[Linq::IOrderedEnumerable](../../system.linq/iorderedenumerable/)\<T\>\> [LINQ_OrderBy](../ienumerable/linq_orderby/)(const [Func](../../system/func/)\<T, Key\>&) | Sorts the elements of a sequence in ascending order according to the key values selected by keySelector. |
| [SharedPtr](../../system/sharedptr/)\<[Linq::IOrderedEnumerable](../../system.linq/iorderedenumerable/)\<Source\>\> [LINQ_OrderBy](../ienumerable/linq_orderby/)(const [Func](../../system/func/)\<Source, Key\>&) |  |
| [SharedPtr](../../system/sharedptr/)\<[Linq::IOrderedEnumerable](../../system.linq/iorderedenumerable/)\<T\>\> [LINQ_OrderByDescending](../ienumerable/linq_orderbydescending/)(const [Func](../../system/func/)\<T, Key\>&) | Sorts the elements of a sequence in descending order according to the key values selected by keySelector. |
| [SharedPtr](../../system/sharedptr/)\<[Linq::IOrderedEnumerable](../../system.linq/iorderedenumerable/)\<Source\>\> [LINQ_OrderByDescending](../ienumerable/linq_orderbydescending/)(const [Func](../../system/func/)\<Source, Key\>&) |  |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../ienumerable/)\<T\>\> [LINQ_Reverse](../ienumerable/linq_reverse/)() | Inverts the order of the elements in a sequence. |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../ienumerable/)\<ResultType\>\> [LINQ_Select](../ienumerable/linq_select/)(const [Func](../../system/func/)\<T, ResultType\>&) | Transforms elements of a sequence. |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../ienumerable/)\<ResultType\>\> [LINQ_Select](../ienumerable/linq_select/)(const [Func](../../system/func/)\<T, **int32_t**, ResultType\>&) | Transforms each element of a sequence into a new form by incorporating the element's index. |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../ienumerable/)\<Result\>\> [LINQ_Select](../ienumerable/linq_select/)(const [Func](../../system/func/)\<Source, Result\>&) |  |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../ienumerable/)\<Result\>\> [LINQ_Select](../ienumerable/linq_select/)(const [Func](../../system/func/)\<Source, **int32_t**, Result\>&) |  |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../ienumerable/)\<ResultType\>\> [LINQ_SelectMany](../ienumerable/linq_selectmany/)(const [Func](../../system/func/)\<T, [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../ienumerable/)\<ResultType\>\>\>&) | Projects each element of a sequence and combines the resulting sequences into one sequence. |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../ienumerable/)\<Result\>\> [LINQ_SelectMany](../ienumerable/linq_selectmany/)(const [Func](../../system/func/)\<Source, [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../ienumerable/)\<Result\>\>\>&) |  |
| **bool** [LINQ_SequenceEqual](../ienumerable/linq_sequenceequal/)([SharedPtr](../../system/sharedptr/)\<[IEnumerable](../ienumerable/)\<T\>\>, const [SharedPtr](../../system/sharedptr/)\<[IEqualityComparer](../iequalitycomparer/)\<T\>\>&) | Compares two sequences. |
| **bool** [LINQ_SequenceEqual](../ienumerable/linq_sequenceequal/)([SharedPtr](../../system/sharedptr/)\<[IEnumerable](../ienumerable/)\<T\>\>) | Compares two sequences. |
| T [LINQ_Single](../ienumerable/linq_single/)() | Returns the single elemet of the sequence and throws an exception if there are zero or more than one element. |
| T [LINQ_Single](../ienumerable/linq_single/)(const [Func](../../system/func/)\<T, **bool**\>&) | Returns the single elemet of the sequence that satisfies a condition and throws an exception if there are zero or more than one such elements. |
| T [LINQ_SingleOrDefault](../ienumerable/linq_singleordefault/)() | Returns the single elemet of the sequence or default value if there are zero or more than one element. |
| T [LINQ_SingleOrDefault](../ienumerable/linq_singleordefault/)(const [Func](../../system/func/)\<T, **bool**\>&) | Returns the single elemet of the sequence that satisfies a condition or default value if there are zero or more than one such elements. |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../ienumerable/)\<T\>\> [LINQ_Skip](../ienumerable/linq_skip/)(**int32_t**) | Skip a specified number of contiguous elements from the start of a sequence and returns rest. |
| T [LINQ_Sum](../ienumerable/linq_sum/)() | Computes the sum of all elelments in the sequence. |
| ResultType [LINQ_Sum](../ienumerable/linq_sum/)(const [Func](../../system/func/)\<T, ResultType\>&) | Computes the sum of all elelments in the sequence. |
| ResultType [LINQ_Sum](../ienumerable/linq_sum/)(const [Func](../../system/func/)\<Source, ResultType\>&) |  |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../ienumerable/)\<T\>\> [LINQ_Take](../ienumerable/linq_take/)(**int32_t**) | Returns a specified number of contiguous elements from the start of a sequence. |
| [System::ArrayPtr](../../system/arrayptr/)\<T\> [LINQ_ToArray](../ienumerable/linq_toarray/)() | Creates an array from a sequence. |
| [SharedPtr](../../system/sharedptr/)\<[List](../list/)\<T\>\> [LINQ_ToList](../ienumerable/linq_tolist/)() | Creates a List\<T\> from a sequence. |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../ienumerable/)\<T\>\> [LINQ_Where](../ienumerable/linq_where/)(std::function\<**bool**(T)\>) | Filters a sequence based on the specified predicate. |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../ienumerable/)\<TResult\>\> [LINQ_Zip](../ienumerable/linq_zip/)([SharedPtr](../../system/sharedptr/)\<[IEnumerable](../ienumerable/)\<TSecond\>\>, const [Func](../../system/func/)\<T, TSecond, TResult\>&) | Applies a specified function to the corresponding elements of two sequences, producing a sequence of the results. |
| [SharedPtr](../../system/sharedptr/)\<[IEnumerable](../ienumerable/)\<TResult\>\> [LINQ_Zip](../ienumerable/linq_zip/)([SharedPtr](../../system/sharedptr/)\<[IEnumerable](../ienumerable/)\<TSecond\>\>, const [Func](../../system/func/)\<TFirst, TSecond, TResult\>&) |  |
| void [Lock](../../system/object/lock/)() | Implements C# lock() statement locking. Call directly or use [LockContext](../../system/lockcontext/) sentry object. |
| virtual [ptr](../../system/object/ptr/) [MemberwiseClone](../../system/object/memberwiseclone/)() const | Analog of C# [Object.MemberwiseClone()](../../system/object/memberwiseclone/) method. Enables cloning custom types. |
|  [Object](../../system/object/object/)() | Creates object. Initializes all internal data structures. |
|  [Object](../../system/object/object/)([Object](../../system/object/) const&) | Copy constructor. Doesn't copy anything, really, just initializes new object and enables copy constructing subclasses. |
| [ICollection](../icollection/)& [operator=](../icollection/operator_equal/)([ICollection](../icollection/)&&) | Move assignment operator. |
| [ICollection](../icollection/)& [operator=](../icollection/operator_equal/)(const [ICollection](../icollection/)&) | Move assignment operator. |
| [Object](../../system/object/)& [operator=](../../system/object/operator_equal/)([Object](../../system/object/) const&) | Assignment operator. Doesn't copy anything, really, just initializes new object and enables copy constructing subclasses. |
| [reverse_iterator](./reverse_iterator/) [rbegin](./rbegin/)() | Gets a reverse iterator to the last element of collection (first in reverse). |
| [const_reverse_iterator](./const_reverse_iterator/) [rbegin](./rbegin/)() const | Gets a reverse iterator to the last element of the const-qualified collection (first in reverse). |
| static **bool** [ReferenceEquals](../../system/object/referenceequals/)([ptr](../../system/object/ptr/) const&, [ptr](../../system/object/ptr/) const&) | Compares objects by reference. |
| static std::enable_if\<\![IsSmartPtr](../../system/issmartptr/)\<T\>::value, **bool**\>::type [ReferenceEquals](../../system/object/referenceequals/)(T const&, T const&) | Compares objects by reference. |
| static std::enable_if\<\![IsSmartPtr](../../system/issmartptr/)\<T\>::value, **bool**\>::type [ReferenceEquals](../../system/object/referenceequals/)(T const&, std::nullptr_t) | Reference-compares value type object with nullptr. |
| **bool** [ReferenceEquals](../../system/object/referenceequals/)([String](../../system/string/) const&, std::nullptr_t) | Specialization of [Object::ReferenceEquals](../../system/object/referenceequals/) for case of string and nullptr. |
| **bool** [ReferenceEquals](../../system/object/referenceequals/)([String](../../system/string/) const&, [String](../../system/string/) const&) | Specialization of [Object::ReferenceEquals](../../system/object/referenceequals/) for case of strings. |
| virtual **bool** [Remove](../idictionary/remove/)(const TKey&) | Removes key from container. |
| virtual **bool** [Remove](../icollection/remove/)(const T&) | Deletes element from collection. |
| void [RemoveAt](./removeat/)(int) | Removes item at specified position. |
| int [RemovedSharedRefs](../../system/object/removedsharedrefs/)(int) | Decreases shared reference count by specified value. |
| [reverse_iterator](./reverse_iterator/) [rend](./rend/)() | Gets a reverse iterator for a non-existent element before the start of the collection. |
| [const_reverse_iterator](./const_reverse_iterator/) [rend](./rend/)() const | Gets a reverse iterator for a non-existent element before the start of the const-qualified collection. |
| void [set_Capacity](./set_capacity/)(int) | Sets current list capacity. |
| virtual void [SetTemplateWeakPtr](../../system/object/settemplateweakptr/)(**uint32_t**) | Set n'th template argument a weak pointer (rather than shared). Allows switching pointers in containers to weak mode. |
| int [SharedCount](../../system/object/sharedcount/)() const | Gets current value of shared reference counter. |
| [Object](../../system/object/) \* [SharedRefAdded](../../system/object/sharedrefadded/)() | Increments shared reference count. Shouldn't be called directly; instead, use smart pointers or ThisProtector. |
| int [SharedRefRemovedSafe](../../system/object/sharedrefremovedsafe/)() | Decrements and returns shared reference count. Shouldn't be called directly; instead, use smart pointers or ThisProtector. |
|  [SortedList](./sortedlist/)() | Constructs empty list. |
|  [SortedList](./sortedlist/)(const [SharedPtr](../../system/sharedptr/)\<[IComparer](../icomparer/)\<TKey\>\>&) | Constructs empty list. |
|  [SortedList](./sortedlist/)(const [SharedPtr](../../system/sharedptr/)\<[IDictionary](../idictionary/)\<TKey, TValue\>\>&) | Copy constructor. |
|  [SortedList](./sortedlist/)(const [map_t](./map_t/)&) | Copy constructor. |
|  [SortedList](./sortedlist/)(int) | Constructs empty list. |
| virtual [String](../../system/string/) [ToString](../../system/object/tostring/)() const | Analog of C# [Object.ToString()](../../system/object/tostring/) method. Enables converting custom objects to string. |
| virtual **bool** [TryGetValue](../idictionary/trygetvalue/)(const TKey&, TValue&) const | Looks for value and retreives it if found. |
| virtual **bool** [TryGetValue](../ireadonlydictionary/trygetvalue/)(const TKey&, TValue&) const | Looks for value and retreives it if found. |
| static const [TypeInfo](../../system/typeinfo/)& [Type](../../system/object/type/)() | Implements C# typeof([System.Object](../../system/object/)) construct. |
| void [Unlock](../../system/object/unlock/)() | Implements C# lock() statement unlocking. Call directly or use [LockContext](../../system/lockcontext/) sentry object. |
| virtual [virtualized_iterator](../ienumerable/virtualized_iterator/) \* [virtualizeBeginConstIterator](../ienumerable/virtualizebeginconstiterator/)() const | Gets the implementation of begin const iterator for the current container. |
| virtual [virtualized_iterator](../ienumerable/virtualized_iterator/) \* [virtualizeBeginIterator](../ienumerable/virtualizebeginiterator/)() | Gets the implementation of begin iterator for the current container. |
| virtual [virtualized_iterator](../ienumerable/virtualized_iterator/) \* [virtualizeEndConstIterator](../ienumerable/virtualizeendconstiterator/)() const | Gets the implementation of end const iterator for the current container. |
| virtual [virtualized_iterator](../ienumerable/virtualized_iterator/) \* [virtualizeEndIterator](../ienumerable/virtualizeenditerator/)() | Gets the implementation of end iterator for the current container. |
| Detail::SmartPtrCounter \* [WeakRefAdded](../../system/object/weakrefadded/)() | Increments weak reference count. Shouldn't be called directly; instead, use smart pointers or ThisProtector. |
| void [WeakRefRemoved](../../system/object/weakrefremoved/)() | Decrements weak reference count. Shouldn't be called directly; instead, use smart pointers or ThisProtector. |
| virtual  [~ICollection](../icollection/~icollection/)() | Destructor. |
| virtual  [~Object](../../system/object/~object/)() | Destroys object. Frees all internal data structures. |
## Typedefs

| Typedef | Description |
| --- | --- |
| [KeyCollection](./keycollection/) | Key collection type. |
| [ValueCollection](./valuecollection/) | Value collection type. |
| [map_t](./map_t/) | Underlying data type. |
| [this_t](./this_t/) | This type. |
| [Ptr](./ptr/) | Pointer type. |
| [KVPair](./kvpair/) | Key value pair type. |
| [IEnumerablePtr](./ienumerableptr/) | Collection of same pairs type. |
| [IEnumeratorPtr](./ienumeratorptr/) | **Enumerator** type. |
| [iterator](./iterator/) | Iterator type. |
| [const_iterator](./const_iterator/) | Const iterator type. |
| [reverse_iterator](./reverse_iterator/) | Reverse iterator type. |
| [const_reverse_iterator](./const_reverse_iterator/) | Const reverse iterator type. |

## See Also

* Class [SortedListHelper](../sortedlisthelper/)
* Class [BaseDictionary](../basedictionary/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Slides](../../)