---
title: ThrowHelper
second_title: Aspose.Slides for C++ API Reference
description: ThrowHelper class
type: docs
weight: 352
url: /system.text.json/throwhelper/
---
## ThrowHelper class




```cpp
class ThrowHelper
```

## Methods

| Method | Description |
| --- | --- |
| static void [AddJsonExceptionInformation](./addjsonexceptioninformation/)([ReadStack](../readstack/)&, [Utf8JsonReader](../utf8jsonreader/)&, [JsonException](../jsonexception/)) |  |
| static void [AddJsonExceptionInformation](./addjsonexceptioninformation/)([WriteStack](../writestack/)&, [JsonException](../jsonexception/)) |  |
| static **bool** [AppendMissingProperty](./appendmissingproperty/)([System::SharedPtr](../../system/sharedptr/)\<[StringBuilder](../../system.text/stringbuilder/)\>, [String](../../system/string/)) |  |
| static [ArgumentException](../../system/argumentexception/) [GetArgumentException_ReadInvalidUTF16](./getargumentexception_readinvalidutf16/)([EncoderFallbackException](../../system.text/encoderfallbackexception/)) |  |
| static [InvalidOperationException](../../system/invalidoperationexception/) [GetInvalidOperationException](./getinvalidoperationexception/)([String](../../system/string/), [Exception](../../system/exception/)) |  |
| static [InvalidOperationException](../../system/invalidoperationexception/) [GetInvalidOperationException](./getinvalidoperationexception/)([ExceptionResource](../exceptionresource/), **int32_t**, **int32_t**, **uint8_t**, [JsonTokenType](../jsontokentype/)) |  |
| static [InvalidOperationException](../../system/invalidoperationexception/) [GetInvalidOperationException_ExpectedArray](./getinvalidoperationexception_expectedarray/)([JsonTokenType](../jsontokentype/)) |  |
| static [InvalidOperationException](../../system/invalidoperationexception/) [GetInvalidOperationException_ExpectedObject](./getinvalidoperationexception_expectedobject/)([JsonTokenType](../jsontokentype/)) |  |
| static [Exception](../../system/exception/) [GetInvalidOperationException_NoMetadataForTypeProperties](./getinvalidoperationexception_nometadatafortypeproperties/)([System::SharedPtr](../../system/sharedptr/)\<[Serialization::Metadata::IJsonTypeInfoResolver](../../system.text.json.serialization.metadata/ijsontypeinforesolver/)\>, const [TypeInfo](../../system/typeinfo/)&) |  |
| static [InvalidOperationException](../../system/invalidoperationexception/) [GetInvalidOperationException_ReadInvalidUTF8](./getinvalidoperationexception_readinvalidutf8/)([DecoderFallbackException](../../system.text/decoderfallbackexception/)) |  |
| static [InvalidOperationException](../../system/invalidoperationexception/) [GetJsonElementWrongTypeException](./getjsonelementwrongtypeexception/)([JsonValueKind](../jsonvaluekind/), [JsonValueKind](../jsonvaluekind/)) |  |
| static [InvalidOperationException](../../system/invalidoperationexception/) [GetJsonElementWrongTypeException](./getjsonelementwrongtypeexception/)([String](../../system/string/), [JsonValueKind](../jsonvaluekind/)) |  |
| static [JsonException](../jsonexception/) [GetJsonReaderException](./getjsonreaderexception/)([Utf8JsonReader](../utf8jsonreader/)&, [ExceptionResource](../exceptionresource/), **uint8_t**, [ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| static [NotSupportedException](../../system/notsupportedexception/) [GetNotSupportedException_AmbiguousMetadataForType](./getnotsupportedexception_ambiguousmetadatafortype/)(const [TypeInfo](../../system/typeinfo/)&, const [TypeInfo](../../system/typeinfo/)&, const [TypeInfo](../../system/typeinfo/)&) |  |
| static [String](../../system/string/) [GetPrintableString](./getprintablestring/)(**uint8_t**) |  |
| static void [ReThrowWithPath](./rethrowwithpath/)([ReadStack](../readstack/)&, [JsonReaderException](../jsonreaderexception/)) |  |
| static void [ReThrowWithPath](./rethrowwithpath/)([ReadStack](../readstack/)&, [Utf8JsonReader](../utf8jsonreader/)&, [Exception](../../system/exception/)) |  |
| static void [ReThrowWithPath](./rethrowwithpath/)([WriteStack](../writestack/)&, [Exception](../../system/exception/)) |  |
| static void [ThrowArgumentException](./throwargumentexception/)([String](../../system/string/)) |  |
| static void [ThrowArgumentException](./throwargumentexception/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| static void [ThrowArgumentException](./throwargumentexception/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>) |  |
| static void [ThrowArgumentException](./throwargumentexception/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>, [ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| static void [ThrowArgumentException](./throwargumentexception/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>, [ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>) |  |
| static void [ThrowArgumentException_CannotSerializeInvalidType](./throwargumentexception_cannotserializeinvalidtype/)([String](../../system/string/), const [TypeInfo](../../system/typeinfo/)&, const [TypeInfo](../../system/typeinfo/)&, [String](../../system/string/)) |  |
| static void [ThrowArgumentException_DeserializeWrongType](./throwargumentexception_deserializewrongtype/)(const [TypeInfo](../../system/typeinfo/)&, [System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>) |  |
| static void [ThrowArgumentException_DestinationTooShort](./throwargumentexception_destinationtooshort/)() |  |
| static void [ThrowArgumentException_InvalidOffLen](./throwargumentexception_invalidofflen/)() |  |
| static void [ThrowArgumentException_InvalidUTF16](./throwargumentexception_invalidutf16/)(**int32_t**) |  |
| static void [ThrowArgumentException_InvalidUTF8](./throwargumentexception_invalidutf8/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| static void [ThrowArgumentException_JsonPolymorphismOptionsAssociatedWithDifferentJsonTypeInfo](./throwargumentexception_jsonpolymorphismoptionsassociatedwithdifferentjsontypeinfo/)([String](../../system/string/)) |  |
| static void [ThrowArgumentException_NodeValueNotAllowed](./throwargumentexception_nodevaluenotallowed/)([String](../../system/string/)) |  |
| static void [ThrowArgumentException_PropertyNameTooLarge](./throwargumentexception_propertynametoolarge/)(**int32_t**) |  |
| static void [ThrowArgumentException_SerializerDoesNotSupportComments](./throwargumentexception_serializerdoesnotsupportcomments/)([String](../../system/string/)) |  |
| static void [ThrowArgumentException_ValueNotSupported](./throwargumentexception_valuenotsupported/)() |  |
| static void [ThrowArgumentException_ValueTooLarge](./throwargumentexception_valuetoolarge/)(**int64_t**) |  |
| static void [ThrowArgumentNullException](./throwargumentnullexception/)([ExceptionArgument](../../system/exceptionargument/)) |  |
| static void [ThrowArgumentNullException](./throwargumentnullexception/)([String](../../system/string/)) |  |
| static void [ThrowArgumentOutOfRangeException_CommentEnumMustBeInRange](./throwargumentoutofrangeexception_commentenummustbeinrange/)([String](../../system/string/)) |  |
| static void [ThrowArgumentOutOfRangeException_IndentCharacter](./throwargumentoutofrangeexception_indentcharacter/)([String](../../system/string/)) |  |
| static void [ThrowArgumentOutOfRangeException_IndentSize](./throwargumentoutofrangeexception_indentsize/)([String](../../system/string/), **int32_t**, **int32_t**) |  |
| static void [ThrowArgumentOutOfRangeException_JsonNumberExponentTooLarge](./throwargumentoutofrangeexception_jsonnumberexponenttoolarge/)([String](../../system/string/)) |  |
| static void [ThrowArgumentOutOfRangeException_MaxDepthMustBePositive](./throwargumentoutofrangeexception_maxdepthmustbepositive/)([String](../../system/string/)) |  |
| static void [ThrowArgumentOutOfRangeException_NeedNonNegNum](./throwargumentoutofrangeexception_neednonnegnum/)([String](../../system/string/)) |  |
| static void [ThrowArgumentOutOfRangeException_NewLine](./throwargumentoutofrangeexception_newline/)([String](../../system/string/)) |  |
| static void [ThrowFormatException](./throwformatexception/)() |  |
| static void [ThrowFormatException](./throwformatexception/)([NumericType](../numerictype/)) |  |
| static void [ThrowFormatException](./throwformatexception/)([DataType](../datatype/)) |  |
|  [ThrowHelper](./throwhelper/)() |  |
| static void [ThrowInvalidCastException_DeserializeUnableToAssignValue](./throwinvalidcastexception_deserializeunabletoassignvalue/)(const [TypeInfo](../../system/typeinfo/)&, const [TypeInfo](../../system/typeinfo/)&) |  |
| static void [ThrowInvalidOperationException](./throwinvalidoperationexception/)(**int32_t**, **int32_t**) |  |
| static void [ThrowInvalidOperationException](./throwinvalidoperationexception/)([String](../../system/string/)) |  |
| static void [ThrowInvalidOperationException](./throwinvalidoperationexception/)([ExceptionResource](../exceptionresource/), **int32_t**, **int32_t**, **uint8_t**, [JsonTokenType](../jsontokentype/)) |  |
| static void [ThrowInvalidOperationException_CannotMixEncodings](./throwinvalidoperationexception_cannotmixencodings/)(**Utf8JsonWriter::EnclosingContainerType**, **Utf8JsonWriter::EnclosingContainerType**) |  |
| static void [ThrowInvalidOperationException_CannotSerializeInvalidType](./throwinvalidoperationexception_cannotserializeinvalidtype/)(const [TypeInfo](../../system/typeinfo/)&, const [TypeInfo](../../system/typeinfo/)&, [System::SharedPtr](../../system/sharedptr/)\<[Reflection::MemberInfo](../../system.reflection/memberinfo/)\>) |  |
| static void [ThrowInvalidOperationException_CannotSkipOnPartial](./throwinvalidoperationexception_cannotskiponpartial/)() |  |
| static void [ThrowInvalidOperationException_ConstructorParameterIncompleteBinding](./throwinvalidoperationexception_constructorparameterincompletebinding/)(const [TypeInfo](../../system/typeinfo/)&) |  |
| static void [ThrowInvalidOperationException_CreateObjectConverterNotCompatible](./throwinvalidoperationexception_createobjectconverternotcompatible/)(const [TypeInfo](../../system/typeinfo/)&) |  |
| static void [ThrowInvalidOperationException_DerivedTypeIsAlreadySpecified](./throwinvalidoperationexception_derivedtypeisalreadyspecified/)(const [TypeInfo](../../system/typeinfo/)&, const [TypeInfo](../../system/typeinfo/)&) |  |
| static void [ThrowInvalidOperationException_DerivedTypeNotSupported](./throwinvalidoperationexception_derivedtypenotsupported/)(const [TypeInfo](../../system/typeinfo/)&, const [TypeInfo](../../system/typeinfo/)&) |  |
| static void [ThrowInvalidOperationException_DeserializeUnableToAssignNull](./throwinvalidoperationexception_deserializeunabletoassignnull/)(const [TypeInfo](../../system/typeinfo/)&) |  |
| static void [ThrowInvalidOperationException_ExpectedBoolean](./throwinvalidoperationexception_expectedboolean/)([JsonTokenType](../jsontokentype/)) |  |
| static void [ThrowInvalidOperationException_ExpectedChar](./throwinvalidoperationexception_expectedchar/)([JsonTokenType](../jsontokentype/)) |  |
| static void [ThrowInvalidOperationException_ExpectedComment](./throwinvalidoperationexception_expectedcomment/)([JsonTokenType](../jsontokentype/)) |  |
| static void [ThrowInvalidOperationException_ExpectedNumber](./throwinvalidoperationexception_expectednumber/)([JsonTokenType](../jsontokentype/)) |  |
| static void [ThrowInvalidOperationException_ExpectedPropertyName](./throwinvalidoperationexception_expectedpropertyname/)([JsonTokenType](../jsontokentype/)) |  |
| static void [ThrowInvalidOperationException_ExpectedString](./throwinvalidoperationexception_expectedstring/)([JsonTokenType](../jsontokentype/)) |  |
| static void [ThrowInvalidOperationException_ExpectedStringComparison](./throwinvalidoperationexception_expectedstringcomparison/)([JsonTokenType](../jsontokentype/)) |  |
| static void [ThrowInvalidOperationException_ExtensionDataCannotBindToCtorParam](./throwinvalidoperationexception_extensiondatacannotbindtoctorparam/)([String](../../system/string/), [System::SharedPtr](../../system/sharedptr/)\<[Serialization::Metadata::JsonPropertyInfoBase](../../system.text.json.serialization.metadata/jsonpropertyinfobase/)\>) |  |
| static void [ThrowInvalidOperationException_IgnoreConditionOnValueTypeInvalid](./throwinvalidoperationexception_ignoreconditiononvaluetypeinvalid/)([String](../../system/string/), const [TypeInfo](../../system/typeinfo/)&) |  |
| static void [ThrowInvalidOperationException_InvalidChainedResolver](./throwinvalidoperationexception_invalidchainedresolver/)() |  |
| static void [ThrowInvalidOperationException_InvalidCustomTypeDiscriminatorPropertyName](./throwinvalidoperationexception_invalidcustomtypediscriminatorpropertyname/)() |  |
| static void [ThrowInvalidOperationException_JsonIncludeOnInaccessibleProperty](./throwinvalidoperationexception_jsonincludeoninaccessibleproperty/)([String](../../system/string/), const [TypeInfo](../../system/typeinfo/)&) |  |
| static void [ThrowInvalidOperationException_JsonPropertyInfoIsBoundToDifferentJsonTypeInfo](./throwinvalidoperationexception_jsonpropertyinfoisboundtodifferentjsontypeinfo/)([System::SharedPtr](../../system/sharedptr/)\<[Serialization::Metadata::JsonPropertyInfoBase](../../system.text.json.serialization.metadata/jsonpropertyinfobase/)\>) |  |
| static void [ThrowInvalidOperationException_JsonPropertyRequiredAndExtensionData](./throwinvalidoperationexception_jsonpropertyrequiredandextensiondata/)([System::SharedPtr](../../system/sharedptr/)\<[Serialization::Metadata::JsonPropertyInfoBase](../../system.text.json.serialization.metadata/jsonpropertyinfobase/)\>) |  |
| static void [ThrowInvalidOperationException_JsonPropertyRequiredAndNotDeserializable](./throwinvalidoperationexception_jsonpropertyrequiredandnotdeserializable/)([System::SharedPtr](../../system/sharedptr/)\<[Serialization::Metadata::JsonPropertyInfoBase](../../system.text.json.serialization.metadata/jsonpropertyinfobase/)\>) |  |
| static void [ThrowInvalidOperationException_JsonSerializerOptionsNoTypeInfoResolverSpecified](./throwinvalidoperationexception_jsonserializeroptionsnotypeinforesolverspecified/)() |  |
| static void [ThrowInvalidOperationException_JsonTypeInfoOnDeserializingCallbacksNotSupported](./throwinvalidoperationexception_jsontypeinfoondeserializingcallbacksnotsupported/)(const [TypeInfo](../../system/typeinfo/)&) |  |
| static void [ThrowInvalidOperationException_JsonTypeInfoOperationNotPossibleForKind](./throwinvalidoperationexception_jsontypeinfooperationnotpossibleforkind/)([Serialization::Metadata::JsonTypeInfoKind](../../system.text.json.serialization.metadata/jsontypeinfokind/)) |  |
| static void [ThrowInvalidOperationException_MultiplePropertiesBindToConstructorParameters](./throwinvalidoperationexception_multiplepropertiesbindtoconstructorparameters/)(const [TypeInfo](../../system/typeinfo/)&, [String](../../system/string/), [String](../../system/string/), [String](../../system/string/)) |  |
| static void [ThrowInvalidOperationException_NamingPolicyReturnNull](./throwinvalidoperationexception_namingpolicyreturnnull/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNamingPolicy](../jsonnamingpolicy/)\>) |  |
| static void [ThrowInvalidOperationException_NeedLargerSpan](./throwinvalidoperationexception_needlargerspan/)() |  |
| static void [ThrowInvalidOperationException_NodeAlreadyHasParent](./throwinvalidoperationexception_nodealreadyhasparent/)() |  |
| static void [ThrowInvalidOperationException_NodeCycleDetected](./throwinvalidoperationexception_nodecycledetected/)() |  |
| static void [ThrowInvalidOperationException_NodeElementCannotBeObjectOrArray](./throwinvalidoperationexception_nodeelementcannotbeobjectorarray/)() |  |
| static void [ThrowInvalidOperationException_NodeJsonObjectCustomConverterNotAllowedOnExtensionProperty](./throwinvalidoperationexception_nodejsonobjectcustomconverternotallowedonextensionproperty/)() |  |
| static void [ThrowInvalidOperationException_NodeParentWrongType](./throwinvalidoperationexception_nodeparentwrongtype/)([String](../../system/string/)) |  |
| static void [ThrowInvalidOperationException_NodeUnableToConvert](./throwinvalidoperationexception_nodeunabletoconvert/)(const [TypeInfo](../../system/typeinfo/)&, const [TypeInfo](../../system/typeinfo/)&) |  |
| static void [ThrowInvalidOperationException_NodeUnableToConvertElement](./throwinvalidoperationexception_nodeunabletoconvertelement/)([JsonValueKind](../jsonvaluekind/), const [TypeInfo](../../system/typeinfo/)&) |  |
| static void [ThrowInvalidOperationException_NodeWrongType](./throwinvalidoperationexception_nodewrongtype/)(const [System::SharedPtr](../../system/sharedptr/)\<[Array](../../system/array/)\<[String](../../system/string/)\>\>&) |  |
| static void [ThrowInvalidOperationException_NoMetadataForType](./throwinvalidoperationexception_nometadatafortype/)(const [TypeInfo](../../system/typeinfo/)&, [System::SharedPtr](../../system/sharedptr/)\<[Serialization::Metadata::IJsonTypeInfoResolver](../../system.text.json.serialization.metadata/ijsontypeinforesolver/)\>) |  |
| static void [ThrowInvalidOperationException_NoMetadataForTypeProperties](./throwinvalidoperationexception_nometadatafortypeproperties/)([System::SharedPtr](../../system/sharedptr/)\<[Serialization::Metadata::IJsonTypeInfoResolver](../../system.text.json.serialization.metadata/ijsontypeinforesolver/)\>, const [TypeInfo](../../system/typeinfo/)&) |  |
| static void [ThrowInvalidOperationException_NumberHandlingOnPropertyInvalid](./throwinvalidoperationexception_numberhandlingonpropertyinvalid/)([System::SharedPtr](../../system/sharedptr/)\<[Serialization::Metadata::JsonPropertyInfoBase](../../system.text.json.serialization.metadata/jsonpropertyinfobase/)\>) |  |
| static void [ThrowInvalidOperationException_PolymorphicTypeConfigurationDoesNotSpecifyDerivedTypes](./throwinvalidoperationexception_polymorphictypeconfigurationdoesnotspecifyderivedtypes/)(const [TypeInfo](../../system/typeinfo/)&) |  |
| static void [ThrowInvalidOperationException_PropertyConflictsWithMetadataPropertyName](./throwinvalidoperationexception_propertyconflictswithmetadatapropertyname/)(const [TypeInfo](../../system/typeinfo/)&, [String](../../system/string/)) |  |
| static void [ThrowInvalidOperationException_PropertyTypeNotNullable](./throwinvalidoperationexception_propertytypenotnullable/)([System::SharedPtr](../../system/sharedptr/)\<[Serialization::Metadata::JsonPropertyInfoBase](../../system.text.json.serialization.metadata/jsonpropertyinfobase/)\>) |  |
| static void [ThrowInvalidOperationException_ReadIncompleteUTF16](./throwinvalidoperationexception_readincompleteutf16/)() |  |
| static void [ThrowInvalidOperationException_ReadInvalidUTF16](./throwinvalidoperationexception_readinvalidutf16/)(**int32_t**) |  |
| static void [ThrowInvalidOperationException_ResolverTypeInfoOptionsNotCompatible](./throwinvalidoperationexception_resolvertypeinfooptionsnotcompatible/)() |  |
| static void [ThrowInvalidOperationException_ResolverTypeNotCompatible](./throwinvalidoperationexception_resolvertypenotcompatible/)(const [TypeInfo](../../system/typeinfo/)&, const [TypeInfo](../../system/typeinfo/)&) |  |
| static void [ThrowInvalidOperationException_SerializationDataExtensionPropertyInvalid](./throwinvalidoperationexception_serializationdataextensionpropertyinvalid/)([System::SharedPtr](../../system/sharedptr/)\<[Serialization::Metadata::JsonPropertyInfoBase](../../system.text.json.serialization.metadata/jsonpropertyinfobase/)\>) |  |
| static void [ThrowInvalidOperationException_SerializationDuplicateTypeAttribute](./throwinvalidoperationexception_serializationduplicatetypeattribute/)(const [TypeInfo](../../system/typeinfo/)&, const [TypeInfo](../../system/typeinfo/)&) |  |
| static void [ThrowInvalidOperationException_SerializationDuplicateTypeAttribute](./throwinvalidoperationexception_serializationduplicatetypeattribute/)(const [TypeInfo](../../system/typeinfo/)&) |  |
| static void [ThrowInvalidOperationException_SerializerConverterFactoryReturnsJsonConverterFactory](./throwinvalidoperationexception_serializerconverterfactoryreturnsjsonconverterfactory/)(const [TypeInfo](../../system/typeinfo/)&) |  |
| static void [ThrowInvalidOperationException_SerializerConverterFactoryReturnsNull](./throwinvalidoperationexception_serializerconverterfactoryreturnsnull/)(const [TypeInfo](../../system/typeinfo/)&) |  |
| static void [ThrowInvalidOperationException_SerializerCycleDetected](./throwinvalidoperationexception_serializercycledetected/)(**int32_t**) |  |
| static void [ThrowInvalidOperationException_SerializerOptionsReadOnly](./throwinvalidoperationexception_serializeroptionsreadonly/)([System::SharedPtr](../../system/sharedptr/)\<[Serialization::JsonSerializerContext](../../system.text.json.serialization/jsonserializercontext/)\>) |  |
| static void [ThrowInvalidOperationException_SerializerPropertyNameConflict](./throwinvalidoperationexception_serializerpropertynameconflict/)(const [TypeInfo](../../system/typeinfo/)&, [String](../../system/string/)) |  |
| static void [ThrowInvalidOperationException_SerializerPropertyNameNull](./throwinvalidoperationexception_serializerpropertynamenull/)([System::SharedPtr](../../system/sharedptr/)\<[Serialization::Metadata::JsonPropertyInfoBase](../../system.text.json.serialization.metadata/jsonpropertyinfobase/)\>) |  |
| static void [ThrowInvalidOperationException_TypeClassifierNotSupported](./throwinvalidoperationexception_typeclassifiernotsupported/)(const [TypeInfo](../../system/typeinfo/)&, const [TypeInfo](../../system/typeinfo/)&) |  |
| static void [ThrowInvalidOperationException_TypeDicriminatorIdIsAlreadySpecified](./throwinvalidoperationexception_typedicriminatoridisalreadyspecified/)(const [TypeInfo](../../system/typeinfo/)&, [System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>) |  |
| static void [ThrowInvalidOperationException_TypeDoesNotSupportPolymorphism](./throwinvalidoperationexception_typedoesnotsupportpolymorphism/)(const [TypeInfo](../../system/typeinfo/)&) |  |
| static void [ThrowInvalidOperationException_TypeInfoImmutable](./throwinvalidoperationexception_typeinfoimmutable/)() |  |
| static void [ThrowInvalidOperationException_TypeInfoResolverChainImmutable](./throwinvalidoperationexception_typeinforesolverchainimmutable/)() |  |
| static void [ThrowInvalidOperationException_UnsupportedEnumIdentifier](./throwinvalidoperationexception_unsupportedenumidentifier/)(const [TypeInfo](../../system/typeinfo/)&, [String](../../system/string/)) |  |
| static void [ThrowInvalidOperationOrArgumentException](./throwinvalidoperationorargumentexception/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, **int32_t**, **int32_t**) |  |
| static void [ThrowInvalidOperationOrArgumentException](./throwinvalidoperationorargumentexception/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>, **int32_t**, **int32_t**) |  |
| static void [ThrowJsonElementWrongTypeException](./throwjsonelementwrongtypeexception/)([JsonTokenType](../jsontokentype/), [JsonTokenType](../jsontokentype/)) |  |
| static void [ThrowJsonException](./throwjsonexception/)([String](../../system/string/)) |  |
| static void [ThrowJsonException_DeserializeUnableToConvertValue](./throwjsonexception_deserializeunabletoconvertvalue/)(const [TypeInfo](../../system/typeinfo/)&) |  |
| static void [ThrowJsonException_DuplicateMetadataProperty](./throwjsonexception_duplicatemetadataproperty/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| static void [ThrowJsonException_DuplicatePropertyNotAllowed](./throwjsonexception_duplicatepropertynotallowed/)([System::SharedPtr](../../system/sharedptr/)\<[Serialization::Metadata::JsonPropertyInfoBase](../../system.text.json.serialization.metadata/jsonpropertyinfobase/)\>) |  |
| static void [ThrowJsonException_DuplicatePropertyNotAllowed](./throwjsonexception_duplicatepropertynotallowed/)() |  |
| static void [ThrowJsonException_DuplicatePropertyNotAllowed](./throwjsonexception_duplicatepropertynotallowed/)([String](../../system/string/)) |  |
| static void [ThrowJsonException_DuplicatePropertyNotAllowed](./throwjsonexception_duplicatepropertynotallowed/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| static void [ThrowJsonException_JsonRequiredPropertyMissing](./throwjsonexception_jsonrequiredpropertymissing/)([System::SharedPtr](../../system/sharedptr/)\<[Serialization::Metadata::JsonTypeInfoBase](../../system.text.json.serialization.metadata/jsontypeinfobase/)\>, [System::SharedPtr](../../system/sharedptr/)\<[Collections::BitArray](../../system.collections/bitarray/)\>) |  |
| static void [ThrowJsonException_JsonRequiredPropertyMissing](./throwjsonexception_jsonrequiredpropertymissing/)(const [TypeInfo](../../system/typeinfo/)&, [String](../../system/string/)) |  |
| static void [ThrowJsonException_MetadataInvalidPropertyInArrayMetadata](./throwjsonexception_metadatainvalidpropertyinarraymetadata/)([ReadStack](../readstack/)&, const [TypeInfo](../../system/typeinfo/)&, [Utf8JsonReader](../utf8jsonreader/)&) |  |
| static void [ThrowJsonException_MetadataInvalidPropertyWithLeadingDollarSign](./throwjsonexception_metadatainvalidpropertywithleadingdollarsign/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [ReadStack](../readstack/)&, [Utf8JsonReader](../utf8jsonreader/)&) |  |
| static void [ThrowJsonException_MetadataPreservedArrayValuesNotFound](./throwjsonexception_metadatapreservedarrayvaluesnotfound/)([ReadStack](../readstack/)&, const [TypeInfo](../../system/typeinfo/)&) |  |
| static void [ThrowJsonException_MetadataStandaloneValuesProperty](./throwjsonexception_metadatastandalonevaluesproperty/)([ReadStack](../readstack/)&, [ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| static void [ThrowJsonException_MetadataUnexpectedProperty](./throwjsonexception_metadataunexpectedproperty/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [ReadStack](../readstack/)&) |  |
| static void [ThrowJsonException_MetadataValuesInvalidToken](./throwjsonexception_metadatavaluesinvalidtoken/)([JsonTokenType](../jsontokentype/)) |  |
| static void [ThrowJsonException_MetadataValueWasNotString](./throwjsonexception_metadatavaluewasnotstring/)([JsonTokenType](../jsontokentype/)) |  |
| static void [ThrowJsonException_MetadataValueWasNotString](./throwjsonexception_metadatavaluewasnotstring/)([JsonValueKind](../jsonvaluekind/)) |  |
| static void [ThrowJsonException_SerializationConverterRead](./throwjsonexception_serializationconverterread/)([System::SharedPtr](../../system/sharedptr/)\<[Serialization::JsonConverterBase](../../system.text.json.serialization/jsonconverterbase/)\>) |  |
| static void [ThrowJsonException_SerializationConverterWrite](./throwjsonexception_serializationconverterwrite/)([System::SharedPtr](../../system/sharedptr/)\<[Serialization::JsonConverterBase](../../system.text.json.serialization/jsonconverterbase/)\>) |  |
| static void [ThrowJsonException_SerializerCycleDetected](./throwjsonexception_serializercycledetected/)(**int32_t**) |  |
| static void [ThrowJsonException_UnrecognizedTypeDiscriminator](./throwjsonexception_unrecognizedtypediscriminator/)([System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>) |  |
| static void [ThrowJsonReaderException](./throwjsonreaderexception/)([Utf8JsonReader](../utf8jsonreader/)&, [ExceptionResource](../exceptionresource/), **uint8_t**, [ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| static void [ThrowNotSupportedException](./thrownotsupportedexception/)([ReadStack](../readstack/)&, [Utf8JsonReader](../utf8jsonreader/)&, [Exception](../../system/exception/)) |  |
| static void [ThrowNotSupportedException](./thrownotsupportedexception/)([WriteStack](../writestack/)&, [Exception](../../system/exception/)) |  |
| static void [ThrowNotSupportedException_BaseConverterDoesNotSupportMetadata](./thrownotsupportedexception_baseconverterdoesnotsupportmetadata/)(const [TypeInfo](../../system/typeinfo/)&) |  |
| static void [ThrowNotSupportedException_CannotPopulateCollection](./thrownotsupportedexception_cannotpopulatecollection/)(const [TypeInfo](../../system/typeinfo/)&, [Utf8JsonReader](../utf8jsonreader/)&, [ReadStack](../readstack/)&) |  |
| static void [ThrowNotSupportedException_DerivedConverterDoesNotSupportMetadata](./thrownotsupportedexception_derivedconverterdoesnotsupportmetadata/)(const [TypeInfo](../../system/typeinfo/)&) |  |
| static void [ThrowNotSupportedException_DeserializeNoConstructor](./thrownotsupportedexception_deserializenoconstructor/)([System::SharedPtr](../../system/sharedptr/)\<[Serialization::Metadata::JsonTypeInfoBase](../../system.text.json.serialization.metadata/jsontypeinfobase/)\>, [Utf8JsonReader](../utf8jsonreader/)&, [ReadStack](../readstack/)&) |  |
| static void [ThrowNotSupportedException_DictionaryKeyTypeNotSupported](./thrownotsupportedexception_dictionarykeytypenotsupported/)(const [TypeInfo](../../system/typeinfo/)&, [System::SharedPtr](../../system/sharedptr/)\<[Serialization::JsonConverterBase](../../system.text.json.serialization/jsonconverterbase/)\>) |  |
| static void [ThrowNotSupportedException_NoMetadataForType](./thrownotsupportedexception_nometadatafortype/)(const [TypeInfo](../../system/typeinfo/)&, [System::SharedPtr](../../system/sharedptr/)\<[Serialization::Metadata::IJsonTypeInfoResolver](../../system.text.json.serialization.metadata/ijsontypeinforesolver/)\>) |  |
| static void [ThrowNotSupportedException_RuntimeTypeDiamondAmbiguity](./thrownotsupportedexception_runtimetypediamondambiguity/)(const [TypeInfo](../../system/typeinfo/)&, const [TypeInfo](../../system/typeinfo/)&, const [TypeInfo](../../system/typeinfo/)&, const [TypeInfo](../../system/typeinfo/)&) |  |
| static void [ThrowNotSupportedException_RuntimeTypeNotSupported](./thrownotsupportedexception_runtimetypenotsupported/)(const [TypeInfo](../../system/typeinfo/)&, const [TypeInfo](../../system/typeinfo/)&) |  |
| static void [ThrowNotSupportedException_SerializationNotSupported](./thrownotsupportedexception_serializationnotsupported/)(const [TypeInfo](../../system/typeinfo/)&) |  |
| static void [ThrowObjectDisposedException_JsonDocument](./throwobjectdisposedexception_jsondocument/)() |  |
| static void [ThrowObjectDisposedException_Utf8JsonWriter](./throwobjectdisposedexception_utf8jsonwriter/)() |  |
| static void [ThrowOutOfMemoryException](./throwoutofmemoryexception/)(**uint32_t**) |  |
| static void [ThrowPropertyNameTooLargeArgumentException](./throwpropertynametoolargeargumentexception/)(**int32_t**) |  |
| static void [ThrowUnexpectedMetadataException](./throwunexpectedmetadataexception/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [Utf8JsonReader](../utf8jsonreader/)&, [ReadStack](../readstack/)&) |  |
## Fields

| Field | Description |
| --- | --- |
| static [ExceptionSourceValueToRethrowAsJsonException](./exceptionsourcevaluetorethrowasjsonexception/) |  |
## See Also

* Namespace [System::Text::Json](../)
* Library [Aspose.Slides](../../)