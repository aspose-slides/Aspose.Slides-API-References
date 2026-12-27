---
title: MulticastDelegate< ReturnType(ArgumentTypes...)>
second_title: Aspose.Slides for C++ API Reference
description: "Represents a collection of delegates. This type should be allocated on stack and passed to functions by value or by reference. Never use System::SmartPtr class to manage objects of this type."
type: docs
weight: 1145
url: /system/multicastdelegate_tmpl_returntype_lbrace_argumenttypes_dots_rbrace__end_tmpl/
---
## MulticastDelegate\< ReturnType(ArgumentTypes...)\> class


Represents a collection of delegates. This type should be allocated on stack and passed to functions by value or by reference. Never use [System::SmartPtr](../smartptr/) class to manage objects of this type.

```cpp
template<class ReturnType,class...>class MulticastDelegate< ReturnType(ArgumentTypes...)> : public System::Details::DelegateHoldingVariables
```


### Template parameters

| Parameter | Description |
| --- | --- |
| ReturnType | Return type of the invokable entities pointed to by each delegate in the collection |
| ArgumentTypes | Argument list of the invokable entities pointed to by each delegate in the collection <pre><code>#include&nbsp;&quot;system/multicast_delegate.h&quot;<br>#include&nbsp;&lt;iostream&gt;<br><br>int&nbsp;main()<br>{<br>&nbsp;&nbsp;//&nbsp;Create&nbsp;an&nbsp;instance&nbsp;of&nbsp;MulticastDelegate.<br>&nbsp;&nbsp;System::MulticastDelegate&lt;void(float,&nbsp;float)&gt;&nbsp;operations;<br><br>&nbsp;&nbsp;//&nbsp;Print&nbsp;the&nbsp;sum&nbsp;of&nbsp;two&nbsp;numbers.<br>&nbsp;&nbsp;operations.connect(std::function&lt;void(float,&nbsp;float)&gt;([](float&nbsp;a,&nbsp;float&nbsp;b)&nbsp;-&gt;&nbsp;void<br>&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;std::cout&nbsp;&lt;&lt;&nbsp;a&nbsp;&lt;&lt;&nbsp;&quot;&nbsp;+&nbsp;&quot;&nbsp;&lt;&lt;&nbsp;b&nbsp;&lt;&lt;&nbsp;&quot;&nbsp;=&nbsp;&quot;&nbsp;&lt;&lt;&nbsp;a&nbsp;+&nbsp;b&nbsp;&lt;&lt;&nbsp;std::endl;<br>&nbsp;&nbsp;}));<br><br>&nbsp;&nbsp;//&nbsp;Print&nbsp;the&nbsp;sub&nbsp;of&nbsp;two&nbsp;numbers.<br>&nbsp;&nbsp;operations.connect(std::function&lt;void(float,&nbsp;float)&gt;([](float&nbsp;a,&nbsp;float&nbsp;b)&nbsp;-&gt;&nbsp;void<br>&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;std::cout&nbsp;&lt;&lt;&nbsp;a&nbsp;&lt;&lt;&nbsp;&quot;&nbsp;-&nbsp;&quot;&nbsp;&lt;&lt;&nbsp;b&nbsp;&lt;&lt;&nbsp;&quot;&nbsp;=&nbsp;&quot;&nbsp;&lt;&lt;&nbsp;a&nbsp;-&nbsp;b&nbsp;&lt;&lt;&nbsp;std::endl;<br>&nbsp;&nbsp;}));<br><br>&nbsp;&nbsp;//&nbsp;Print&nbsp;the&nbsp;mul&nbsp;of&nbsp;two&nbsp;numbers.<br>&nbsp;&nbsp;operations.connect(std::function&lt;void(float,&nbsp;float)&gt;([](float&nbsp;a,&nbsp;float&nbsp;b)&nbsp;-&gt;&nbsp;void<br>&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;std::cout&nbsp;&lt;&lt;&nbsp;a&nbsp;&lt;&lt;&nbsp;&quot;&nbsp;*&nbsp;&quot;&nbsp;&lt;&lt;&nbsp;b&nbsp;&lt;&lt;&nbsp;&quot;&nbsp;=&nbsp;&quot;&nbsp;&lt;&lt;&nbsp;a&nbsp;*&nbsp;b&nbsp;&lt;&lt;&nbsp;std::endl;<br>&nbsp;&nbsp;}));<br><br>&nbsp;&nbsp;//&nbsp;Print&nbsp;the&nbsp;div&nbsp;of&nbsp;two&nbsp;numbers.<br>&nbsp;&nbsp;operations.connect(std::function&lt;void(float,&nbsp;float)&gt;([](float&nbsp;a,&nbsp;float&nbsp;b)&nbsp;-&gt;&nbsp;void<br>&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;std::cout&nbsp;&lt;&lt;&nbsp;a&nbsp;&lt;&lt;&nbsp;&quot;&nbsp;/&nbsp;&quot;&nbsp;&lt;&lt;&nbsp;b&nbsp;&lt;&lt;&nbsp;&quot;&nbsp;=&nbsp;&quot;&nbsp;&lt;&lt;&nbsp;a&nbsp;/&nbsp;b&nbsp;&lt;&lt;&nbsp;std::endl;<br>&nbsp;&nbsp;}));<br><br>&nbsp;&nbsp;//&nbsp;Call&nbsp;all&nbsp;operations&nbsp;with&nbsp;two&nbsp;numbers.<br>&nbsp;&nbsp;operations(10.0f,&nbsp;2.0f);<br><br>&nbsp;&nbsp;return&nbsp;0;<br>}<br>/*<br>This&nbsp;code&nbsp;example&nbsp;produces&nbsp;the&nbsp;following&nbsp;output:<br>10&nbsp;+&nbsp;2&nbsp;=&nbsp;12<br>10&nbsp;-&nbsp;2&nbsp;=&nbsp;8<br>10&nbsp;*&nbsp;2&nbsp;=&nbsp;20<br>10&nbsp;/&nbsp;2&nbsp;=&nbsp;5<br>*/</code></pre> |
## Methods

| Method | Description |
| --- | --- |
| [SharedPtr](../sharedptr/)\<[IAsyncResult](../iasyncresult/)\> [BeginInvoke](./begininvoke/)(ArgumentTypes..., const [AsyncCallback](../asynccallback/)&, const CallbackArgumentType&) | NOT IMPLEMENTED. |
| [MulticastDelegate](./multicastdelegate/)& [connect](./connect/)([Callback](./callback/)) | Adds the specified delegate to the collection. |
| [MulticastDelegate](./multicastdelegate/)& [connect](./connect/)(std::function\<R(Args...)\>) | Adds the specified function object to the delegate collection. The function object is converted to the Callback delegate type before being added to the collection. |
| [MulticastDelegate](./multicastdelegate/)& [connect](./connect/)([MulticastDelegate](./multicastdelegate/)&) | Adds the specified MulticastDelegate object to the delegate collection. |
| [MulticastDelegate](./multicastdelegate/)& [connect](./connect/)(T&&) | Adds the delegates of the specified temporary MulticastDelegate object to the delegate collection. Allows connecting the result of a cast to the event's delegate type, e.g. connect(static_cast\<Handler\>(lambda)), which is what C# code like 'event += ((a, b) =\> ...)' is translated to. |
| [MulticastDelegate](./multicastdelegate/)& [connect](./connect/)(MemberType ClassType::\*, ClassType \*) | Adds the specified non-static method of the specified object to the delegate collection. |
| [MulticastDelegate](./multicastdelegate/)& [connect](./connect/)(MemberType ClassType::\*, const [SharedPtr](../sharedptr/)\<ClassType\>&) | Adds the specified non-static method of the specified object to the delegate collection. |
| [MulticastDelegate](./multicastdelegate/)& [disconnect](./disconnect/)([Callback](./callback/)) | Removes the specified delegate from the delegate collection. |
| [MulticastDelegate](./multicastdelegate/)& [disconnect](./disconnect/)(MemberType ClassType::\*, ClassType \*) | Removes the specified non-static method of the specified object from the delegate collection. |
| [MulticastDelegate](./multicastdelegate/)& [disconnect](./disconnect/)(MemberType ClassType::\*, const [SharedPtr](../sharedptr/)\<ClassType\>&) | Removes the specified non-static method of the specified object from the delegate collection. |
| [MulticastDelegate](./multicastdelegate/)& [disconnect](./disconnect/)([MulticastDelegate](./multicastdelegate/)&) | Removes the specified MulticastDelegate object from the delegate collection. |
| [MulticastDelegate](./multicastdelegate/)& [disconnect](./disconnect/)(T&&) | Removes the delegates of the specified temporary MulticastDelegate object from the delegate collection. |
| [MulticastDelegate](./multicastdelegate/)& [disconnect_all_slots](./disconnect_all_slots/)() | Removes all delegates from the delegate collection. |
| **bool** [empty](./empty/)() const | Determines whether the delegate collection is empty. |
| ReturnType [EndInvoke](./endinvoke/)(const [SharedPtr](../sharedptr/)\<[IAsyncResult](../iasyncresult/)\>&) | NOT IMPLEMENTED. |
| **bool** [Equals](./equals/)(const [MulticastDelegate](./multicastdelegate/)&) |  |
| int [GetHashCode](./gethashcode/)() const |  |
| const [TypeInfo](../typeinfo/)& [GetType](./gettype/)() const |  |
| ReturnType [invoke](./invoke/)(ArgumentTypes...) const | Invokes all delegates currently present in the delegates collection. Delegates are invoked in the same order as they were added to the collection. The method blocks while the delegates are executed. |
| **bool** [IsNull](./isnull/)() const | Determines whether the delegate collection is empty. |
|  [MulticastDelegate](./multicastdelegate/)() | Constructs an empty collection. |
|  [MulticastDelegate](./multicastdelegate/)(std::nullptr_t) | Equivalent to defalt constructor. |
|  [MulticastDelegate](./multicastdelegate/)(const MulticastDelegate&) | Performs a shallow copy of the delegate collection. |
|  [MulticastDelegate](./multicastdelegate/)(MulticastDelegate&&) | Moving constructor. |
|  [MulticastDelegate](./multicastdelegate/)([Callback](./callback/)&&) | Constructs an instance and puts the specified delegate to the delegates collection. |
|  [MulticastDelegate](./multicastdelegate/)(T) | Constructs an instance and puts the specified value to the delegates collection. |
|  [MulticastDelegate](./multicastdelegate/)(std::function\<ReturnType(ArgumentTypes...)\>) | Constructs an instance and puts the specified value to the delegates collection. |
|  [MulticastDelegate](./multicastdelegate/)(F&&) | Constructs an instance and puts the specified callable to the delegates collection. Accepts lambdas, functors, and any callable convertible to std::function\<ReturnType(ArgumentTypes...)\>. |
| **bool** [operator!=](./operator_not_equal/)(const std::nullptr_t&) const | Determines whether the delegate collection is not empty. |
| **bool** [operator!=](./operator_not_equal/)(const [MulticastDelegate](./multicastdelegate/)&) const | Determines whether two instances of MulticastDelegate - the current object and the specified object - are inequal. |
| ReturnType [operator()](./operator_call/)(ArgumentTypes...) const | Invokes all delegates currently present in the delegates collection. Delegates are invoked in the same order as they were added to the collection. The operator blocks while the delegates are executed. |
| [MulticastDelegate](./multicastdelegate/)& [operator+=](./operator_plus_equal/)([Callback](./callback/)) | Adds the specified delegate to the collection. |
| [MulticastDelegate](./multicastdelegate/)& [operator-=](./operator_minus_equal/)([Callback](./callback/)) | Removes the specified delegate from the delegate collection. |
| [MulticastDelegate](./multicastdelegate/)& [operator=](./operator_equal/)(const [MulticastDelegate](./multicastdelegate/)&) | Assigns the collection of delegates represented by the specified object to the current object. As a result both objects point to the same collection of delegates. |
| [MulticastDelegate](./multicastdelegate/)& [operator=](./operator_equal/)([MulticastDelegate](./multicastdelegate/)&&) | Moving assignment operator. |
| **bool** [operator==](./operator_equal_equal/)(const std::nullptr_t&) const | Determines whether the delegate collection is empty. |
| **bool** [operator==](./operator_equal_equal/)(const [MulticastDelegate](./multicastdelegate/)&) const | Determines whether two instances of MulticastDelegate - the current object and the specified object - are equal. |
| void [remove_empty_callbacks](./remove_empty_callbacks/)() const | Cleans out contained callbacks that are empty (not actually calling anything). |
| [String](../string/) [ToString](./tostring/)() const |  |
| static const [TypeInfo](../typeinfo/)& [Type](./type/)() | Returns a reference to the [TypeInfo](../typeinfo/) object representing the MulticastDelegate class type information. |
|  [~MulticastDelegate](./~multicastdelegate/)() | Destructor. |
## Typedefs

| Typedef | Description |
| --- | --- |
| [Callback](./callback/) | The type of the delegates represented by the MulticastDelegate class. |
| [Function](./function/) | The type of the function related to delegate signature. |

## See Also

* Namespace [System](../)
* Library [Aspose.Slides](../../)