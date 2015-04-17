## GSoft.Dynamite ##

# T:GSoft.Dynamite.Binding.EntityPropertyConversionDetail

 Details for an entity binding. 



---
##### M:GSoft.Dynamite.Binding.EntityPropertyConversionDetail.#ctor(System.Reflection.PropertyInfo,System.String,GSoft.Dynamite.Binding.BindingType,GSoft.Dynamite.ValueTypes.Writers.IBaseValueWriter,GSoft.Dynamite.ValueTypes.Readers.IBaseValueReader)

 Initializes a new instance of the [[|!:EntityBindingDetail]] class. 

|Name | Description |
|-----|------|
|entityProperty: |The entity property.|
|Name | Description |
|-----|------|
|valueKey: |The value key.|
|Name | Description |
|-----|------|
|bindingType: |Type of the binding.|
|Name | Description |
|-----|------|
|valueWriter: |Value writer for the associated value type|
|Name | Description |
|-----|------|
|valueReader: |Value reader for the associated value type|


---
##### P:GSoft.Dynamite.Binding.EntityPropertyConversionDetail.EntityProperty

 Gets or sets the entity property. 



---
##### P:GSoft.Dynamite.Binding.EntityPropertyConversionDetail.ValueKey

 Gets or sets the value key. 



---
##### P:GSoft.Dynamite.Binding.EntityPropertyConversionDetail.BindingType

 Gets the type of the binding. 



---
##### P:GSoft.Dynamite.Binding.EntityPropertyConversionDetail.ValueWriter

 Gets the writer instance that knows how to write the property's value type to SharePoint elements 



---
##### P:GSoft.Dynamite.Binding.EntityPropertyConversionDetail.ValueReader

 Gets the re instance that knows how to write the property's value type to SharePoint elements 



---
# T:GSoft.Dynamite.Binding.EntityBindingSchema

 A schema to apply on entities. 



---
# T:GSoft.Dynamite.Binding.IEntityBindingSchema

 A schema to apply on entities. 



---
##### P:GSoft.Dynamite.Binding.IEntityBindingSchema.EntityType

 The entity type described by the schema 



---
##### P:GSoft.Dynamite.Binding.IEntityBindingSchema.PropertyConversionDetails

 The mapping details for each property of the entity 



---
##### M:GSoft.Dynamite.Binding.EntityBindingSchema.#ctor(System.Type)

 Creates a new [[|T:GSoft.Dynamite.Binding.EntityBindingSchema]]

|Name | Description |
|-----|------|
|entityType: |The entity type described by the schema|


---
##### P:GSoft.Dynamite.Binding.EntityBindingSchema.EntityType

 The entity type described by the schema 



---
##### P:GSoft.Dynamite.Binding.EntityBindingSchema.PropertyConversionDetails

 The mapping details for each property of the entity 



---
# T:GSoft.Dynamite.Binding.CachedEntitySchemaFactory

 Decorator for [[|T:GSoft.Dynamite.Binding.EntitySchemaFactory]] which takes care of caching entity mapping details for all types. 



---
# T:GSoft.Dynamite.Binding.IEntitySchemaFactory

 Builds the schema of entity mapping details for all of an entity's properties tagged with the PropertyAttribute. 



---
##### M:GSoft.Dynamite.Binding.IEntitySchemaFactory.GetSchema(System.Type)

 Gets the schema. 

|Name | Description |
|-----|------|
|type: |The type.|
Returns: The schema for the type.



---
##### M:GSoft.Dynamite.Binding.CachedEntitySchemaFactory.#ctor(GSoft.Dynamite.Binding.IEntitySchemaFactory,GSoft.Dynamite.Logging.ILogger)

 Creates a new instance of [[|T:GSoft.Dynamite.Binding.CachedEntitySchemaFactory]]

|Name | Description |
|-----|------|
|decoratedSchemaFactory: |The real implementation of the schema factory|
|Name | Description |
|-----|------|
|logger: |Logging utility|


---
##### M:GSoft.Dynamite.Binding.CachedEntitySchemaFactory.GetSchema(System.Type)

 Gets the schema. 

|Name | Description |
|-----|------|
|type: |The type.|
Returns: The schema for the type.



---
##### M:GSoft.Dynamite.Binding.CachedEntitySchemaFactory.Dispose

 Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources. 



---
##### M:GSoft.Dynamite.Binding.CachedEntitySchemaFactory.Dispose(System.Boolean)

 Releases unmanaged and - optionally - managed resources 

|Name | Description |
|-----|------|
|managed: |`true` to release both managed and unmanaged resources; `false` to release only unmanaged resources.|


---
# T:GSoft.Dynamite.Binding.EntitySchemaFactory

 Builds the schema of entity mapping details for all of an entity's properties tagged with the PropertyAttribute. 



---
##### M:GSoft.Dynamite.Binding.EntitySchemaFactory.#ctor(GSoft.Dynamite.ValueTypes.Writers.IFieldValueWriter,GSoft.Dynamite.ValueTypes.Readers.IFieldValueReader)

 Creates an instance of [[|T:GSoft.Dynamite.Binding.EntitySchemaFactory]]

|Name | Description |
|-----|------|
|fieldValueWriter: |Field value writer|
|Name | Description |
|-----|------|
|fieldValueReader: |Field value reader|


---
##### M:GSoft.Dynamite.Binding.EntitySchemaFactory.GetSchema(System.Type)

 Gets the schema. 

|Name | Description |
|-----|------|
|type: |The type.|
Returns: The schema for the type.



---
# T:GSoft.Dynamite.Binding.SharePointEntityBinder

 An entity mapping utility for SharePoint. 



---
# T:GSoft.Dynamite.Binding.ISharePointEntityBinder

 The binder for SharePoint entities. 



---
##### M:GSoft.Dynamite.Binding.ISharePointEntityBinder.FromEntity``1(``0,Microsoft.SharePoint.SPListItem)

 Extracts the values from the entity to fill the values. 

# T

The type of the entity.

---
|Name | Description |
|-----|------|
|entity: |The entity.|
|Name | Description |
|-----|------|
|listItem: |The list item.|


---
##### M:GSoft.Dynamite.Binding.ISharePointEntityBinder.Get``1(Microsoft.SharePoint.SPListItem)

 Creates an entity of the specified type and fills it using the values. 

# T

The type of the entity.

---
|Name | Description |
|-----|------|
|listItem: |The list item.|
Returns:  The newly created and filled entity. 



---
##### M:GSoft.Dynamite.Binding.ISharePointEntityBinder.Get``1(System.Data.DataRow,Microsoft.SharePoint.SPFieldCollection)

 Creates an entity of the specified type and fills it using the values. 

# T

The type of the entity.

---
|Name | Description |
|-----|------|
|dataRow: |The data row.|
|Name | Description |
|-----|------|
|fieldCollection: |The collection of fields|
Returns:  The newly created and filled entity. 



---
##### M:GSoft.Dynamite.Binding.ISharePointEntityBinder.Get``1(Microsoft.SharePoint.SPListItemVersion)

 Creates an entity of the specified type and fills it using the values. 

# T

The type of the entity.

---
|Name | Description |
|-----|------|
|listItemVersion: |The list item version.|
Returns:  The newly created and filled entity. 



---
##### M:GSoft.Dynamite.Binding.ISharePointEntityBinder.Get``1(Microsoft.SharePoint.SPListItemCollection)

 The get. 

|Name | Description |
|-----|------|
|listItems: |The list items.|
# T

The object type to get back

---
Returns:  The [[|!:IList]]. 



---
##### M:GSoft.Dynamite.Binding.ISharePointEntityBinder.ToEntity``1(``0,Microsoft.SharePoint.SPListItem)

 Fills the entity with values taken from the values collection. 

# T

The type of the entity.

---
|Name | Description |
|-----|------|
|entity: |The entity.|
|Name | Description |
|-----|------|
|listItem: |The list item.|


---
##### M:GSoft.Dynamite.Binding.ISharePointEntityBinder.ToEntity``1(``0,Microsoft.SharePoint.SPListItemVersion)

 Fills the entity with values taken from the values collection. 

# T

The type of the entity.

---
|Name | Description |
|-----|------|
|entity: |The entity.|
|Name | Description |
|-----|------|
|listItemVersion: |The list item version.|


---
##### M:GSoft.Dynamite.Binding.SharePointEntityBinder.#ctor(GSoft.Dynamite.Binding.IEntitySchemaFactory)

 Creates a new instance of [[|T:GSoft.Dynamite.Binding.SharePointEntityBinder]]

|Name | Description |
|-----|------|
|entitySchemaFactory: |The entity schema building utility|


---
##### M:GSoft.Dynamite.Binding.SharePointEntityBinder.FromEntity``1(``0,Microsoft.SharePoint.SPListItem)

 Extracts the values from the entity to fill the values. 

# T

The type of the entity.

---
|Name | Description |
|-----|------|
|entity: |The entity.|
|Name | Description |
|-----|------|
|listItem: |The list item.|


---
##### M:GSoft.Dynamite.Binding.SharePointEntityBinder.Get``1(Microsoft.SharePoint.SPListItem)

 Creates an entity of the specified type and fills it using the values. 

# T

The type of the entity.

---
|Name | Description |
|-----|------|
|listItem: |The list item.|
Returns:  The newly created and filled entity. 



---
##### M:GSoft.Dynamite.Binding.SharePointEntityBinder.Get``1(Microsoft.SharePoint.SPListItemVersion)

 Creates an entity of the specified type and fills it using the values. 

# T

The type of the entity.

---
|Name | Description |
|-----|------|
|listItemVersion: |The list item version.|
Returns:  The newly created and filled entity. 



---
##### M:GSoft.Dynamite.Binding.SharePointEntityBinder.Get``1(Microsoft.SharePoint.SPListItemCollection)

 The get. 

|Name | Description |
|-----|------|
|listItems: | The list items. |
# T

 The type of object to return 

---
Returns:  The [[|!:IList]]. 



---
##### M:GSoft.Dynamite.Binding.SharePointEntityBinder.Get``1(System.Data.DataRow,Microsoft.SharePoint.SPFieldCollection)

 Creates an entity of the specified type and fills it using the values. 

# T

The type of the entity.

---
|Name | Description |
|-----|------|
|dataRow: |The data row.|
|Name | Description |
|-----|------|
|fieldCollection: |The collection of field to get|
Returns:  The newly created and filled entity. 



---
##### M:GSoft.Dynamite.Binding.SharePointEntityBinder.ToEntity``1(``0,Microsoft.SharePoint.SPListItem)

 Fills the entity with values taken from the values collection. 

# T

The type of the entity.

---
|Name | Description |
|-----|------|
|entity: |The entity.|
|Name | Description |
|-----|------|
|listItem: |The list item.|


---
##### M:GSoft.Dynamite.Binding.SharePointEntityBinder.ToEntity``1(``0,System.Data.DataRow,Microsoft.SharePoint.SPFieldCollection)

 Fills the entity with values taken from the values collection. 

# T

 The type of the entity. 

---
|Name | Description |
|-----|------|
|entity: | The entity. |
|Name | Description |
|-----|------|
|dataRow: | The data Row. |
|Name | Description |
|-----|------|
|fieldCollection: | The field Collection. |


---
##### M:GSoft.Dynamite.Binding.SharePointEntityBinder.ToEntity``1(``0,Microsoft.SharePoint.SPListItemVersion)

 Fills the entity with values taken from the values collection. 

# T

The type of the entity.

---
|Name | Description |
|-----|------|
|entity: |The entity.|
|Name | Description |
|-----|------|
|listItemVersion: |The list item version.|


---
# T:GSoft.Dynamite.Branding.DisplayTemplateCategory

 The various Display Template categories 



---
##### F:GSoft.Dynamite.Branding.DisplayTemplateCategory.Undefined

 Undefined display template category 



---
##### F:GSoft.Dynamite.Branding.DisplayTemplateCategory.Search

 Search display templates 



---
##### F:GSoft.Dynamite.Branding.DisplayTemplateCategory.ContentSearch

 Content Search Web Part display templates 



---
##### F:GSoft.Dynamite.Branding.DisplayTemplateCategory.Filter

 Filters display templates 



---
# T:GSoft.Dynamite.ContentTypes.ContentTypeIdBuilder

 Static utility to help you build properly formatted Content Type identifiers 



---
##### M:GSoft.Dynamite.ContentTypes.ContentTypeIdBuilder.CreateChild(Microsoft.SharePoint.SPContentTypeId,System.Guid)

 Creates a new child content type ID 

|Name | Description |
|-----|------|
|parentContentTypeId: |The parent CT ID|
|Name | Description |
|-----|------|
|childContentTypeUniqueId: |The unique ID for the new child CT|
Returns: The new content type ID



---
##### M:GSoft.Dynamite.ContentTypes.ContentTypeIdBuilder.CreateChild(Microsoft.SharePoint.SPContentTypeId,System.Int32)

 Creates a new child content type ID 

|Name | Description |
|-----|------|
|parentContentTypeId: |The parent CT ID|
|Name | Description |
|-----|------|
|childContentTypeUniqueId: |The unique ID for the new child CT|
Returns: The new content type ID



---
##### M:GSoft.Dynamite.ContentTypes.ContentTypeIdBuilder.CreateChild(Microsoft.SharePoint.SPContentTypeId,System.String)

 Creates a new child content type ID 

|Name | Description |
|-----|------|
|parentContentTypeId: |The parent CT ID|
|Name | Description |
|-----|------|
|childContentTypeUniqueId: |The unique ID for the new child CT|
Returns: The new content type ID



---
# T:GSoft.Dynamite.Events.EventReceiverOwner

 Types of event receivers 



---
##### F:GSoft.Dynamite.Events.EventReceiverOwner.ContentType

 Receiver for all instances of items with a particular content type 



---
##### F:GSoft.Dynamite.Events.EventReceiverOwner.List

 Receiver for all items in a list 



---
# T:GSoft.Dynamite.Features.FeatureActivationMode

 Feature activation mode 



---
##### F:GSoft.Dynamite.Features.FeatureActivationMode.CurrentSite

 Activates the site scoped feature on the current site collection. 



---
##### F:GSoft.Dynamite.Features.FeatureActivationMode.CurrentWeb

 Activates the web scoped feature on the current web. 



---
# T:GSoft.Dynamite.Features.FeatureDependencyActivator

 Feature dependency activator. 



---
# T:GSoft.Dynamite.Features.IFeatureDependencyActivator

 Feature dependency activator interface. 



---
##### M:GSoft.Dynamite.Features.IFeatureDependencyActivator.EnsureFeatureActivation(GSoft.Dynamite.Features.Types.FeatureDependencyInfo)

 Ensures the feature activation. 

|Name | Description |
|-----|------|
|featureDependency: |The feature dependency.|


---
##### M:GSoft.Dynamite.Features.IFeatureDependencyActivator.EnsureFeatureActivation(System.Collections.Generic.IEnumerable{GSoft.Dynamite.Features.Types.FeatureDependencyInfo})

 Ensures the feature activation. 

|Name | Description |
|-----|------|
|featureDependencies: |The feature dependencies.|


---
##### M:GSoft.Dynamite.Features.IFeatureDependencyActivator.EnsureFeatureActivation(GSoft.Dynamite.Features.IFeatureDependencyConfig)

 Ensures the feature activation. 

|Name | Description |
|-----|------|
|featureDependencyConfig: |The feature dependency configuration.|


---
##### M:GSoft.Dynamite.Features.FeatureDependencyActivator.#ctor(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Logging.ILogger)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Features.FeatureDependencyActivator]] class. 

|Name | Description |
|-----|------|
|currentSite: |The current site.|
|Name | Description |
|-----|------|
|logger: |The logger.|


---
##### M:GSoft.Dynamite.Features.FeatureDependencyActivator.#ctor(Microsoft.SharePoint.SPWeb,GSoft.Dynamite.Logging.ILogger)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Features.FeatureDependencyActivator]] class. 

|Name | Description |
|-----|------|
|currentWeb: |The current web.|
|Name | Description |
|-----|------|
|logger: |The logger.|


---
##### M:GSoft.Dynamite.Features.FeatureDependencyActivator.#ctor(Microsoft.SharePoint.SPSite,Microsoft.SharePoint.SPWeb,GSoft.Dynamite.Logging.ILogger)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Features.FeatureDependencyActivator]] class. 

|Name | Description |
|-----|------|
|currentSite: |The current site.|
|Name | Description |
|-----|------|
|currentWeb: |The current web.|
|Name | Description |
|-----|------|
|logger: |The logger.|


---
##### M:GSoft.Dynamite.Features.FeatureDependencyActivator.#ctor(GSoft.Dynamite.Logging.ILogger)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Features.FeatureDependencyActivator]] class. 

|Name | Description |
|-----|------|
|logger: |The logger.|


---
##### M:GSoft.Dynamite.Features.FeatureDependencyActivator.EnsureFeatureActivation(GSoft.Dynamite.Features.IFeatureDependencyConfig)

 Ensures the feature activation. 

|Name | Description |
|-----|------|
|featureDependencyConfig: |The feature dependency configuration.|


---
##### M:GSoft.Dynamite.Features.FeatureDependencyActivator.EnsureFeatureActivation(System.Collections.Generic.IEnumerable{GSoft.Dynamite.Features.Types.FeatureDependencyInfo})

 Ensures the feature activation. 

|Name | Description |
|-----|------|
|featureDependencies: |The feature dependencies.|


---
##### M:GSoft.Dynamite.Features.FeatureDependencyActivator.EnsureFeatureActivation(GSoft.Dynamite.Features.Types.FeatureDependencyInfo)

 Ensures the feature activation. 

|Name | Description |
|-----|------|
|featureDependency: |The feature dependency.|


---
# T:GSoft.Dynamite.Features.IFeatureDependencyConfig

 Adds feature dependencies to your configuration implementation. 



---
##### P:GSoft.Dynamite.Features.IFeatureDependencyConfig.FeatureDependencies

 Gets or sets the feature dependencies. 

 The feature dependencies. 



---
# T:GSoft.Dynamite.Features.Types.FeatureDependencyInfo

 Information object defining a feature dependency. 



---
##### P:GSoft.Dynamite.Features.Types.FeatureDependencyInfo.Name

 Gets or sets the name. 

 The name. 



---
##### P:GSoft.Dynamite.Features.Types.FeatureDependencyInfo.FeatureId

 Gets or sets the feature identifier. 

 The feature identifier. 



---
##### P:GSoft.Dynamite.Features.Types.FeatureDependencyInfo.FeatureActivationMode

 Gets or sets the feature activation mode. 

 The feature activation mode. 



---
##### P:GSoft.Dynamite.Features.Types.FeatureDependencyInfo.ForceReactivation

 Gets or sets a value indicating whether [force reactivation]. 

`true` if [force reactivation]; otherwise, `false`. 



---
# T:GSoft.Dynamite.Fields.Types.BaseChoiceFieldInfo

 Choice field information. 



---
# T:GSoft.Dynamite.Fields.BaseFieldInfoWithValueType`1

 Defines the field info structure. 

# T

ValueType associated to that particular Field type

---


---
# T:GSoft.Dynamite.Fields.BaseFieldInfo

 Basic metadata about a SharePoint field/site column 



---
# T:GSoft.Dynamite.BaseTypeInfo

 Base definition for a SharePoint structural entity (list, field, content type, web and site) 



---
##### M:GSoft.Dynamite.BaseTypeInfo.#ctor

 Default constructor for serialization purposes 



---
##### M:GSoft.Dynamite.BaseTypeInfo.#ctor(System.String,System.String,System.String)

 Creates a new base information objects with keys to resources 

|Name | Description |
|-----|------|
|displayNameResourceKey: |Display name resource key|
|Name | Description |
|-----|------|
|descriptionResourceKey: |Description resource key|
|Name | Description |
|-----|------|
|groupResourceKey: |Content group resource key|


---
##### M:GSoft.Dynamite.BaseTypeInfo.#ctor(System.String,System.String,System.String,System.String)

 Creates a new base information objects with keys to resources 

|Name | Description |
|-----|------|
|displayNameResourceKey: |Display name resource key|
|Name | Description |
|-----|------|
|descriptionResourceKey: |Description resource key|
|Name | Description |
|-----|------|
|groupResourceKey: |Content group resource key|
|Name | Description |
|-----|------|
|resourceFileName: |Name of the resource file.|


---
##### P:GSoft.Dynamite.BaseTypeInfo.DisplayNameResourceKey

 The display name resource key 



---
##### P:GSoft.Dynamite.BaseTypeInfo.DescriptionResourceKey

 The description resource key 



---
##### P:GSoft.Dynamite.BaseTypeInfo.GroupResourceKey

 The content group resource key 



---
##### P:GSoft.Dynamite.BaseTypeInfo.ResourceFileName

 The name of the resource file. 



---
##### M:GSoft.Dynamite.Fields.BaseFieldInfo.#ctor

 Default constructor for serialization purposes 



---
##### M:GSoft.Dynamite.Fields.BaseFieldInfo.#ctor(System.String,System.Guid,System.String,System.String,System.String,System.String)

 Initializes a new FieldInfo 

|Name | Description |
|-----|------|
|internalName: |The internal name of the field|
|Name | Description |
|-----|------|
|id: |The field identifier|
|Name | Description |
|-----|------|
|fieldTypeName: |Name of the type of field (site column type)|
|Name | Description |
|-----|------|
|displayNameResourceKey: |Display name resource key|
|Name | Description |
|-----|------|
|descriptionResourceKey: |Description resource key|
|Name | Description |
|-----|------|
|groupResourceKey: |Content Group resource key|


---
##### M:GSoft.Dynamite.Fields.BaseFieldInfo.#ctor(System.Xml.Linq.XElement)

 Creates a new FieldInfo object from an existing field schema XML 

|Name | Description |
|-----|------|
|fieldSchemaXml: |Field's XML definition|


---
##### M:GSoft.Dynamite.Fields.BaseFieldInfo.Schema(System.Xml.Linq.XElement)

 Extends a basic XML schema with the field type's extra attributes 

|Name | Description |
|-----|------|
|baseFieldSchema: | The basic field schema XML (Id, InternalName, DisplayName, etc.) on top of which we want to add field type-specific attributes |
Returns: The full field XML schema



---
##### P:GSoft.Dynamite.Fields.BaseFieldInfo.Id

 Unique identifier of the field 



---
##### P:GSoft.Dynamite.Fields.BaseFieldInfo.InternalName

 The internal name of the field 



---
##### P:GSoft.Dynamite.Fields.BaseFieldInfo.FieldType

 Type of the field 



---
##### P:GSoft.Dynamite.Fields.BaseFieldInfo.Required

 Indicates if the field is required 



---
##### P:GSoft.Dynamite.Fields.BaseFieldInfo.EnforceUniqueValues

 Indicates if the field must enforce unique values 



---
##### P:GSoft.Dynamite.Fields.BaseFieldInfo.AssociatedValueType

 Returns the FieldInfo's associated ValueType. For example, a TextFieldInfo should return typeof(string) and a TaxonomyFieldInfo should return typeof(TaxonomyValue) 



---
##### P:GSoft.Dynamite.Fields.BaseFieldInfo.AssociatedValueTypeAsString

 Full name of the field's associated value type, convenient for serialization. 



---
##### P:GSoft.Dynamite.Fields.BaseFieldInfo.IsHidden

 Indicates if field is hidden by default 



---
##### P:GSoft.Dynamite.Fields.BaseFieldInfo.IsHiddenInDisplayForm

 Indicates if field should be shown in the display form 



---
##### P:GSoft.Dynamite.Fields.BaseFieldInfo.IsHiddenInNewForm

 Indicates if field should be shown in the new form 



---
##### P:GSoft.Dynamite.Fields.BaseFieldInfo.IsHiddenInEditForm

 Indicates if field should be shown in the edit form 



---
##### P:GSoft.Dynamite.Fields.BaseFieldInfo.IsHiddenInListSettings

 Indicates if field should be shown in the list settings 



---
##### P:GSoft.Dynamite.Fields.BaseFieldInfo.DefaultFormula

 Default formula for the field 



---
##### M:GSoft.Dynamite.Fields.BaseFieldInfoWithValueType`1.#ctor

 Default constructor 



---
##### M:GSoft.Dynamite.Fields.BaseFieldInfoWithValueType`1.#ctor(System.String,System.Guid,System.String,System.String,System.String,System.String)

 Initializes a new FieldInfo 

|Name | Description |
|-----|------|
|internalName: |The internal name of the field|
|Name | Description |
|-----|------|
|id: |The field identifier|
|Name | Description |
|-----|------|
|fieldTypeName: |Name of the type of field (site column type)|
|Name | Description |
|-----|------|
|displayNameResourceKey: |Display name resource key|
|Name | Description |
|-----|------|
|descriptionResourceKey: |Description resource key|
|Name | Description |
|-----|------|
|groupResourceKey: |Content Group resource key|


---
##### M:GSoft.Dynamite.Fields.BaseFieldInfoWithValueType`1.#ctor(System.Xml.Linq.XElement)

 Creates a new FieldInfo object from an existing field schema XML 

|Name | Description |
|-----|------|
|fieldSchemaXml: |Field's XML definition|


---
##### P:GSoft.Dynamite.Fields.BaseFieldInfoWithValueType`1.AssociatedValueType

 Returns the FieldInfo's associated ValueType. For example, a TextFieldInfo should return typeof(string) and a TaxonomyFieldInfo should return typeof(TaxonomyValue) 



---
##### P:GSoft.Dynamite.Fields.BaseFieldInfoWithValueType`1.DefaultValue

 Default field value. 



---
##### M:GSoft.Dynamite.Fields.Types.BaseChoiceFieldInfo.#ctor(System.String,System.Guid,System.String,System.String,System.String,System.String)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Fields.Types.BaseChoiceFieldInfo]] class. 

|Name | Description |
|-----|------|
|internalName: |Name of the internal.|
|Name | Description |
|-----|------|
|id: |The identifier.|
|Name | Description |
|-----|------|
|fieldTypeName: |Name of the field type.|
|Name | Description |
|-----|------|
|displayNameResourceKey: |The display name resource key.|
|Name | Description |
|-----|------|
|descriptionResourceKey: |The description resource key.|
|Name | Description |
|-----|------|
|groupResourceKey: |The group resource key.|


---
##### M:GSoft.Dynamite.Fields.Types.BaseChoiceFieldInfo.Schema(System.Xml.Linq.XElement)

 Builds the additional schema elements for this field. 

|Name | Description |
|-----|------|
|baseFieldSchema: |The base field schema.|
Returns: The field schema XML.



---
##### P:GSoft.Dynamite.Fields.Types.BaseChoiceFieldInfo.FillInChoice

 Gets or sets a value indicating whether [fill in choice]. 

`true` if [fill in choice]; otherwise, `false`. 



---
##### P:GSoft.Dynamite.Fields.Types.BaseChoiceFieldInfo.Choices

 Gets or sets the choices. 

 The choices. 



---
# T:GSoft.Dynamite.Fields.Types.ChoiceFieldInfo

 Choice field information. 



---
##### M:GSoft.Dynamite.Fields.Types.ChoiceFieldInfo.#ctor(System.String,System.Guid,System.String,System.String,System.String)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Fields.Types.ChoiceFieldInfo]] class. 

|Name | Description |
|-----|------|
|internalName: |Internal name of the field.|
|Name | Description |
|-----|------|
|id: |The identifier.|
|Name | Description |
|-----|------|
|displayNameResourceKey: |The display name resource key.|
|Name | Description |
|-----|------|
|descriptionResourceKey: |The description resource key.|
|Name | Description |
|-----|------|
|groupResourceKey: |The group resource key.|


---
##### M:GSoft.Dynamite.Fields.Types.ChoiceFieldInfo.Schema(System.Xml.Linq.XElement)

 Builds the additional schema elements for this field. 

|Name | Description |
|-----|------|
|baseFieldSchema: |The base field schema.|
Returns: The field schema XML.



---
##### P:GSoft.Dynamite.Fields.Types.ChoiceFieldInfo.Format

 Format can be drop-down or radio buttons 



---
# T:GSoft.Dynamite.Fields.Types.ChoiceFieldFormat

 Formats supported by [[|T:GSoft.Dynamite.Fields.Types.ChoiceFieldFormat]]



---
##### F:GSoft.Dynamite.Fields.Types.ChoiceFieldFormat.Dropdown

 Default setting, provides editing options through a drop-down selection 



---
##### F:GSoft.Dynamite.Fields.Types.ChoiceFieldFormat.RadioButtons

 Provides options through a group of radio buttons 



---
# T:GSoft.Dynamite.Fields.Types.MultiChoiceFieldInfo

 Multiple choice field information. 



---
##### M:GSoft.Dynamite.Fields.Types.MultiChoiceFieldInfo.#ctor(System.String,System.Guid,System.String,System.String,System.String)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Fields.Types.MultiChoiceFieldInfo]] class. 

|Name | Description |
|-----|------|
|internalName: |Name of the internal.|
|Name | Description |
|-----|------|
|id: |The identifier.|
|Name | Description |
|-----|------|
|displayNameResourceKey: |The display name resource key.|
|Name | Description |
|-----|------|
|descriptionResourceKey: |The description resource key.|
|Name | Description |
|-----|------|
|groupResourceKey: |The group resource key.|


---
# T:GSoft.Dynamite.Fields.Types.UserFieldSelectionMode

 Selection modes supported by [[|T:GSoft.Dynamite.Fields.Types.UserFieldInfo]]



---
##### F:GSoft.Dynamite.Fields.Types.UserFieldSelectionMode.PeopleOnly

 Default setting, only individuals can be chosen through the people picker 



---
##### F:GSoft.Dynamite.Fields.Types.UserFieldSelectionMode.PeopleAndGroups

 Both people and groups are available through the people picker 



---
# T:GSoft.Dynamite.Fields.Types.UrlFieldFormat

 Formats supported by [[|T:GSoft.Dynamite.Fields.Types.UrlFieldInfo]]



---
##### F:GSoft.Dynamite.Fields.Types.UrlFieldFormat.Hyperlink

 Default setting, URL 



---
##### F:GSoft.Dynamite.Fields.Types.UrlFieldFormat.Image

 A link to an image 



---
# T:GSoft.Dynamite.Fields.Types.DateTimeFieldFormat

 Formats supported by [[|T:GSoft.Dynamite.Fields.Types.DateTimeFieldInfo]]



---
##### F:GSoft.Dynamite.Fields.Types.DateTimeFieldFormat.DateOnly

 Default setting, keeps only track of date (not time) 



---
##### F:GSoft.Dynamite.Fields.Types.DateTimeFieldFormat.DateTime

 Includes time in field value 



---
# T:GSoft.Dynamite.Fields.Types.IntegerFieldInfo

 Definition of a IntegerFieldInfo info 



---
##### M:GSoft.Dynamite.Fields.Types.IntegerFieldInfo.#ctor(System.String,System.Guid,System.String,System.String,System.String)

 Initializes a new IntegerFieldInfo 

|Name | Description |
|-----|------|
|internalName: |The internal name of the field|
|Name | Description |
|-----|------|
|id: |The field identifier|
|Name | Description |
|-----|------|
|displayNameResourceKey: |Display name resource key|
|Name | Description |
|-----|------|
|descriptionResourceKey: |Description resource key|
|Name | Description |
|-----|------|
|groupResourceKey: |Content group resource key|


---
##### M:GSoft.Dynamite.Fields.Types.IntegerFieldInfo.#ctor(System.Xml.Linq.XElement)

 Creates a new FieldInfo object from an existing field schema XML 

|Name | Description |
|-----|------|
|fieldSchemaXml: |Field's XML definition|


---
##### M:GSoft.Dynamite.Fields.Types.IntegerFieldInfo.Schema(System.Xml.Linq.XElement)

 Extends a basic XML schema with the field type's extra attributes 

|Name | Description |
|-----|------|
|baseFieldSchema: | The basic field schema XML (Id, InternalName, DisplayName, etc.) on top of which we want to add field type-specific attributes |
Returns: The full field XML schema



---
# T:GSoft.Dynamite.Navigation.NavigationQueryParameters

 Navigation query parameters. 



---
##### P:GSoft.Dynamite.Navigation.NavigationQueryParameters.RestrictedTermSetId

 Gets or sets the restricted term set identifier. 

 The restricted term set identifier. 



---
##### P:GSoft.Dynamite.Navigation.NavigationQueryParameters.SearchSettings

 Gets the search settings. 

 The search settings. 



---
##### P:GSoft.Dynamite.Navigation.NavigationQueryParameters.NodeMatchingSettings

 Gets the node matching settings. 

 The node matching settings. 



---
# T:GSoft.Dynamite.Navigation.NavigationSearchSettings

 Navigation search related settings. 



---
##### P:GSoft.Dynamite.Navigation.NavigationSearchSettings.NavigationManagedPropertyName

 The navigation filter managed property name 



---
##### P:GSoft.Dynamite.Navigation.NavigationSearchSettings.ResultSourceName

 The result source name 



---
##### P:GSoft.Dynamite.Navigation.NavigationSearchSettings.SelectedProperties

 The list of selected properties from the search query. See https://msdn.microsoft.com/en-us/library/microsoft.sharepoint.client.search.query.keywordquery.selectproperties.aspx 



---
##### P:GSoft.Dynamite.Navigation.NavigationSearchSettings.GlobalFilters

 Gets the filters to apply to the all search queries. ex: MyManagedPropertyOWSTEXT:myvalue 

 The filters. 



---
##### P:GSoft.Dynamite.Navigation.NavigationSearchSettings.TargetItemFilters

 Gets the filters to apply to the search queries related to target items. ex: ContentTypeId:0x01000210210* 

 The filters. 



---
##### P:GSoft.Dynamite.Navigation.NavigationSearchSettings.CatalogItemFilters

 Gets the filters to apply to the search queries related to catalog items. ex: ContentTypeId:0x010002102101* 

 The filters. 



---
# T:GSoft.Dynamite.Navigation.NavigationNodeMatchingSettings

 Navigation node matching settings. 



---
##### P:GSoft.Dynamite.Navigation.NavigationNodeMatchingSettings.RestrictToReachableTargetItems

 Gets a value indicating whether [restrict to reachable target items]. 

`true` if [restrict to reachable target items]; otherwise, `false`. 



---
##### P:GSoft.Dynamite.Navigation.NavigationNodeMatchingSettings.IncludeCatalogItems

 Gets or sets a value indicating whether [include catalog items]. 

`true` if [include catalog items]; otherwise, `false`. 



---
# T:GSoft.Dynamite.Search.BestBetInfo

 Best best definition (search promoted results) 



---
##### M:GSoft.Dynamite.Search.BestBetInfo.#ctor

 Default constructor for serialization purposes only 



---
##### M:GSoft.Dynamite.Search.BestBetInfo.#ctor(System.String,System.Uri,System.String)

 Creates a new [[|T:GSoft.Dynamite.Search.BestBetInfo]]

|Name | Description |
|-----|------|
|title: |The title|
|Name | Description |
|-----|------|
|url: |The URL|
|Name | Description |
|-----|------|
|description: |A description|


---
##### P:GSoft.Dynamite.Search.BestBetInfo.Title

 Best bet title 



---
##### P:GSoft.Dynamite.Search.BestBetInfo.Url

 Best bet URL 



---
##### P:GSoft.Dynamite.Search.BestBetInfo.Description

 Best bet description 



---
##### P:GSoft.Dynamite.Search.BestBetInfo.IsVisualBestBet

 Whether the promoted result should be shown as images. False by default. 



---
##### P:GSoft.Dynamite.Search.BestBetInfo.DeleteIfUnused

 Whether, if unused, it should get automatically deleted. False by default. 



---
# T:GSoft.Dynamite.Search.IQueryRuleHelper

 Search query rule utilities 



---
##### M:GSoft.Dynamite.Search.IQueryRuleHelper.GetQueryRulesByName(Microsoft.SharePoint.SPSite,System.String,Microsoft.Office.Server.Search.Administration.SearchObjectLevel)

 Get all query rules matching the display name in the search level 

|Name | Description |
|-----|------|
|contextSite: |The current site collection.|
|Name | Description |
|-----|------|
|displayName: |The query rule display name.|
|Name | Description |
|-----|------|
|level: |The search level.|
Returns: A list of query rules



---
##### M:GSoft.Dynamite.Search.IQueryRuleHelper.EnsureQueryRule(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Search.QueryRuleInfo,Microsoft.Office.Server.Search.Administration.SearchObjectLevel)

 Creates a query rule object for the search level. 

|Name | Description |
|-----|------|
|site: |The current site collection.|
|Name | Description |
|-----|------|
|queryRuleMetadata: |The query rule definition.|
|Name | Description |
|-----|------|
|level: |The search level object.|
Returns: The new query rule object.



---
##### M:GSoft.Dynamite.Search.IQueryRuleHelper.DeleteQueryRule(Microsoft.SharePoint.SPSite,System.String,Microsoft.Office.Server.Search.Administration.SearchObjectLevel)

 Delete all query rules corresponding to the display name 

|Name | Description |
|-----|------|
|site: |The current site collection.|
|Name | Description |
|-----|------|
|displayName: |The query rule name.|
|Name | Description |
|-----|------|
|level: |The search level.|


---
##### M:GSoft.Dynamite.Search.IQueryRuleHelper.EnsureBestBet(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Search.BestBetInfo,Microsoft.Office.Server.Search.Administration.SearchObjectLevel)

 Ensure a search best bet 

|Name | Description |
|-----|------|
|site: |The current site collection|
|Name | Description |
|-----|------|
|bestBetDefinition: |The best best metadata|
|Name | Description |
|-----|------|
|level: |The search object level.|
Returns: The best bet object.



---
##### M:GSoft.Dynamite.Search.IQueryRuleHelper.CreatePromotedResultAction(Microsoft.Office.Server.Search.Query.Rules.QueryRule,System.Guid)

 Create a promoted link action for a a query rule 

|Name | Description |
|-----|------|
|rule: |The query rule object|
|Name | Description |
|-----|------|
|bestBetId: |The bestBetIds|


---
##### M:GSoft.Dynamite.Search.IQueryRuleHelper.CreateChangeQueryAction(Microsoft.Office.Server.Search.Query.Rules.QueryRule,System.String,System.Guid)

 Create a change query action for a Query Rule 

|Name | Description |
|-----|------|
|rule: |The query rule object|
|Name | Description |
|-----|------|
|queryTemplate: |The search query template in KQL format|
|Name | Description |
|-----|------|
|resultSourceId: |The search result source Id|


---
##### M:GSoft.Dynamite.Search.IQueryRuleHelper.CreateResultBlockAction(Microsoft.Office.Server.Search.Query.Rules.QueryRule,System.String,System.String,System.Guid,System.String,System.String)

 Create a result block query action for a Query Rule 

|Name | Description |
|-----|------|
|rule: |The query rule object|
|Name | Description |
|-----|------|
|blockTitle: |The result block Title|
|Name | Description |
|-----|------|
|queryTemplate: |The search query template in KQL format|
|Name | Description |
|-----|------|
|resultSourceId: |The search result source Id|
|Name | Description |
|-----|------|
|routingLabel: |A routing label for a content search WebPart|
|Name | Description |
|-----|------|
|numberOfItems: |The number of result to retrieve|


---
# T:GSoft.Dynamite.Search.QueryRuleInfo

 Query rule definition 



---
##### M:GSoft.Dynamite.Search.QueryRuleInfo.#ctor

 Default constructor for serialization purposes only 



---
##### M:GSoft.Dynamite.Search.QueryRuleInfo.#ctor(System.String)

 Creates a new query rule definition 

|Name | Description |
|-----|------|
|displayName: |Display name|


---
##### P:GSoft.Dynamite.Search.QueryRuleInfo.DisplayName

 Display name of query rule 



---
##### P:GSoft.Dynamite.Search.QueryRuleInfo.IsActive

 Should the rule be active upon creation? 



---
##### P:GSoft.Dynamite.Search.QueryRuleInfo.StartDate

 Optional start date for query rule schedule 



---
##### P:GSoft.Dynamite.Search.QueryRuleInfo.EndDate

 Optional end date for query rule schedule 



---
##### P:GSoft.Dynamite.Search.QueryRuleInfo.OverwriteIfAlreadyExists

 Defines the upgrade behavior of this query rule definition. False by default to protect user customizations. Set to true to force re-creation of query rule when you use SearchHelper.EnsureQueryRule. 



---
# T:GSoft.Dynamite.Search.QueryRuleHelper

 Search query rule utilities 



---
##### M:GSoft.Dynamite.Search.QueryRuleHelper.#ctor(GSoft.Dynamite.Search.ISearchHelper)

 Default constructor 

|Name | Description |
|-----|------|
|searchHelper: |The search helper instance|


---
##### M:GSoft.Dynamite.Search.QueryRuleHelper.GetQueryRulesByName(Microsoft.SharePoint.SPSite,System.String,Microsoft.Office.Server.Search.Administration.SearchObjectLevel)

 Get all query rules matching the display name in the search level 

|Name | Description |
|-----|------|
|contextSite: |The current site collection.|
|Name | Description |
|-----|------|
|displayName: |The query rule display name.|
|Name | Description |
|-----|------|
|level: |The search level.|
Returns: A list of query rules



---
##### M:GSoft.Dynamite.Search.QueryRuleHelper.EnsureQueryRule(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Search.QueryRuleInfo,Microsoft.Office.Server.Search.Administration.SearchObjectLevel)

 Creates a query rule object for the search level. If the rule already exists, if may be overwritten, depending on the QueryRuleInfo upgrade behavior definition (the OverwriteIfAlreadyExists flag is false by default). 

|Name | Description |
|-----|------|
|site: |The current site collection.|
|Name | Description |
|-----|------|
|queryRuleMetadata: |The query rule definition.|
|Name | Description |
|-----|------|
|level: |The search level object.|
Returns: The new query rule object.



---
##### M:GSoft.Dynamite.Search.QueryRuleHelper.DeleteQueryRule(Microsoft.SharePoint.SPSite,System.String,Microsoft.Office.Server.Search.Administration.SearchObjectLevel)

 Delete all query rules corresponding to the display name 

|Name | Description |
|-----|------|
|site: |The current site collection.|
|Name | Description |
|-----|------|
|displayName: |The query rule name.|
|Name | Description |
|-----|------|
|level: |The search level.|


---
##### M:GSoft.Dynamite.Search.QueryRuleHelper.EnsureBestBet(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Search.BestBetInfo,Microsoft.Office.Server.Search.Administration.SearchObjectLevel)

 Ensure a search best bet 

|Name | Description |
|-----|------|
|site: |The current site collection|
|Name | Description |
|-----|------|
|bestBetDefinition: |The best best metadata|
|Name | Description |
|-----|------|
|level: |The search object level.|
Returns: The best bet object.



---
##### M:GSoft.Dynamite.Search.QueryRuleHelper.GetCrawledPropertyByName(Microsoft.SharePoint.SPSite,System.String)

 Get a crawled property by name 

|Name | Description |
|-----|------|
|site: |The context site|
|Name | Description |
|-----|------|
|crawledPropertyName: |The crawl property name|
Returns: The crawled property



---
##### M:GSoft.Dynamite.Search.QueryRuleHelper.CreateChangeQueryAction(Microsoft.Office.Server.Search.Query.Rules.QueryRule,System.String,System.Guid)

 Create a change query action for a Query Rule 

|Name | Description |
|-----|------|
|rule: |The query rule object|
|Name | Description |
|-----|------|
|queryTemplate: |The search query template in KQL format|
|Name | Description |
|-----|------|
|resultSourceId: |The search result source Id|


---
##### M:GSoft.Dynamite.Search.QueryRuleHelper.CreateResultBlockAction(Microsoft.Office.Server.Search.Query.Rules.QueryRule,System.String,System.String,System.Guid,System.String,System.String)

 Create a result block query action for a Query Rule 

|Name | Description |
|-----|------|
|rule: |The query rule object|
|Name | Description |
|-----|------|
|blockTitle: |The result block Title|
|Name | Description |
|-----|------|
|queryTemplate: |The search query template in KQL format|
|Name | Description |
|-----|------|
|resultSourceId: |The search result source Id|
|Name | Description |
|-----|------|
|routingLabel: |A routing label for a content search WebPart|
|Name | Description |
|-----|------|
|numberOfItems: |The number of result to retrieve|


---
##### M:GSoft.Dynamite.Search.QueryRuleHelper.CreatePromotedResultAction(Microsoft.Office.Server.Search.Query.Rules.QueryRule,System.Guid)

 Create a promoted link action for a a query rule 

|Name | Description |
|-----|------|
|rule: |The query rule object|
|Name | Description |
|-----|------|
|bestBetId: |The bestBetIds|


---
##### M:GSoft.Dynamite.Search.QueryRuleHelper.GetQueryRules(Microsoft.Office.Server.Search.Administration.SearchServiceApplication,Microsoft.Office.Server.Search.Administration.SearchObjectLevel,Microsoft.SharePoint.SPWeb)

 Get all query rules for a search level. 

|Name | Description |
|-----|------|
|ssa: |The search service.|
|Name | Description |
|-----|------|
|level: |The search object level.|
|Name | Description |
|-----|------|
|contextWeb: |The SPWeb context.|
Returns: A query rule collection.



---
# T:GSoft.Dynamite.ValueTypes.Readers.BooleanValueReader

 Reads bool-based field values 



---
# T:GSoft.Dynamite.ValueTypes.Readers.BaseValueReader`1

 Defines the generic contract for all ValueType readers 

# T

The associated value type

---


---
# T:GSoft.Dynamite.ValueTypes.Readers.IBaseValueReader

 Marker interface for implementations of BaseValueReader of T 



---
##### P:GSoft.Dynamite.ValueTypes.Readers.IBaseValueReader.AssociatedValueType

 The value type this reader knows how to read from SharePoint elements 



---
##### M:GSoft.Dynamite.ValueTypes.Readers.BaseValueReader`1.ReadValueFromListItem(Microsoft.SharePoint.SPListItem,System.String)

 Reads a field value from a list item 

|Name | Description |
|-----|------|
|item: |The list item we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field in the item's columns|
Returns: The value extracted from the list item's field



---
##### M:GSoft.Dynamite.ValueTypes.Readers.BaseValueReader`1.ReadValueFromListItemVersion(Microsoft.SharePoint.SPListItemVersion,System.String)

 Reads a field value from a list item version 

|Name | Description |
|-----|------|
|itemVersion: |The list item version we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field in the item's columns|
Returns: The value extracted from the list item's field



---
##### M:GSoft.Dynamite.ValueTypes.Readers.BaseValueReader`1.ReadValueFromCamlResultDataRow(Microsoft.SharePoint.SPWeb,System.Data.DataRow,System.String)

 Reads a field value from a DataRow returned by a CAML query 

|Name | Description |
|-----|------|
|web: |The context's web|
|Name | Description |
|-----|------|
|dataRowFromCamlResult: |The CAML-query-result data row we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field among the data row cells|
Returns: The value extracted from the data row's corresponding cell



---
##### P:GSoft.Dynamite.ValueTypes.Readers.BaseValueReader`1.AssociatedValueType

 The ValueType with which the reader is compatible 



---
##### M:GSoft.Dynamite.ValueTypes.Readers.BooleanValueReader.ReadValueFromListItem(Microsoft.SharePoint.SPListItem,System.String)

 Reads a field value from a list item 

|Name | Description |
|-----|------|
|item: |The list item we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field in the item's columns|
Returns: The value extracted from the list item's field



---
##### M:GSoft.Dynamite.ValueTypes.Readers.BooleanValueReader.ReadValueFromListItemVersion(Microsoft.SharePoint.SPListItemVersion,System.String)

 Reads a field value from a list item version 

|Name | Description |
|-----|------|
|itemVersion: |The list item version we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field in the item's columns|
Returns: The value extracted from the list item's field



---
##### M:GSoft.Dynamite.ValueTypes.Readers.BooleanValueReader.ReadValueFromCamlResultDataRow(Microsoft.SharePoint.SPWeb,System.Data.DataRow,System.String)

 Reads a field value from a DataRow returned by a CAML query 

|Name | Description |
|-----|------|
|web: |The context's web|
|Name | Description |
|-----|------|
|dataRowFromCamlResult: |The CAML-query-result data row we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field among the data row cells|
Returns: The value extracted from the data row's corresponding cell



---
# T:GSoft.Dynamite.ValueTypes.Readers.TaxonomyValueCollectionReader

 Reads TaxonomyMulti-based field values 



---
##### M:GSoft.Dynamite.ValueTypes.Readers.TaxonomyValueCollectionReader.ReadValueFromListItem(Microsoft.SharePoint.SPListItem,System.String)

 Reads a field value from a list item 

|Name | Description |
|-----|------|
|item: |The list item we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field in the item's columns|
Returns: The value extracted from the list item's field



---
##### M:GSoft.Dynamite.ValueTypes.Readers.TaxonomyValueCollectionReader.ReadValueFromListItemVersion(Microsoft.SharePoint.SPListItemVersion,System.String)

 Reads a field value from a list item version 

|Name | Description |
|-----|------|
|itemVersion: |The list item version we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field in the item's columns|
Returns: The ImageValue extracted from the list item's field



---
##### M:GSoft.Dynamite.ValueTypes.Readers.TaxonomyValueCollectionReader.ReadValueFromCamlResultDataRow(Microsoft.SharePoint.SPWeb,System.Data.DataRow,System.String)

 Reads a field value from a DataRow returned by a CAML query 

|Name | Description |
|-----|------|
|web: |The context's web|
|Name | Description |
|-----|------|
|dataRowFromCamlResult: |The CAML-query-result data row we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field among the data row cells|
Returns: The value extracted from the data row's corresponding cell



---
# T:GSoft.Dynamite.ValueTypes.Readers.TaxonomyValueReader

 Reads Taxonomy-based field values 



---
##### M:GSoft.Dynamite.ValueTypes.Readers.TaxonomyValueReader.ReadValueFromListItem(Microsoft.SharePoint.SPListItem,System.String)

 Reads a field value from a list item 

|Name | Description |
|-----|------|
|item: |The list item we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field in the item's columns|
Returns: The value extracted from the list item's field



---
##### M:GSoft.Dynamite.ValueTypes.Readers.TaxonomyValueReader.ReadValueFromListItemVersion(Microsoft.SharePoint.SPListItemVersion,System.String)

 Reads a field value from a list item version 

|Name | Description |
|-----|------|
|itemVersion: |The list item version we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field in the item's columns|
Returns: The ImageValue extracted from the list item's field



---
##### M:GSoft.Dynamite.ValueTypes.Readers.TaxonomyValueReader.ReadValueFromCamlResultDataRow(Microsoft.SharePoint.SPWeb,System.Data.DataRow,System.String)

 Reads a field value from a DataRow returned by a CAML query 

|Name | Description |
|-----|------|
|web: |The context's web|
|Name | Description |
|-----|------|
|dataRowFromCamlResult: |The CAML-query-result data row we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field among the data row cells|
Returns: The value extracted from the data row's corresponding cell



---
# T:GSoft.Dynamite.ValueTypes.Readers.LookupValueCollectionReader

 Reads LookupMulti-based field values 



---
##### M:GSoft.Dynamite.ValueTypes.Readers.LookupValueCollectionReader.ReadValueFromListItem(Microsoft.SharePoint.SPListItem,System.String)

 Reads a field value from a list item 

|Name | Description |
|-----|------|
|item: |The list item we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field in the item's columns|
Returns: The value extracted from the list item's field



---
##### M:GSoft.Dynamite.ValueTypes.Readers.LookupValueCollectionReader.ReadValueFromListItemVersion(Microsoft.SharePoint.SPListItemVersion,System.String)

 Reads a field value from a list item version 

|Name | Description |
|-----|------|
|itemVersion: |The list item version we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field in the item's columns|
Returns: The ImageValue extracted from the list item's field



---
##### M:GSoft.Dynamite.ValueTypes.Readers.LookupValueCollectionReader.ReadValueFromCamlResultDataRow(Microsoft.SharePoint.SPWeb,System.Data.DataRow,System.String)

 Reads a field value from a DataRow returned by a CAML query 

|Name | Description |
|-----|------|
|web: |The context's web|
|Name | Description |
|-----|------|
|dataRowFromCamlResult: |The CAML-query-result data row we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field among the data row cells|
Returns: The value extracted from the data row's corresponding cell



---
# T:GSoft.Dynamite.ValueTypes.Readers.UserValueCollectionReader

 Reads UserMulti-based field values 



---
##### M:GSoft.Dynamite.ValueTypes.Readers.UserValueCollectionReader.ReadValueFromListItem(Microsoft.SharePoint.SPListItem,System.String)

 Reads a field value from a list item 

|Name | Description |
|-----|------|
|item: |The list item we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field in the item's columns|
Returns: The value extracted from the list item's field



---
##### M:GSoft.Dynamite.ValueTypes.Readers.UserValueCollectionReader.ReadValueFromListItemVersion(Microsoft.SharePoint.SPListItemVersion,System.String)

 Reads a field value from a list item version 

|Name | Description |
|-----|------|
|itemVersion: |The list item version we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field in the item's columns|
Returns: The ImageValue extracted from the list item's field



---
##### M:GSoft.Dynamite.ValueTypes.Readers.UserValueCollectionReader.ReadValueFromCamlResultDataRow(Microsoft.SharePoint.SPWeb,System.Data.DataRow,System.String)

 Reads a field value from a DataRow returned by a CAML query 

|Name | Description |
|-----|------|
|web: |The context's web|
|Name | Description |
|-----|------|
|dataRowFromCamlResult: |The CAML-query-result data row we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field among the data row cells|
Returns: The value extracted from the data row's corresponding cell



---
# T:GSoft.Dynamite.ValueTypes.Readers.LookupValueReader

 Reads Lookup-based field values 



---
##### M:GSoft.Dynamite.ValueTypes.Readers.LookupValueReader.ReadValueFromListItem(Microsoft.SharePoint.SPListItem,System.String)

 Reads a field value from a list item 

|Name | Description |
|-----|------|
|item: |The list item we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field in the item's columns|
Returns: The value extracted from the list item's field



---
##### M:GSoft.Dynamite.ValueTypes.Readers.LookupValueReader.ReadValueFromListItemVersion(Microsoft.SharePoint.SPListItemVersion,System.String)

 Reads a field value from a list item version 

|Name | Description |
|-----|------|
|itemVersion: |The list item version we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field in the item's columns|
Returns: The ImageValue extracted from the list item's field



---
##### M:GSoft.Dynamite.ValueTypes.Readers.LookupValueReader.ReadValueFromCamlResultDataRow(Microsoft.SharePoint.SPWeb,System.Data.DataRow,System.String)

 Reads a field value from a DataRow returned by a CAML query 

|Name | Description |
|-----|------|
|web: |The context's web|
|Name | Description |
|-----|------|
|dataRowFromCamlResult: |The CAML-query-result data row we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field among the data row cells|
Returns: The value extracted from the data row's corresponding cell



---
# T:GSoft.Dynamite.ValueTypes.Readers.PrincipalValueReader

 Reads User-based field values 



---
##### M:GSoft.Dynamite.ValueTypes.Readers.PrincipalValueReader.ReadValueFromListItem(Microsoft.SharePoint.SPListItem,System.String)

 Reads a field value from a list item 

|Name | Description |
|-----|------|
|item: |The list item we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field in the item's columns|
Returns: The value extracted from the list item's field



---
##### M:GSoft.Dynamite.ValueTypes.Readers.PrincipalValueReader.ReadValueFromListItemVersion(Microsoft.SharePoint.SPListItemVersion,System.String)

 Reads a field value from a list item version 

|Name | Description |
|-----|------|
|itemVersion: |The list item version we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field in the item's columns|
Returns: The ImageValue extracted from the list item's field



---
##### M:GSoft.Dynamite.ValueTypes.Readers.PrincipalValueReader.ReadValueFromCamlResultDataRow(Microsoft.SharePoint.SPWeb,System.Data.DataRow,System.String)

 Reads a field value from a DataRow returned by a CAML query 

|Name | Description |
|-----|------|
|web: |The context's web|
|Name | Description |
|-----|------|
|dataRowFromCamlResult: |The CAML-query-result data row we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field among the data row cells|
Returns: The value extracted from the data row's corresponding cell



---
# T:GSoft.Dynamite.ValueTypes.Readers.UserValueReader

 Reads User-based field values 



---
##### M:GSoft.Dynamite.ValueTypes.Readers.UserValueReader.ReadValueFromListItem(Microsoft.SharePoint.SPListItem,System.String)

 Reads a field value from a list item 

|Name | Description |
|-----|------|
|item: |The list item we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field in the item's columns|
Returns: The value extracted from the list item's field



---
##### M:GSoft.Dynamite.ValueTypes.Readers.UserValueReader.ReadValueFromListItemVersion(Microsoft.SharePoint.SPListItemVersion,System.String)

 Reads a field value from a list item version 

|Name | Description |
|-----|------|
|itemVersion: |The list item version we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field in the item's columns|
Returns: The ImageValue extracted from the list item's field



---
##### M:GSoft.Dynamite.ValueTypes.Readers.UserValueReader.ReadValueFromCamlResultDataRow(Microsoft.SharePoint.SPWeb,System.Data.DataRow,System.String)

 Reads a field value from a DataRow returned by a CAML query 

|Name | Description |
|-----|------|
|web: |The context's web|
|Name | Description |
|-----|------|
|dataRowFromCamlResult: |The CAML-query-result data row we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field among the data row cells|
Returns: The value extracted from the data row's corresponding cell



---
# T:GSoft.Dynamite.ValueTypes.Readers.MediaValueReader

 Reads Media-based field values (audio and video) 



---
##### M:GSoft.Dynamite.ValueTypes.Readers.MediaValueReader.ReadValueFromListItem(Microsoft.SharePoint.SPListItem,System.String)

 Reads a field value from a list item 

|Name | Description |
|-----|------|
|item: |The list item we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field in the item's columns|
Returns: The value extracted from the list item's field



---
##### M:GSoft.Dynamite.ValueTypes.Readers.MediaValueReader.ReadValueFromListItemVersion(Microsoft.SharePoint.SPListItemVersion,System.String)

 Reads a field value from a list item version 

|Name | Description |
|-----|------|
|itemVersion: |The list item version we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field in the item's columns|
Returns: The ImageValue extracted from the list item's field



---
##### M:GSoft.Dynamite.ValueTypes.Readers.MediaValueReader.ReadValueFromCamlResultDataRow(Microsoft.SharePoint.SPWeb,System.Data.DataRow,System.String)

 Reads a field value from a DataRow returned by a CAML query 

|Name | Description |
|-----|------|
|web: |The context's web|
|Name | Description |
|-----|------|
|dataRowFromCamlResult: |The CAML-query-result data row we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field among the data row cells|
Returns: The value extracted from the data row's corresponding cell



---
# T:GSoft.Dynamite.ValueTypes.Readers.IntegerValueReader

 Reads integer-based field values 



---
##### M:GSoft.Dynamite.ValueTypes.Readers.IntegerValueReader.ReadValueFromListItem(Microsoft.SharePoint.SPListItem,System.String)

 Reads a field value from a list item 

|Name | Description |
|-----|------|
|item: |The list item we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field in the item's columns|
Returns: The value extracted from the list item's field



---
##### M:GSoft.Dynamite.ValueTypes.Readers.IntegerValueReader.ReadValueFromListItemVersion(Microsoft.SharePoint.SPListItemVersion,System.String)

 Reads a field value from a list item version 

|Name | Description |
|-----|------|
|itemVersion: |The list item version we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field in the item's columns|
Returns: The value extracted from the list item's field



---
##### M:GSoft.Dynamite.ValueTypes.Readers.IntegerValueReader.ReadValueFromCamlResultDataRow(Microsoft.SharePoint.SPWeb,System.Data.DataRow,System.String)

 Reads a field value from a DataRow returned by a CAML query 

|Name | Description |
|-----|------|
|web: |The context's web|
|Name | Description |
|-----|------|
|dataRowFromCamlResult: |The CAML-query-result data row we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field among the data row cells|
Returns: The value extracted from the data row's corresponding cell



---
# T:GSoft.Dynamite.ValueTypes.Readers.GuidValueReader

 Reads Guid-based field values 



---
##### M:GSoft.Dynamite.ValueTypes.Readers.GuidValueReader.ReadValueFromListItem(Microsoft.SharePoint.SPListItem,System.String)

 Reads a field value from a list item 

|Name | Description |
|-----|------|
|item: |The list item we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field in the item's columns|
Returns: The value extracted from the list item's field



---
##### M:GSoft.Dynamite.ValueTypes.Readers.GuidValueReader.ReadValueFromListItemVersion(Microsoft.SharePoint.SPListItemVersion,System.String)

 Reads a field value from a list item version 

|Name | Description |
|-----|------|
|itemVersion: |The list item version we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field in the item's columns|
Returns: The value extracted from the list item's field



---
##### M:GSoft.Dynamite.ValueTypes.Readers.GuidValueReader.ReadValueFromCamlResultDataRow(Microsoft.SharePoint.SPWeb,System.Data.DataRow,System.String)

 Reads a field value from a DataRow returned by a CAML query 

|Name | Description |
|-----|------|
|web: |The context's web|
|Name | Description |
|-----|------|
|dataRowFromCamlResult: |The CAML-query-result data row we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field among the data row cells|
Returns: The value extracted from the data row's corresponding cell



---
# T:GSoft.Dynamite.ValueTypes.Readers.DateTimeValueReader

 Reads DateTime-based field values 



---
##### M:GSoft.Dynamite.ValueTypes.Readers.DateTimeValueReader.ReadValueFromListItem(Microsoft.SharePoint.SPListItem,System.String)

 Reads a field value from a list item 

|Name | Description |
|-----|------|
|item: |The list item we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field in the item's columns|
Returns: The value extracted from the list item's field



---
##### M:GSoft.Dynamite.ValueTypes.Readers.DateTimeValueReader.ReadValueFromListItemVersion(Microsoft.SharePoint.SPListItemVersion,System.String)

 Reads a field value from a list item version 

|Name | Description |
|-----|------|
|itemVersion: |The list item version we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field in the item's columns|
Returns: The value extracted from the list item's field



---
##### M:GSoft.Dynamite.ValueTypes.Readers.DateTimeValueReader.ReadValueFromCamlResultDataRow(Microsoft.SharePoint.SPWeb,System.Data.DataRow,System.String)

 Reads a field value from a DataRow returned by a CAML query 

|Name | Description |
|-----|------|
|web: |The context's web|
|Name | Description |
|-----|------|
|dataRowFromCamlResult: |The CAML-query-result data row we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field among the data row cells|
Returns: The value extracted from the data row's corresponding cell



---
# T:GSoft.Dynamite.ValueTypes.Writers.FieldValueReader

 Handles reading values from a SharePoint list item, from a DataRow obtained from a CAML query over list items or from a DataRow obtained from a Search query. 



---
# T:GSoft.Dynamite.ValueTypes.Readers.IFieldValueReader

 Handles reading values from a SharePoint list item, from a DataRow obtained from a CAML query over list items or from a DataRow obtained from a Search query. 



---
##### M:GSoft.Dynamite.ValueTypes.Readers.IFieldValueReader.ReadValueFromListItem``1(Microsoft.SharePoint.SPListItem,System.String)

 Reads a field value from a list item 

# T

The field's associated value type

---
|Name | Description |
|-----|------|
|item: |The list item we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field in the item's columns|
Returns: The value extracted from the list item's field



---
##### M:GSoft.Dynamite.ValueTypes.Readers.IFieldValueReader.ReadValueFromListItemVersion``1(Microsoft.SharePoint.SPListItemVersion,System.String)

 Reads a field value from a list item version 

# T

The field's associated value type

---
|Name | Description |
|-----|------|
|itemVersion: |The list item version we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field in the item's columns|
Returns: The value extracted from the list item's field



---
##### M:GSoft.Dynamite.ValueTypes.Readers.IFieldValueReader.ReadValueFromCamlResultDataRow``1(System.Data.DataRow,System.String)

 Reads a field value from a DataRow returned by a CAML query 

# T

The field's associated value type

---
|Name | Description |
|-----|------|
|dataRowFromCamlResult: |The CAML-query-result data row we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field among the data row cells|
Returns: The value extracted from the data row's corresponding cell



---
##### M:GSoft.Dynamite.ValueTypes.Readers.IFieldValueReader.GetValueReaderForType(System.Type)

 Gets the registered value reader instance for the specified type 

|Name | Description |
|-----|------|
|valueType: |The value type we wish to read|
Returns: The value reader that you should then cast down to a generic BaseValueReader of Type valueType



---
##### M:GSoft.Dynamite.ValueTypes.Writers.FieldValueReader.#ctor(System.Collections.Generic.IList{GSoft.Dynamite.ValueTypes.Readers.IBaseValueReader})

 Creates a new instance of [[|T:GSoft.Dynamite.ValueTypes.Writers.FieldValueReader]]

|Name | Description |
|-----|------|
|readers: |All registered value readers for specific value types|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.FieldValueReader.ReadValueFromListItem``1(Microsoft.SharePoint.SPListItem,System.String)

 Reads a field value from a list item 

# T

The field's associated value type

---
|Name | Description |
|-----|------|
|item: |The list item we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field in the item's columns|
Returns: The value extracted from the list item's field



---
##### M:GSoft.Dynamite.ValueTypes.Writers.FieldValueReader.ReadValueFromListItemVersion``1(Microsoft.SharePoint.SPListItemVersion,System.String)

 Reads a field value from a list item version 

# T

The field's associated value type

---
|Name | Description |
|-----|------|
|itemVersion: |The list item version we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field in the item's columns|
Returns: The value extracted from the list item's field



---
##### M:GSoft.Dynamite.ValueTypes.Writers.FieldValueReader.ReadValueFromCamlResultDataRow``1(System.Data.DataRow,System.String)

 Reads a field value from a DataRow returned by a CAML query 

# T

The field's associated value type

---
|Name | Description |
|-----|------|
|dataRowFromCamlResult: |The CAML-query-result data row we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field among the data row cells|
Returns: The value extracted from the data row's corresponding cell



---
##### M:GSoft.Dynamite.ValueTypes.Writers.FieldValueReader.GetValueReaderForType(System.Type)

 Gets the registered value reader instance for the specified type 

|Name | Description |
|-----|------|
|valueType: |The value type we wish to read|
Returns: The value reader that you should then cast down to a generic BaseValueReader of Type valueType



---
# T:GSoft.Dynamite.ValueTypes.Readers.UrlValueReader

 Reads URL-based field values 



---
##### M:GSoft.Dynamite.ValueTypes.Readers.UrlValueReader.ReadValueFromListItem(Microsoft.SharePoint.SPListItem,System.String)

 Reads a field value from a list item 

|Name | Description |
|-----|------|
|item: |The list item we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field in the item's columns|
Returns: The value extracted from the list item's field



---
##### M:GSoft.Dynamite.ValueTypes.Readers.UrlValueReader.ReadValueFromListItemVersion(Microsoft.SharePoint.SPListItemVersion,System.String)

 Reads a field value from a list item version 

|Name | Description |
|-----|------|
|itemVersion: |The list item version we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field in the item's columns|
Returns: The ImageValue extracted from the list item's field



---
##### M:GSoft.Dynamite.ValueTypes.Readers.UrlValueReader.ReadValueFromCamlResultDataRow(Microsoft.SharePoint.SPWeb,System.Data.DataRow,System.String)

 Reads a field value from a DataRow returned by a CAML query 

|Name | Description |
|-----|------|
|web: |The context's web|
|Name | Description |
|-----|------|
|dataRowFromCamlResult: |The CAML-query-result data row we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field among the data row cells|
Returns: The value extracted from the data row's corresponding cell



---
# T:GSoft.Dynamite.ValueTypes.Readers.ImageValueReader

 Reads PublishingImage-based field values 



---
##### M:GSoft.Dynamite.ValueTypes.Readers.ImageValueReader.ReadValueFromListItem(Microsoft.SharePoint.SPListItem,System.String)

 Reads a field value from a list item 

|Name | Description |
|-----|------|
|item: |The list item we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field in the item's columns|
Returns: The value extracted from the list item's field



---
##### M:GSoft.Dynamite.ValueTypes.Readers.ImageValueReader.ReadValueFromListItemVersion(Microsoft.SharePoint.SPListItemVersion,System.String)

 Reads a field value from a list item version 

|Name | Description |
|-----|------|
|itemVersion: |The list item version we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field in the item's columns|
Returns: The ImageValue extracted from the list item's field



---
##### M:GSoft.Dynamite.ValueTypes.Readers.ImageValueReader.ReadValueFromCamlResultDataRow(Microsoft.SharePoint.SPWeb,System.Data.DataRow,System.String)

 Reads a field value from a DataRow returned by a CAML query 

|Name | Description |
|-----|------|
|web: |The context's web|
|Name | Description |
|-----|------|
|dataRowFromCamlResult: |The CAML-query-result data row we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field among the data row cells|
Returns: The value extracted from the data row's corresponding cell



---
# T:GSoft.Dynamite.ValueTypes.Readers.DoubleValueReader

 Reads double-based field values 



---
##### M:GSoft.Dynamite.ValueTypes.Readers.DoubleValueReader.ReadValueFromListItem(Microsoft.SharePoint.SPListItem,System.String)

 Reads a field value from a list item 

|Name | Description |
|-----|------|
|item: |The list item we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field in the item's columns|
Returns: The value extracted from the list item's field



---
##### M:GSoft.Dynamite.ValueTypes.Readers.DoubleValueReader.ReadValueFromListItemVersion(Microsoft.SharePoint.SPListItemVersion,System.String)

 Reads a field value from a list item version 

|Name | Description |
|-----|------|
|itemVersion: |The list item version we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field in the item's columns|
Returns: The value extracted from the list item's field



---
##### M:GSoft.Dynamite.ValueTypes.Readers.DoubleValueReader.ReadValueFromCamlResultDataRow(Microsoft.SharePoint.SPWeb,System.Data.DataRow,System.String)

 Reads a field value from a DataRow returned by a CAML query 

|Name | Description |
|-----|------|
|web: |The context's web|
|Name | Description |
|-----|------|
|dataRowFromCamlResult: |The CAML-query-result data row we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field among the data row cells|
Returns: The value extracted from the data row's corresponding cell



---
# T:GSoft.Dynamite.ValueTypes.Writers.StringValueReader

 Reads string-based field values 



---
##### M:GSoft.Dynamite.ValueTypes.Writers.StringValueReader.ReadValueFromListItem(Microsoft.SharePoint.SPListItem,System.String)

 Reads a field value from a list item 

|Name | Description |
|-----|------|
|item: |The list item we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field in the item's columns|
Returns: The value extracted from the list item's field



---
##### M:GSoft.Dynamite.ValueTypes.Writers.StringValueReader.ReadValueFromListItemVersion(Microsoft.SharePoint.SPListItemVersion,System.String)

 Reads a field value from a list item version 

|Name | Description |
|-----|------|
|itemVersion: |The list item version we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field in the item's columns|
Returns: The value extracted from the list item's field



---
##### M:GSoft.Dynamite.ValueTypes.Writers.StringValueReader.ReadValueFromCamlResultDataRow(Microsoft.SharePoint.SPWeb,System.Data.DataRow,System.String)

 Reads a field value from a DataRow returned by a CAML query 

|Name | Description |
|-----|------|
|web: |The context's web|
|Name | Description |
|-----|------|
|dataRowFromCamlResult: |The CAML-query-result data row we want to extract a field value from|
|Name | Description |
|-----|------|
|fieldInternalName: |The key to find the field among the data row cells|
Returns: The value extracted from the data row's corresponding cell



---
# T:GSoft.Dynamite.ValueTypes.Writers.DateTimeValueWriter

 Writes DateTime-based values to SharePoint list items, field definition's DefaultValue and folder MetadataDefaults. 



---
# T:GSoft.Dynamite.ValueTypes.Writers.BaseValueWriter`1

 Defines the generic contract for all ValueType writers 

# T

The writer's associated value type

---


---
# T:GSoft.Dynamite.ValueTypes.Writers.IBaseValueWriter

 Defines the generic contract for all ValueType writers 



---
##### M:GSoft.Dynamite.ValueTypes.Writers.IBaseValueWriter.WriteValueToListItem(Microsoft.SharePoint.SPListItem,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a field value to a SPListItem 

|Name | Description |
|-----|------|
|item: |The SharePoint List Item|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.IBaseValueWriter.WriteValueToFieldDefault(Microsoft.SharePoint.SPFieldCollection,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a field value as an SPField's default value 

|Name | Description |
|-----|------|
|parentFieldCollection: |The parent field collection within which we can find the specific field to update|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.IBaseValueWriter.WriteValueToFolderDefault(Microsoft.SharePoint.SPFolder,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a field value as an SPFolder's default column value 

|Name | Description |
|-----|------|
|folder: |The folder for which we wish to update a field's default value|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
##### P:GSoft.Dynamite.ValueTypes.Writers.IBaseValueWriter.AssociatedValueType

 The ValueType with which the writer is compatible 



---
##### M:GSoft.Dynamite.ValueTypes.Writers.BaseValueWriter`1.WriteValueToListItem(Microsoft.SharePoint.SPListItem,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a field value to a SPListItem 

|Name | Description |
|-----|------|
|item: |The SharePoint List Item|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.BaseValueWriter`1.WriteValueToFieldDefault(Microsoft.SharePoint.SPFieldCollection,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a field value as an SPField's default value 

|Name | Description |
|-----|------|
|parentFieldCollection: |The parent field collection within which we can find the specific field to update|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.BaseValueWriter`1.WriteValueToFolderDefault(Microsoft.SharePoint.SPFolder,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a field value as an SPFolder's default column value 

|Name | Description |
|-----|------|
|folder: |The folder for which we wish to update a field's default value|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
##### P:GSoft.Dynamite.ValueTypes.Writers.BaseValueWriter`1.AssociatedValueType

 The ValueType with which the writer is compatible 



---
##### M:GSoft.Dynamite.ValueTypes.Writers.DateTimeValueWriter.WriteValueToListItem(Microsoft.SharePoint.SPListItem,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a string field value to a SPListItem 

|Name | Description |
|-----|------|
|item: |The SharePoint List Item|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.DateTimeValueWriter.WriteValueToFieldDefault(Microsoft.SharePoint.SPFieldCollection,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a boolean value as an SPField's default value 

|Name | Description |
|-----|------|
|parentFieldCollection: |The parent field collection within which we can find the specific field to update|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.DateTimeValueWriter.WriteValueToFolderDefault(Microsoft.SharePoint.SPFolder,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a standard field value as an SPFolder's default value 

|Name | Description |
|-----|------|
|folder: |The field for which we wish to update the default value|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
# T:GSoft.Dynamite.ValueTypes.Writers.IntegerValueWriter

 Writes int-based values to SharePoint list items, field definition's DefaultValue and folder MetadataDefaults. 



---
##### M:GSoft.Dynamite.ValueTypes.Writers.IntegerValueWriter.WriteValueToListItem(Microsoft.SharePoint.SPListItem,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a string field value to a SPListItem 

|Name | Description |
|-----|------|
|item: |The SharePoint List Item|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.IntegerValueWriter.WriteValueToFieldDefault(Microsoft.SharePoint.SPFieldCollection,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a double value as an SPField's default value 

|Name | Description |
|-----|------|
|parentFieldCollection: |The parent field collection within which we can find the specific field to update|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.IntegerValueWriter.WriteValueToFolderDefault(Microsoft.SharePoint.SPFolder,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a standard field value as an SPFolder's default value 

|Name | Description |
|-----|------|
|folder: |The folder for which we wish to update the column metadata defaults|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
# T:GSoft.Dynamite.ValueTypes.Writers.GuidValueWriter

 Writes Guid-based values to SharePoint list items, field definition's DefaultValue and folder MetadataDefaults. 



---
##### M:GSoft.Dynamite.ValueTypes.Writers.GuidValueWriter.WriteValueToListItem(Microsoft.SharePoint.SPListItem,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a string field value to a SPListItem 

|Name | Description |
|-----|------|
|item: |The SharePoint List Item|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.GuidValueWriter.WriteValueToFieldDefault(Microsoft.SharePoint.SPFieldCollection,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a Guid value as an SPField's default value 

|Name | Description |
|-----|------|
|parentFieldCollection: |The parent field collection within which we can find the specific field to update|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.GuidValueWriter.WriteValueToFolderDefault(Microsoft.SharePoint.SPFolder,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a standard field value as an SPFolder's default value 

|Name | Description |
|-----|------|
|folder: |The folder for which we wish to update the column metadata defaults|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
# T:GSoft.Dynamite.ValueTypes.Writers.DoubleValueWriter

 Writes double-based values to SharePoint list items, field definition's DefaultValue and folder MetadataDefaults. 



---
##### M:GSoft.Dynamite.ValueTypes.Writers.DoubleValueWriter.WriteValueToListItem(Microsoft.SharePoint.SPListItem,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a string field value to a SPListItem 

|Name | Description |
|-----|------|
|item: |The SharePoint List Item|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.DoubleValueWriter.WriteValueToFieldDefault(Microsoft.SharePoint.SPFieldCollection,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a double value as an SPField's default value 

|Name | Description |
|-----|------|
|parentFieldCollection: |The parent field collection within which we can find the specific field to update|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.DoubleValueWriter.WriteValueToFolderDefault(Microsoft.SharePoint.SPFolder,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a standard field value as an SPFolder's default value 

|Name | Description |
|-----|------|
|folder: |The folder for which we wish to update the column metadata defaults|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
# T:GSoft.Dynamite.ValueTypes.Writers.IFieldValueWriter

 Handles writing values to a SharePoint list item, to a field definition's default value setting or to a folder's metadata defaults. 



---
##### M:GSoft.Dynamite.ValueTypes.Writers.IFieldValueWriter.WriteValuesToListItem(Microsoft.SharePoint.SPListItem,System.Collections.Generic.IList{GSoft.Dynamite.Fields.FieldValueInfo})

 Updates the given SPListItem with the values passed. This method does not call Update or SystemUpdate. 

|Name | Description |
|-----|------|
|item: |The SharePoint list item to update.|
|Name | Description |
|-----|------|
|fieldValueInfos: |The values to be updated in the SPListItem.|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.IFieldValueWriter.WriteValueToListItem(Microsoft.SharePoint.SPListItem,GSoft.Dynamite.Fields.FieldValueInfo)

 Updates the given SPListItem with the value passed. This method does not call Update or SystemUpdate. 

|Name | Description |
|-----|------|
|item: |The SharePoint list item to update.|
|Name | Description |
|-----|------|
|fieldValueInfo: |The value information to be updated in the SPListItem.|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.IFieldValueWriter.WriteValuesToFieldDefaults(Microsoft.SharePoint.SPFieldCollection,System.Collections.Generic.IList{GSoft.Dynamite.Fields.FieldValueInfo})

 Updates the specified SPField definitions with new DefaultValues 

|Name | Description |
|-----|------|
|parentFieldCollection: |The SharePoint field collection containing the fields to update.|
|Name | Description |
|-----|------|
|defaultFieldValueInfos: |The default values to be applied as the SPFields' new defaults.|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.IFieldValueWriter.WriteValueToFieldDefault(Microsoft.SharePoint.SPFieldCollection,GSoft.Dynamite.Fields.FieldValueInfo)

 Updates the specified SPField definition with new DefaultValue 

|Name | Description |
|-----|------|
|parentFieldCollection: |The SharePoint field collection containing the field to update.|
|Name | Description |
|-----|------|
|defaultFieldValueInfo: |The default value to be applied as the SPField' new default.|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.IFieldValueWriter.WriteValuesToFolderDefaults(Microsoft.SharePoint.SPFolder,System.Collections.Generic.IList{GSoft.Dynamite.Fields.FieldValueInfo})

 Updates the specified SPFolder with new default field values 

|Name | Description |
|-----|------|
|folder: |The SharePoint folder for which we want to update the metadata defaults.|
|Name | Description |
|-----|------|
|defaultFieldValueInfos: |The default values to be applied to items created within that folder.|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.IFieldValueWriter.WriteValuesToFolderDefault(Microsoft.SharePoint.SPFolder,GSoft.Dynamite.Fields.FieldValueInfo)

 Updates the specified SPFolder with new default field value 

|Name | Description |
|-----|------|
|folder: |The SharePoint folder for which we want to update the metadata defaults.|
|Name | Description |
|-----|------|
|defaultFieldValueInfo: |The default value to be applied to items created within that folder.|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.IFieldValueWriter.GetValueWriterForType(System.Type)

 Gets the registered value writer instance for the specified type 

|Name | Description |
|-----|------|
|valueType: |The value type we wish to write|
Returns: The value writer for the specified type



---
# T:GSoft.Dynamite.ValueTypes.Writers.BooleanValueWriter

 Writes boolean-based values to SharePoint list items, field definition's DefaultValue and folder MetadataDefaults. 



---
##### M:GSoft.Dynamite.ValueTypes.Writers.BooleanValueWriter.#ctor(GSoft.Dynamite.Logging.ILogger)

 Creates a new [[|T:GSoft.Dynamite.ValueTypes.Writers.BooleanValueWriter]]

|Name | Description |
|-----|------|
|log: |Logging utility|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.BooleanValueWriter.WriteValueToListItem(Microsoft.SharePoint.SPListItem,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a string field value to a SPListItem 

|Name | Description |
|-----|------|
|item: |The SharePoint List Item|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.BooleanValueWriter.WriteValueToFieldDefault(Microsoft.SharePoint.SPFieldCollection,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a boolean value as an SPField's default value 

|Name | Description |
|-----|------|
|parentFieldCollection: |The parent field collection within which we can find the specific field to update|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.BooleanValueWriter.WriteValueToFolderDefault(Microsoft.SharePoint.SPFolder,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a standard field value as an SPFolder's default value 

|Name | Description |
|-----|------|
|folder: |The folder for which we wish to update the default value|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
# T:GSoft.Dynamite.ValueTypes.Writers.MediaValueWriter

 Writes rich media (video, audio) values to SharePoint list items, field definition's DefaultValue and folder MetadataDefaults. 



---
##### M:GSoft.Dynamite.ValueTypes.Writers.MediaValueWriter.#ctor(GSoft.Dynamite.Logging.ILogger)

 Creates a new [[|T:GSoft.Dynamite.ValueTypes.Writers.MediaValueWriter]]

|Name | Description |
|-----|------|
|log: |Logging utility|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.MediaValueWriter.WriteValueToListItem(Microsoft.SharePoint.SPListItem,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes an image field value to a SPListItem 

|Name | Description |
|-----|------|
|item: |The SharePoint List Item|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.MediaValueWriter.WriteValueToFieldDefault(Microsoft.SharePoint.SPFieldCollection,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a publishing Image value as an SPField's default value 

|Name | Description |
|-----|------|
|parentFieldCollection: |The parent field collection within which we can find the specific field to update|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.MediaValueWriter.WriteValueToFolderDefault(Microsoft.SharePoint.SPFolder,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a field value as an SPFolder's default column value 

|Name | Description |
|-----|------|
|folder: |The folder for which we wish to update a field's default value|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
# T:GSoft.Dynamite.ValueTypes.Writers.LookupValueCollectionWriter

 Writes LookupCollection values to SharePoint list items, field definition's DefaultValue and folder MetadataDefaults. 



---
##### M:GSoft.Dynamite.ValueTypes.Writers.LookupValueCollectionWriter.#ctor(GSoft.Dynamite.Logging.ILogger)

 Creates a new [[|T:GSoft.Dynamite.ValueTypes.Writers.LookupValueCollectionWriter]]

|Name | Description |
|-----|------|
|log: |Logging utility|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.LookupValueCollectionWriter.WriteValueToListItem(Microsoft.SharePoint.SPListItem,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a lookup field value to a SPListItem 

|Name | Description |
|-----|------|
|item: |The SharePoint List Item|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.LookupValueCollectionWriter.WriteValueToFieldDefault(Microsoft.SharePoint.SPFieldCollection,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a Lookup value as an SPField's default value WARNING: This should only be used in scenarios where you have complete and exclusive programmatic access to item creation - because SharePoint has patchy support for this and your NewForm.aspx pages WILL break. 

|Name | Description |
|-----|------|
|parentFieldCollection: |The parent field collection within which we can find the specific field to update|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.LookupValueCollectionWriter.WriteValueToFolderDefault(Microsoft.SharePoint.SPFolder,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a field value as an SPFolder's default column value 

|Name | Description |
|-----|------|
|folder: |The folder for which we wish to update a field's default value|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
# T:GSoft.Dynamite.ValueTypes.Writers.StringValueWriter

 Writes string-based values to SharePoint list items. 



---
##### M:GSoft.Dynamite.ValueTypes.Writers.StringValueWriter.#ctor(GSoft.Dynamite.Logging.ILogger)

 Creates a new string-based field value writer 

|Name | Description |
|-----|------|
|log: |Logging utility|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.StringValueWriter.WriteValueToListItem(Microsoft.SharePoint.SPListItem,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a string field value to a SPListItem 

|Name | Description |
|-----|------|
|item: |The SharePoint List Item|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.StringValueWriter.WriteValueToFieldDefault(Microsoft.SharePoint.SPFieldCollection,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a string value as an SPField's default value 

|Name | Description |
|-----|------|
|parentFieldCollection: |The parent field collection within which we can find the specific field to update|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.StringValueWriter.WriteValueToFolderDefault(Microsoft.SharePoint.SPFolder,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a standard field value as an SPFolder's default value 

|Name | Description |
|-----|------|
|folder: |The folder for which we wish to update the column metadata defaults|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
# T:GSoft.Dynamite.ValueTypes.Writers.ImageValueWriter

 Writes image values to SharePoint list items, field definition's DefaultValue and folder MetadataDefaults. 



---
##### M:GSoft.Dynamite.ValueTypes.Writers.ImageValueWriter.#ctor(GSoft.Dynamite.Logging.ILogger)

 Creates a new [[|T:GSoft.Dynamite.ValueTypes.Writers.ImageValueWriter]]

|Name | Description |
|-----|------|
|log: |Logging utility|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.ImageValueWriter.WriteValueToListItem(Microsoft.SharePoint.SPListItem,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes an image field value to a SPListItem 

|Name | Description |
|-----|------|
|item: |The SharePoint List Item|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.ImageValueWriter.WriteValueToFieldDefault(Microsoft.SharePoint.SPFieldCollection,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a publishing Image value as an SPField's default value 

|Name | Description |
|-----|------|
|parentFieldCollection: |The parent field collection within which we can find the specific field to update|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.ImageValueWriter.WriteValueToFolderDefault(Microsoft.SharePoint.SPFolder,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a field value as an SPFolder's default column value 

|Name | Description |
|-----|------|
|folder: |The folder for which we wish to update a field's default value|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
# T:GSoft.Dynamite.ValueTypes.Writers.LookupValueWriter

 Writes Lookup values to SharePoint list items, field definition's DefaultValue and folder MetadataDefaults. 



---
##### M:GSoft.Dynamite.ValueTypes.Writers.LookupValueWriter.#ctor(GSoft.Dynamite.Logging.ILogger)

 Creates a new [[|T:GSoft.Dynamite.ValueTypes.Writers.LookupValueWriter]]

|Name | Description |
|-----|------|
|log: |Logging utility|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.LookupValueWriter.WriteValueToListItem(Microsoft.SharePoint.SPListItem,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a lookup field value to a SPListItem 

|Name | Description |
|-----|------|
|item: |The SharePoint List Item|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.LookupValueWriter.WriteValueToFieldDefault(Microsoft.SharePoint.SPFieldCollection,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a Lookup value as an SPField's default value WARNING: This should only be used in scenarios where you have complete and exclusive programmatic access to item creation - because SharePoint has patchy support for this and your NewForm.aspx pages WILL break. 

|Name | Description |
|-----|------|
|parentFieldCollection: |The parent field collection within which we can find the specific field to update|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.LookupValueWriter.WriteValueToFolderDefault(Microsoft.SharePoint.SPFolder,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a field value as an SPFolder's default column value 

|Name | Description |
|-----|------|
|folder: |The folder for which we wish to update a field's default value|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
# T:GSoft.Dynamite.ValueTypes.Writers.PrincipalValueWriter

 Writes Principal values to SharePoint list items, field definition's DefaultValue and folder MetadataDefaults. 



---
##### M:GSoft.Dynamite.ValueTypes.Writers.PrincipalValueWriter.WriteValueToListItem(Microsoft.SharePoint.SPListItem,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a Principal field value to a SPListItem 

|Name | Description |
|-----|------|
|item: |The SharePoint List Item|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.PrincipalValueWriter.WriteValueToFieldDefault(Microsoft.SharePoint.SPFieldCollection,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a Principal value as an SPField's default value 

|Name | Description |
|-----|------|
|parentFieldCollection: |The parent field collection within which we can find the specific field to update|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.PrincipalValueWriter.WriteValueToFolderDefault(Microsoft.SharePoint.SPFolder,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a field value as an SPFolder's default column value 

|Name | Description |
|-----|------|
|folder: |The folder for which we wish to update a field's default value|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
# T:GSoft.Dynamite.ValueTypes.Writers.TaxonomyValueCollectionWriter

 Writes Taxonomy Multi values to SharePoint list items, field definition's DefaultValue and folder MetadataDefaults. 



---
##### M:GSoft.Dynamite.ValueTypes.Writers.TaxonomyValueCollectionWriter.WriteValueToListItem(Microsoft.SharePoint.SPListItem,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a Taxonomy Multi field value to a SPListItem 

|Name | Description |
|-----|------|
|item: |The SharePoint List Item|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.TaxonomyValueCollectionWriter.WriteValueToFieldDefault(Microsoft.SharePoint.SPFieldCollection,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a taxonomy multi value as an SPField's default value 

|Name | Description |
|-----|------|
|parentFieldCollection: |The parent field collection within which we can find the specific field to update|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.TaxonomyValueCollectionWriter.WriteValueToFolderDefault(Microsoft.SharePoint.SPFolder,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a field value as an SPFolder's default column value 

|Name | Description |
|-----|------|
|folder: |The folder for which we wish to update a field's default value|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
# T:GSoft.Dynamite.ValueTypes.Writers.TaxonomyValueWriter

 Writes Taxonomy values to SharePoint list items, field definition's DefaultValue and folder MetadataDefaults. 



---
##### M:GSoft.Dynamite.ValueTypes.Writers.TaxonomyValueWriter.WriteValueToListItem(Microsoft.SharePoint.SPListItem,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a taxonomy field value to a SPListItem. 

|Name | Description |
|-----|------|
|item: |The SharePoint List Item|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.TaxonomyValueWriter.WriteValueToFieldDefault(Microsoft.SharePoint.SPFieldCollection,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a Taxonomy single value as an SPField's default value 

|Name | Description |
|-----|------|
|parentFieldCollection: |The parent field collection within which we can find the specific field to update|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.TaxonomyValueWriter.WriteValueToFolderDefault(Microsoft.SharePoint.SPFolder,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a field value as an SPFolder's default column value 

|Name | Description |
|-----|------|
|folder: |The folder for which we wish to update a field's default value|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
# T:GSoft.Dynamite.ValueTypes.Writers.UrlValueWriter

 Writes url values to SharePoint list items, field definition's DefaultValue and folder MetadataDefaults. 



---
##### M:GSoft.Dynamite.ValueTypes.Writers.UrlValueWriter.#ctor(GSoft.Dynamite.Logging.ILogger)

 Creates a new [[|T:GSoft.Dynamite.ValueTypes.Writers.UrlValueWriter]]

|Name | Description |
|-----|------|
|log: |Logging utility|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.UrlValueWriter.WriteValueToListItem(Microsoft.SharePoint.SPListItem,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a url field value to a SPListItem 

|Name | Description |
|-----|------|
|item: |The SharePoint List Item|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.UrlValueWriter.WriteValueToFieldDefault(Microsoft.SharePoint.SPFieldCollection,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a URL value as an SPField's default value 

|Name | Description |
|-----|------|
|parentFieldCollection: |The parent field collection within which we can find the specific field to update|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.UrlValueWriter.WriteValueToFolderDefault(Microsoft.SharePoint.SPFolder,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a field value as an SPFolder's default column value 

|Name | Description |
|-----|------|
|folder: |The folder for which we wish to update a field's default value|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
# T:GSoft.Dynamite.ValueTypes.Writers.UserValueCollectionWriter

 Writes user value collections to SharePoint list items, field definition's DefaultValue and folder MetadataDefaults. 



---
##### M:GSoft.Dynamite.ValueTypes.Writers.UserValueCollectionWriter.#ctor(GSoft.Dynamite.Logging.ILogger)

 Creates a new [[|T:GSoft.Dynamite.ValueTypes.Writers.UserValueCollectionWriter]]

|Name | Description |
|-----|------|
|log: |Logging utility|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.UserValueCollectionWriter.WriteValueToListItem(Microsoft.SharePoint.SPListItem,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a user field value to a SPListItem 

|Name | Description |
|-----|------|
|item: |The SharePoint List Item|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.UserValueCollectionWriter.WriteValueToFieldDefault(Microsoft.SharePoint.SPFieldCollection,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a User value as an SPField's default value. WARNING: This should only be used in scenarios where you have complete and exclusive programmatic access to item creation - because SharePoint has patchy support for this and your NewForm.aspx pages WILL break. 

|Name | Description |
|-----|------|
|parentFieldCollection: |The parent field collection within which we can find the specific field to update|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.UserValueCollectionWriter.WriteValueToFolderDefault(Microsoft.SharePoint.SPFolder,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a field value as an SPFolder's default column value 

|Name | Description |
|-----|------|
|folder: |The folder for which we wish to update a field's default value|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
# T:GSoft.Dynamite.ValueTypes.Writers.UserValueWriter

 Writes user values to SharePoint list items, field definition's DefaultValue and folder MetadataDefaults. 



---
##### M:GSoft.Dynamite.ValueTypes.Writers.UserValueWriter.#ctor(GSoft.Dynamite.Logging.ILogger)

 Creates a new [[|T:GSoft.Dynamite.ValueTypes.Writers.UserValueWriter]]

|Name | Description |
|-----|------|
|log: |Logging utility|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.UserValueWriter.WriteValueToListItem(Microsoft.SharePoint.SPListItem,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a user field value to a SPListItem 

|Name | Description |
|-----|------|
|item: |The SharePoint List Item|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.UserValueWriter.WriteValueToFieldDefault(Microsoft.SharePoint.SPFieldCollection,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a User value as an SPField's default value. WARNING: This should only be used in scenarios where you have complete and exclusive programmatic access to item creation - because SharePoint has patchy support for this and your NewForm.aspx pages WILL break. 

|Name | Description |
|-----|------|
|parentFieldCollection: |The parent field collection within which we can find the specific field to update|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.UserValueWriter.WriteValueToFolderDefault(Microsoft.SharePoint.SPFolder,GSoft.Dynamite.Fields.FieldValueInfo)

 Writes a field value as an SPFolder's default column value 

|Name | Description |
|-----|------|
|folder: |The folder for which we wish to update a field's default value|
|Name | Description |
|-----|------|
|fieldValueInfo: |The field and value information|


---
# T:GSoft.Dynamite.ValueTypes.Writers.FieldValueWriter

 Has the responsibility to write values to a SharePoint list item. 



---
##### M:GSoft.Dynamite.ValueTypes.Writers.FieldValueWriter.#ctor(System.Collections.Generic.IList{GSoft.Dynamite.ValueTypes.Writers.IBaseValueWriter})

 Initializes a new instance of the [[|T:GSoft.Dynamite.ValueTypes.Writers.FieldValueWriter]] class. 

|Name | Description |
|-----|------|
|writers: |All registered value writers for specific value types|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.FieldValueWriter.WriteValuesToListItem(Microsoft.SharePoint.SPListItem,System.Collections.Generic.IList{GSoft.Dynamite.Fields.FieldValueInfo})

 Updates the given SPListItem with the values passed. This method does not call Update or SystemUpdate. 

|Name | Description |
|-----|------|
|item: |The SharePoint list item to update.|
|Name | Description |
|-----|------|
|fieldValueInfos: |The value information to be updated in the SPListItem.|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.FieldValueWriter.WriteValueToListItem(Microsoft.SharePoint.SPListItem,GSoft.Dynamite.Fields.FieldValueInfo)

 Updates the given SPListItem with the value passed. This method does not call Update or SystemUpdate. 

|Name | Description |
|-----|------|
|item: |The SharePoint list item to update.|
|Name | Description |
|-----|------|
|fieldValueInfo: |The value information to be updated in the SPListItem.|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.FieldValueWriter.WriteValuesToFieldDefaults(Microsoft.SharePoint.SPFieldCollection,System.Collections.Generic.IList{GSoft.Dynamite.Fields.FieldValueInfo})

 Updates the specified SPField definitions with new DefaultValues 

|Name | Description |
|-----|------|
|parentFieldCollection: |The SharePoint field collection containing the fields to update.|
|Name | Description |
|-----|------|
|defaultFieldValueInfos: |The default values to be applied as the SPFields' new defaults.|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.FieldValueWriter.WriteValueToFieldDefault(Microsoft.SharePoint.SPFieldCollection,GSoft.Dynamite.Fields.FieldValueInfo)

 Updates the specified SPField definition with new DefaultValue 

|Name | Description |
|-----|------|
|parentFieldCollection: |The SharePoint field collection containing the field to update.|
|Name | Description |
|-----|------|
|defaultFieldValueInfo: |The default value to be applied as the SPField' new default.|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.FieldValueWriter.WriteValuesToFolderDefaults(Microsoft.SharePoint.SPFolder,System.Collections.Generic.IList{GSoft.Dynamite.Fields.FieldValueInfo})

 Updates the specified SPFolder with new default field values 

|Name | Description |
|-----|------|
|folder: |The SharePoint folder for which we want to update the metadata defaults.|
|Name | Description |
|-----|------|
|defaultFieldValueInfos: |The default values to be applied to items created within that folder.|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.FieldValueWriter.WriteValuesToFolderDefault(Microsoft.SharePoint.SPFolder,GSoft.Dynamite.Fields.FieldValueInfo)

 Updates the specified SPFolder with new default field value 

|Name | Description |
|-----|------|
|folder: |The SharePoint folder for which we want to update the metadata defaults.|
|Name | Description |
|-----|------|
|defaultFieldValueInfo: |The default value to be applied to items created within that folder.|


---
##### M:GSoft.Dynamite.ValueTypes.Writers.FieldValueWriter.GetValueWriterForType(System.Type)

 Gets the registered value writer instance for the specified type 

|Name | Description |
|-----|------|
|valueType: |The value type we wish to write|
Returns: The value writer for the specified type



---
# T:GSoft.Dynamite.Branding.IDisplayTemplateHelper

 Utility to manage display templates 



---
##### M:GSoft.Dynamite.Branding.IDisplayTemplateHelper.GenerateJavaScriptFile(System.Collections.Generic.IList{Microsoft.SharePoint.SPFile})

 Generates the java script file corresponding to the HTML file. 

|Name | Description |
|-----|------|
|htmlFiles: |The HTML files.|


---
##### P:GSoft.Dynamite.Branding.IDisplayTemplateHelper.DisplayTemplatesFolder

 Folder path to display template 



---
##### P:GSoft.Dynamite.Branding.IDisplayTemplateHelper.ContentWebPartFolder

 Subfolder path to content search web part display templates 



---
##### P:GSoft.Dynamite.Branding.IDisplayTemplateHelper.SearchFolder

 Subfolder path to search result display templates 



---
##### P:GSoft.Dynamite.Branding.IDisplayTemplateHelper.FilterFolder

 Subfolder path to filters display templates 



---
# T:GSoft.Dynamite.Branding.IImageRenditionHelper

 Utility to help manage image renditions 



---
##### M:GSoft.Dynamite.Branding.IImageRenditionHelper.EnsureImageRendition(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Branding.ImageRenditionInfo)

 Method to ensure an image matchingRenditions in the current site 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|imageRenditionInfo: |The image matchingRenditions to add/update|


---
##### M:GSoft.Dynamite.Branding.IImageRenditionHelper.RemoveImageRendition(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Branding.ImageRenditionInfo)

 Method to remove an image matchingRenditions if is exist 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|imageRenditionInfo: |The image matchingRenditions to remove|


---
##### M:GSoft.Dynamite.Branding.IImageRenditionHelper.RemoveImageRendition(Microsoft.SharePoint.SPSite,System.String)

 Method to remove an image matchingRenditions if is exist 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|containsPattern: |Pattern to match to remove Image Rendition|


---
# T:GSoft.Dynamite.Branding.ImageRenditionInfo

 A simple POCO that represent a Image Rendition. 



---
##### M:GSoft.Dynamite.Branding.ImageRenditionInfo.#ctor

 Empty constructor for serialization purposes 



---
##### M:GSoft.Dynamite.Branding.ImageRenditionInfo.#ctor(System.String,System.Int32,System.Int32)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Branding.ImageRenditionInfo]] class. 

|Name | Description |
|-----|------|
|name: |The name|
|Name | Description |
|-----|------|
|pixelWidth: |The Width|
|Name | Description |
|-----|------|
|pixelHeight: |The Height|


---
##### M:GSoft.Dynamite.Branding.ImageRenditionInfo.#ctor(Microsoft.SharePoint.Publishing.ImageRendition)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Branding.ImageRenditionInfo]] class. 

|Name | Description |
|-----|------|
|imageRendition: |The image rendition.|


---
##### P:GSoft.Dynamite.Branding.ImageRenditionInfo.Name

 The name of the image rendition 



---
##### P:GSoft.Dynamite.Branding.ImageRenditionInfo.Width

 The width of the image in pixels 



---
##### P:GSoft.Dynamite.Branding.ImageRenditionInfo.Height

 The height of the image in pixels 



---
# T:GSoft.Dynamite.Catalogs.CatalogConnectionInfo

 Definition for a catalog connection 



---
##### M:GSoft.Dynamite.Catalogs.CatalogConnectionInfo.#ctor

 Default constructor for serialization purposes 



---
##### M:GSoft.Dynamite.Catalogs.CatalogConnectionInfo.#ctor(GSoft.Dynamite.Catalogs.CatalogInfo,System.String,System.Boolean,System.Boolean,System.Boolean,System.String)

 Initializes a new catalog connection metadata object 

|Name | Description |
|-----|------|
|catalog: |The catalog metadata object|
|Name | Description |
|-----|------|
|catalogTaxonomyManagedProperty: |The managed property name|
|Name | Description |
|-----|------|
|rewriteCatalogItemUrls: |Whether catalog item URLs should be rewritten|
|Name | Description |
|-----|------|
|isManualCatalogItemUrlRewriteTemplate: |Whether the URL rewriting is done through a manual template|
|Name | Description |
|-----|------|
|isReusedWithPinning: |Whether the term set can be reused through |
|Name | Description |
|-----|------|
|catalogItemUrlRewriteTemplate: |The manual item URL rewriting template|


---
##### P:GSoft.Dynamite.Catalogs.CatalogConnectionInfo.Catalog

 The catalog to connect 



---
##### P:GSoft.Dynamite.Catalogs.CatalogConnectionInfo.RewriteCatalogItemUrls

 Indicates if the friendly url should be displayed instead of pointing to the source catalog 



---
##### P:GSoft.Dynamite.Catalogs.CatalogConnectionInfo.IsManualCatalogItemUrlRewriteTemplate

 Indicates if it is a manual URL definition 



---
##### P:GSoft.Dynamite.Catalogs.CatalogConnectionInfo.IsReusedWithPinning

 Indicates it the connection use a reused with pinning 



---
##### P:GSoft.Dynamite.Catalogs.CatalogConnectionInfo.CatalogItemUrlRewriteTemplate

 The friendly URL template 



---
##### P:GSoft.Dynamite.Catalogs.CatalogConnectionInfo.CatalogTaxonomyManagedProperty

 The navigation search managed property used to categorize catalog items 



---
##### P:GSoft.Dynamite.Catalogs.CatalogConnectionInfo.OverwriteIfAlreadyExists

 Defines the upgrade behavior when this connection definition will be re-ensured. TRUE by default. 



---
##### P:GSoft.Dynamite.Catalogs.CatalogConnectionInfo.TargetWeb

 The target web (i.e the publishing web) 



---
##### P:GSoft.Dynamite.Catalogs.CatalogConnectionInfo.SourceWeb

 The source web (i.e the web that contains the catalog) 



---
# T:GSoft.Dynamite.Branding.DisplayTemplateInfo

 Easily serializable representation of a display template's metadata 



---
##### M:GSoft.Dynamite.Branding.DisplayTemplateInfo.#ctor

 Default constructor for serialization purposes 



---
##### M:GSoft.Dynamite.Branding.DisplayTemplateInfo.#ctor(System.String,GSoft.Dynamite.Branding.DisplayTemplateCategory)

 Initializes a new instance of [[|T:GSoft.Dynamite.Branding.DisplayTemplateInfo]]

|Name | Description |
|-----|------|
|displayTemplateName: |Name of the display template|
|Name | Description |
|-----|------|
|displayTemplateCategory: |Category of the display template|


---
##### P:GSoft.Dynamite.Branding.DisplayTemplateInfo.Name

 Internal name of the display template 



---
##### P:GSoft.Dynamite.Branding.DisplayTemplateInfo.HtmlFileName

 The HTML file name 



---
##### P:GSoft.Dynamite.Branding.DisplayTemplateInfo.JavaScriptFileName

 The JavaScript file name 



---
##### P:GSoft.Dynamite.Branding.DisplayTemplateInfo.CategoryFolderName

 The folder category of the display template 



---
##### P:GSoft.Dynamite.Branding.DisplayTemplateInfo.Category

 Display template category 



---
##### P:GSoft.Dynamite.Branding.DisplayTemplateInfo.ItemTemplateTokenizedPath

 Path to the Display Template 



---
# T:GSoft.Dynamite.ContentTypes.Constants.BuiltInContentTypes

 Content types ID's constants for built-in (OOTB) content types 



---
##### P:GSoft.Dynamite.ContentTypes.Constants.BuiltInContentTypes.Item

 SharePoint Base Item content type 



---
##### P:GSoft.Dynamite.ContentTypes.Constants.BuiltInContentTypes.Document

 SharePoint Base Document content type 



---
##### P:GSoft.Dynamite.ContentTypes.Constants.BuiltInContentTypes.Image

 SharePoint Base Image document content type 



---
##### P:GSoft.Dynamite.ContentTypes.Constants.BuiltInContentTypes.Video

 SharePoint Base Video document content type 



---
##### P:GSoft.Dynamite.ContentTypes.Constants.BuiltInContentTypes.RichMediaAsset

 SharePoint Base Rich Media asset content type 



---
##### P:GSoft.Dynamite.ContentTypes.Constants.BuiltInContentTypes.RichImage

 SharePoint Base Rich Image document content type 



---
##### P:GSoft.Dynamite.ContentTypes.Constants.BuiltInContentTypes.RichAudio

 SharePoint Base Rich Audio document content type 



---
##### P:GSoft.Dynamite.ContentTypes.Constants.BuiltInContentTypes.RichVideoRendition

 SharePoint Base Video Rendition document content type 



---
# T:GSoft.Dynamite.Events.EventReceiverInfo

 Easily serializable representation of event receiver metadata 



---
##### M:GSoft.Dynamite.Events.EventReceiverInfo.#ctor

 Default constructor for serialization purposes 



---
##### M:GSoft.Dynamite.Events.EventReceiverInfo.#ctor(GSoft.Dynamite.ContentTypes.ContentTypeInfo,Microsoft.SharePoint.SPEventReceiverType)

 Event Receiver Info (Content Type) 

|Name | Description |
|-----|------|
|contentType: |The content type|
|Name | Description |
|-----|------|
|type: |The event receiver type|


---
##### M:GSoft.Dynamite.Events.EventReceiverInfo.#ctor(GSoft.Dynamite.ContentTypes.ContentTypeInfo,Microsoft.SharePoint.SPEventReceiverType,Microsoft.SharePoint.SPEventReceiverSynchronization)

 Event Receiver Info (Content Type) 

|Name | Description |
|-----|------|
|contentType: |The content type|
|Name | Description |
|-----|------|
|type: |The event receiver type|
|Name | Description |
|-----|------|
|syncType: |The synchronization type|


---
##### M:GSoft.Dynamite.Events.EventReceiverInfo.#ctor(GSoft.Dynamite.Lists.ListInfo,Microsoft.SharePoint.SPEventReceiverType)

 Event Receiver Info (List) 

|Name | Description |
|-----|------|
|list: |The list|
|Name | Description |
|-----|------|
|type: |The event receiver type|


---
##### M:GSoft.Dynamite.Events.EventReceiverInfo.#ctor(GSoft.Dynamite.Lists.ListInfo,Microsoft.SharePoint.SPEventReceiverType,Microsoft.SharePoint.SPEventReceiverSynchronization)

 Event Receiver Info (List) 

|Name | Description |
|-----|------|
|list: |The list|
|Name | Description |
|-----|------|
|type: |The event receiver type|
|Name | Description |
|-----|------|
|syncType: |The synchronization type|


---
##### P:GSoft.Dynamite.Events.EventReceiverInfo.ContentType

 The associated content type 



---
##### P:GSoft.Dynamite.Events.EventReceiverInfo.List

 The associated list 



---
##### P:GSoft.Dynamite.Events.EventReceiverInfo.ReceiverType

 The receiver type 



---
##### P:GSoft.Dynamite.Events.EventReceiverInfo.AssemblyName

 The assembly name 



---
##### P:GSoft.Dynamite.Events.EventReceiverInfo.ClassName

 The class name 



---
##### P:GSoft.Dynamite.Events.EventReceiverInfo.EventOwner

 The owner of the event receiver 



---
##### P:GSoft.Dynamite.Events.EventReceiverInfo.SynchronizationType

 Synchronization type for the event receiver 



---
# T:GSoft.Dynamite.ContentTypes.IContentTypeHelper

 Helper for managing content types. 



---
##### M:GSoft.Dynamite.ContentTypes.IContentTypeHelper.EnsureContentType(Microsoft.SharePoint.SPContentTypeCollection,GSoft.Dynamite.ContentTypes.ContentTypeInfo)

 Ensure the content type based on its content type info. Sets the description and Groups resource, adds the fields and calls update. 

|Name | Description |
|-----|------|
|contentTypeCollection: |The content type collection.|
|Name | Description |
|-----|------|
|contentTypeInfo: |The content type information.|
Returns:  The created and configured content type. 



---
##### M:GSoft.Dynamite.ContentTypes.IContentTypeHelper.EnsureContentType(Microsoft.SharePoint.SPContentTypeCollection,System.Collections.Generic.ICollection{GSoft.Dynamite.ContentTypes.ContentTypeInfo})

The ensure content type.

|Name | Description |
|-----|------|
|contentTypeCollection: |The content type collection.|
|Name | Description |
|-----|------|
|contentTypeInfos: |The content type information|
Returns: The [[|!:IEnumerable]].



---
##### M:GSoft.Dynamite.ContentTypes.IContentTypeHelper.DeleteContentTypeIfNotUsed(Microsoft.SharePoint.SPContentType)

 Deletes the content type if it has no SPContentTypeUsages. If it does, the content type will be deleted from the usages that are lists where it has no items. 

|Name | Description |
|-----|------|
|contentType: |The content type.|
[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: For any null parameter.



---
##### M:GSoft.Dynamite.ContentTypes.IContentTypeHelper.ReorderFieldsInContentType(Microsoft.SharePoint.SPContentType,System.Collections.Generic.ICollection{GSoft.Dynamite.Fields.BaseFieldInfo})

 Reorders fields in the content type according to index position. 

|Name | Description |
|-----|------|
|contentType: |Type of the content.|
|Name | Description |
|-----|------|
|orderedFields: |A collection of indexes (0 based) and their corresponding field information.|


---
# T:GSoft.Dynamite.Fields.FieldLocator

 Helps in finding field definitions 



---
# T:GSoft.Dynamite.Fields.IFieldLocator

 Helps in finding field definitions 



---
##### M:GSoft.Dynamite.Fields.IFieldLocator.GetFieldById(Microsoft.SharePoint.SPFieldCollection,System.Guid)

 Gets the field by identifier. Returns null if the field is not found in the collection. 

|Name | Description |
|-----|------|
|fieldCollection: |The field collection.|
|Name | Description |
|-----|------|
|fieldId: |The field identifier.|
Returns: The SPField or null if field doesn't exist in the field collection



---
##### M:GSoft.Dynamite.Fields.FieldLocator.GetFieldById(Microsoft.SharePoint.SPFieldCollection,System.Guid)

 Gets the field by identifier. Returns null if the field is not found in the collection. 

|Name | Description |
|-----|------|
|fieldCollection: |The field collection.|
|Name | Description |
|-----|------|
|fieldId: |The field identifier.|
Returns: The SPField.



---
# T:GSoft.Dynamite.Fields.FieldLookupHelper

 Helps in configuring lookup fields 



---
# T:GSoft.Dynamite.Fields.IFieldLookupHelper

 Helps in configuring lookup fields 



---
##### M:GSoft.Dynamite.Fields.IFieldLookupHelper.SetLookupToList(Microsoft.SharePoint.SPFieldCollection,System.Guid,Microsoft.SharePoint.SPList)

 Sets the lookup to a list. 

|Name | Description |
|-----|------|
|fieldCollection: |The field collection.|
|Name | Description |
|-----|------|
|fieldId: |The field identifier of the lookup field.|
|Name | Description |
|-----|------|
|lookupList: |The lookup list.|
[[T:System.ArgumentNullException|T:System.ArgumentNullException]]:  fieldCollection or fieldId or lookupList 

[[T:System.ArgumentException|T:System.ArgumentException]]: Unable to find the lookup field.;fieldId



---
##### M:GSoft.Dynamite.Fields.IFieldLookupHelper.SetLookupToList(Microsoft.SharePoint.SPFieldLookup,Microsoft.SharePoint.SPList)

 Sets the lookup to a list. 

|Name | Description |
|-----|------|
|lookupField: |The lookup field.|
|Name | Description |
|-----|------|
|lookupList: |The lookup list.|
[[T:System.ArgumentNullException|T:System.ArgumentNullException]]:  The parameter 'lookupField' cannot be null.;lookupField or The parameter 'lookupList' cannot be null.;lookupList 



---
##### M:GSoft.Dynamite.Fields.FieldLookupHelper.#ctor(GSoft.Dynamite.Fields.IFieldLocator,GSoft.Dynamite.Logging.ILogger)

 Initializes a new [[|T:GSoft.Dynamite.Fields.FieldLookupHelper]] instance 

|Name | Description |
|-----|------|
|fieldLocator: |Field finder|
|Name | Description |
|-----|------|
|logger: |Logging utility|


---
##### M:GSoft.Dynamite.Fields.FieldLookupHelper.SetLookupToList(Microsoft.SharePoint.SPFieldCollection,System.Guid,Microsoft.SharePoint.SPList)

 Sets the lookup to a list. 

|Name | Description |
|-----|------|
|fieldCollection: |The field collection.|
|Name | Description |
|-----|------|
|fieldId: |The field identifier of the lookup field.|
|Name | Description |
|-----|------|
|lookupList: |The lookup list.|
[[T:System.ArgumentNullException|T:System.ArgumentNullException]]:  fieldCollection or fieldId or lookupList 

[[T:System.ArgumentException|T:System.ArgumentException]]: Unable to find the lookup field.;fieldId



---
##### M:GSoft.Dynamite.Fields.FieldLookupHelper.SetLookupToList(Microsoft.SharePoint.SPFieldLookup,Microsoft.SharePoint.SPList)

 Sets the lookup to a list. 

|Name | Description |
|-----|------|
|lookupField: |The lookup field.|
|Name | Description |
|-----|------|
|lookupList: |The lookup list.|
[[T:System.ArgumentNullException|T:System.ArgumentNullException]]:  The parameter 'lookupField' cannot be null.;lookupField or The parameter 'lookupList' cannot be null.;lookupList 



---
# T:GSoft.Dynamite.Fields.FieldValueInfo

 Associate a value with field information. This can then be used for things like setting values on list items. 



---
##### M:GSoft.Dynamite.Fields.FieldValueInfo.#ctor(GSoft.Dynamite.Fields.BaseFieldInfo,System.Object)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Fields.FieldValueInfo]] class. 

|Name | Description |
|-----|------|
|fieldInfo: |The field information for which the value will be set to.|
|Name | Description |
|-----|------|
|value: |The value to set to the field. The type of the object must be the same as the FieldInfo AssociatedValueType.|


---
##### P:GSoft.Dynamite.Fields.FieldValueInfo.FieldInfo

 The field information for which the value will be set to. 



---
##### P:GSoft.Dynamite.Fields.FieldValueInfo.Value

 The value to set to the field. The type of the object must be the same as the FieldInfo AssociatedValueType. 

[[T:System.InvalidOperationException|T:System.InvalidOperationException]]: When the type of the value is not the same as the FieldInfo AssociatedValueType.



---
# T:GSoft.Dynamite.Fields.IFieldHelper

 Helper for managing SP Fields. 



---
##### M:GSoft.Dynamite.Fields.IFieldHelper.EnsureField(Microsoft.SharePoint.SPFieldCollection,System.Collections.Generic.ICollection{GSoft.Dynamite.Fields.BaseFieldInfo})

Adds a collection of fields defined in xml to a collection of fields.

|Name | Description |
|-----|------|
|fieldCollection: |The SPField collection.|
|Name | Description |
|-----|------|
|fieldInfos: |The fields' information.|
Returns: A collection of the new fields.

[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: Null fieldsXml parameter



---
##### M:GSoft.Dynamite.Fields.IFieldHelper.EnsureField(Microsoft.SharePoint.SPFieldCollection,GSoft.Dynamite.Fields.BaseFieldInfo)

The ensure field.

|Name | Description |
|-----|------|
|fieldCollection: |The field collection.|
|Name | Description |
|-----|------|
|fieldInfo: |The field info.|
Returns: The field.



---
# T:GSoft.Dynamite.Fields.FieldSchemaHelper

 Helps in formatted SharePoint field schema XML 



---
# T:GSoft.Dynamite.Fields.IFieldSchemaHelper

 Helps in formatting and ensuring SharePoint field schema XML 



---
##### M:GSoft.Dynamite.Fields.IFieldSchemaHelper.SchemaForField(GSoft.Dynamite.Fields.BaseFieldInfo)

 Generates the Field XML for a site column definition 

|Name | Description |
|-----|------|
|fieldInfo: |The field definition for which we want to print out the full XML schema|
Returns: The XML schema of the field



---
##### M:GSoft.Dynamite.Fields.IFieldSchemaHelper.EnsureFieldFromSchema(Microsoft.SharePoint.SPFieldCollection,System.Xml.Linq.XElement)

 Adds a field defined in xml to a collection of fields. 

|Name | Description |
|-----|------|
|fieldCollection: |The SPField collection.|
|Name | Description |
|-----|------|
|fieldXml: |The field XML schema.|
Returns:  The new field. 

[[T:System.ArgumentNullException|T:System.ArgumentNullException]]:  fieldCollection or fieldXml 

[[T:System.FormatException|T:System.FormatException]]: Invalid xml.



---
##### M:GSoft.Dynamite.Fields.FieldSchemaHelper.#ctor(GSoft.Dynamite.Globalization.IResourceLocator,GSoft.Dynamite.Logging.ILogger,GSoft.Dynamite.Fields.IFieldLocator)

 Initializes a new [[|!:FieldChemaHelper]] instance 

|Name | Description |
|-----|------|
|resourceLocator: |The resource locator|
|Name | Description |
|-----|------|
|logger: |The logging utility|
|Name | Description |
|-----|------|
|fieldLocator: |Field finder|


---
##### M:GSoft.Dynamite.Fields.FieldSchemaHelper.SchemaForField(GSoft.Dynamite.Fields.BaseFieldInfo)

 Generates the Field XML for a site column definition 

|Name | Description |
|-----|------|
|fieldInfo: |The field definition for which we want to print out the full XML schema|
Returns: The XML schema of the field



---
##### M:GSoft.Dynamite.Fields.FieldSchemaHelper.EnsureFieldFromSchema(Microsoft.SharePoint.SPFieldCollection,System.Xml.Linq.XElement)

 Adds a field defined in xml to a collection of fields. 

|Name | Description |
|-----|------|
|fieldCollection: |The SPField collection.|
|Name | Description |
|-----|------|
|fieldXml: |The field XML schema.|
Returns:  A string that contains the internal name of the new field. 

[[T:System.ArgumentNullException|T:System.ArgumentNullException]]:  fieldCollection or fieldXml 

[[T:System.FormatException|T:System.FormatException]]: Invalid xml.



---
# T:GSoft.Dynamite.Fields.Types.BooleanFieldInfo

 Definition of a Boolean field 



---
##### M:GSoft.Dynamite.Fields.Types.BooleanFieldInfo.#ctor(System.String,System.Guid,System.String,System.String,System.String)

 Initializes a new [[|T:GSoft.Dynamite.Fields.Types.BooleanFieldInfo]] instance 

|Name | Description |
|-----|------|
|internalName: |The internal name of the field|
|Name | Description |
|-----|------|
|id: |The field identifier|
|Name | Description |
|-----|------|
|displayNameResourceKey: |Display name resource key|
|Name | Description |
|-----|------|
|descriptionResourceKey: |Description resource key|
|Name | Description |
|-----|------|
|groupResourceKey: |Content group resource key|


---
##### M:GSoft.Dynamite.Fields.Types.BooleanFieldInfo.Schema(System.Xml.Linq.XElement)

 Extends a basic XML schema with the field type's extra attributes 

|Name | Description |
|-----|------|
|baseFieldSchema: | The basic field schema XML (Id, InternalName, DisplayName, etc.) on top of which we want to add field type-specific attributes |
Returns: The full field XML schema



---
# T:GSoft.Dynamite.Fields.Types.CurrencyFieldInfo

 Definition of a CurrencyFieldInfo info 



---
##### M:GSoft.Dynamite.Fields.Types.CurrencyFieldInfo.#ctor(System.String,System.Guid,System.String,System.String,System.String)

 Initializes a new CurrencyFieldInfo 

|Name | Description |
|-----|------|
|internalName: |The internal name of the field|
|Name | Description |
|-----|------|
|id: |The field identifier|
|Name | Description |
|-----|------|
|displayNameResourceKey: |Display name resource key|
|Name | Description |
|-----|------|
|descriptionResourceKey: |Description resource key|
|Name | Description |
|-----|------|
|groupResourceKey: |Content group resource key|


---
##### M:GSoft.Dynamite.Fields.Types.CurrencyFieldInfo.#ctor(System.Xml.Linq.XElement)

 Creates a new FieldInfo object from an existing field schema XML 

|Name | Description |
|-----|------|
|fieldSchemaXml: |Field's XML definition|


---
##### M:GSoft.Dynamite.Fields.Types.CurrencyFieldInfo.Schema(System.Xml.Linq.XElement)

 Extends a basic XML schema with the field type's extra attributes 

|Name | Description |
|-----|------|
|baseFieldSchema: | The basic field schema XML (Id, InternalName, DisplayName, etc.) on top of which we want to add field type-specific attributes |
Returns: The full field XML schema



---
##### P:GSoft.Dynamite.Fields.Types.CurrencyFieldInfo.LocaleId

 LCID of the culture that will determine the currency formatting 



---
##### P:GSoft.Dynamite.Fields.Types.CurrencyFieldInfo.Min

 Minimum value allowed 



---
##### P:GSoft.Dynamite.Fields.Types.CurrencyFieldInfo.Max

 Maximum value allowed 



---
# T:GSoft.Dynamite.Fields.Types.MediaFieldInfo

 Definition of a Rich Media (publishing audio/video) field 



---
##### M:GSoft.Dynamite.Fields.Types.MediaFieldInfo.#ctor(System.String,System.Guid,System.String,System.String,System.String)

 Initializes a new [[|T:GSoft.Dynamite.Fields.Types.GuidFieldInfo]] instance 

|Name | Description |
|-----|------|
|internalName: |The internal name of the field|
|Name | Description |
|-----|------|
|id: |The field identifier|
|Name | Description |
|-----|------|
|displayNameResourceKey: |Display name resource key|
|Name | Description |
|-----|------|
|descriptionResourceKey: |Description resource key|
|Name | Description |
|-----|------|
|groupResourceKey: |Content group resource key|


---
##### M:GSoft.Dynamite.Fields.Types.MediaFieldInfo.Schema(System.Xml.Linq.XElement)

 Extends a basic XML schema with the field type's extra attributes 

|Name | Description |
|-----|------|
|baseFieldSchema: | The basic field schema XML (Id, InternalName, DisplayName, etc.) on top of which we want to add field type-specific attributes |
Returns: The full field XML schema



---
# T:GSoft.Dynamite.Files.FileHelper

 FileHelper is a Helper class to handle file creation on document library 



---
# T:GSoft.Dynamite.Files.IFileHelper

 Interface for the File Helper, an expert responsible for file handling like file creation in list 



---
##### M:GSoft.Dynamite.Files.IFileHelper.EnsureFile(Microsoft.SharePoint.SPWeb,System.String,GSoft.Dynamite.Files.FileInfo)

 Method to ensure a file in a document library. Will create if not exist. 

|Name | Description |
|-----|------|
|web: |The web where the list or library is|
|Name | Description |
|-----|------|
|listTitle: |The list title where to ensure the file|
|Name | Description |
|-----|------|
|file: |The fileinfo containing all the information needed to create the file|
Returns: The file



---
##### M:GSoft.Dynamite.Files.FileHelper.#ctor(GSoft.Dynamite.Lists.IListLocator)

 Default constructor 

|Name | Description |
|-----|------|
|listLocator: |The expert to locate a List object|


---
##### M:GSoft.Dynamite.Files.FileHelper.EnsureFile(Microsoft.SharePoint.SPWeb,System.String,GSoft.Dynamite.Files.FileInfo)

 Method to ensure a file in a document library. Will create if not exist. 

|Name | Description |
|-----|------|
|web: |The web where the list or library is|
|Name | Description |
|-----|------|
|listTitle: |The list title where to ensure the file|
|Name | Description |
|-----|------|
|file: |The fileinfo containing all the information needed to create the file|
Returns: The file



---
# T:GSoft.Dynamite.Files.FileInfo

 Object containing information about a file. Used to create a file in a list/library 



---
##### M:GSoft.Dynamite.Files.FileInfo.#ctor(System.String,System.IO.Stream,System.Boolean)

 Default constructor 

|Name | Description |
|-----|------|
|fileName: |The filename|
|Name | Description |
|-----|------|
|data: |The data stream|
|Name | Description |
|-----|------|
|overwrite: |If we overwrite the file|


---
##### M:GSoft.Dynamite.Files.FileInfo.#ctor(System.String,System.IO.Stream)

 Constructor with overwrite at false 

|Name | Description |
|-----|------|
|fileName: |The filename|
|Name | Description |
|-----|------|
|data: |The file data|


---
##### P:GSoft.Dynamite.Files.FileInfo.FileName

 The filename of the file. usually contain the extension 



---
##### P:GSoft.Dynamite.Files.FileInfo.Data

 The data stream to write in the file 



---
##### P:GSoft.Dynamite.Files.FileInfo.Overwrite

 If we overwite the file or not 



---
##### P:GSoft.Dynamite.Files.FileInfo.Url

 The Url of the file, to check if exist 



---
# T:GSoft.Dynamite.Folders.IFolderHelper

 Helper for SharePoint folders 



---
##### M:GSoft.Dynamite.Folders.IFolderHelper.EnsureFolderHierarchy(Microsoft.SharePoint.SPList,GSoft.Dynamite.Folders.FolderInfo)

 Ensure a folder hierarchy in a list or library 

|Name | Description |
|-----|------|
|list: |The SharePoint list or library|
|Name | Description |
|-----|------|
|rootFolderInfo: |The metadata that should define the root folder of the list|
Returns: The list's root folder instance



---
##### M:GSoft.Dynamite.Folders.IFolderHelper.ResetWelcomePageToDefault(Microsoft.SharePoint.SPWeb)

 Method to revert to home page to the default web page 

|Name | Description |
|-----|------|
|web: |The web|


---
# T:GSoft.Dynamite.Lists.ListTemplateInfo

 Class to store a list template ID and its related feature ID 



---
##### M:GSoft.Dynamite.Lists.ListTemplateInfo.#ctor

 Default constructor for serialization purposes 



---
##### M:GSoft.Dynamite.Lists.ListTemplateInfo.#ctor(System.Int32,System.Guid)

 List Template constructor 

|Name | Description |
|-----|------|
|listTemplateTypeId: |List template Type (raw integer value)|
|Name | Description |
|-----|------|
|featureId: |List template type related feature ID|


---
##### P:GSoft.Dynamite.Lists.ListTemplateInfo.ListTempateTypeId

 List template Type (raw integer value) 



---
##### P:GSoft.Dynamite.Lists.ListTemplateInfo.FeatureId

 List template type related feature ID 



---
# T:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates

 Out of the box SP2013 List Templates Types (ID's) and related Feature ID's 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.XMLForm

 Built-in List Template 'XML Form' with ID '115' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.WorkflowServiceStore

 Built-in List Template 'Workflow Service Store' with ID '4501' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.WorkflowProcess

 Built-in List Template 'Workflow Process' with ID '118' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.WorkflowHistory

 Built-in List Template 'Workflow History' with ID '140' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.Whereabouts

 Built-in List Template 'Where Abouts' with ID '403' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.WhatsNew

 Built-in List Template 'What's New' with ID '425' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.WebpageLibrary

 Built-in List Template 'Web Page Library' with ID '119' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.VisioProcessRepositoryUs

 Built-in List Template 'Visio Process Repository Us' with ID '506' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.VisioProcessRepository

 Built-in List Template 'Visio Process Repository' with ID '505' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.Xlatelist

 Built-in List Template 'xlatelist' with ID '1301' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.TransMgmtLib

 Built-in List Template 'TransMgmtLib' with ID '1300' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.Timecard

 Built-in List Template 'timecard' with ID '420' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.TasksLegacy

 Built-in List Template 'tasks Legacy' with ID '107' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.Survey

 Built-in List Template 'Survey' with ID '102' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.SocialDataStore

 Built-in List Template 'Social Data Store' with ID '550' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.SlideLibrary

 Built-in List Template 'Slide Library' with ID '2100' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.SearchConfig

 Built-in List Template 'Search Config' with ID '101' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.Schedule

 Built-in List Template 'schEdule' with ID '400' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.ReportDocumentLibrary

 Built-in List Template 'Report Document Library' with ID '701' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.ReportList

 Built-in List Template 'Report List' with ID '433' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.Pages

 Built-in List Template 'Pages' with ID '850' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.PromotedLinks

 Built-in List Template 'Promoted Links' with ID '170' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.ProductCatalog

 Built-in List Template 'Product Catalog' with ID '751' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.Preservation

 Built-in List Template 'Preservation' with ID '1310' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.PerformancepointServicesWorkspace

 Built-in List Template 'Performancepoint Services Workspace' with ID '450' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.PerformancepointServicesDatasource

 Built-in List Template 'Performancepoint Services Datasource' with ID '460' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.PictureLibrary

 Built-in List Template 'Picture Library' with ID '109' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.PhonePNSubscribers

 Built-in List Template 'PhonePNSubscribers' with ID '2000' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.OfficeExtensionCatalog

 Built-in List Template 'OfficeExtensionCatalog' with ID '332' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.NoCodeWorkflow

 Built-in List Template 'No Code Workflow' with ID '117' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.NoCodePublicWorkflow

 Built-in List Template 'No Code Public Workflow' with ID '122' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.MySiteMicrobloggingList

 Built-in List Template 'MySite MicroBlogging List' with ID '544' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.MySiteDocumentLibrary

 Built-in List Template 'MySite Document Library' with ID '700' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.MonitoredAppsList

 Built-in List Template 'Monitored Apps List' with ID '401' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.MembershipList

 Built-in List Template 'Membership List' with ID '880' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.MaintenanceLogs

 Built-in List Template 'Maintenance Logs' with ID '175' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.Links

 Built-in List Template 'links' with ID '103' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.LegacyDocumentLibrary2010

 Built-in List Template 'Legacy Document Library' with ID '101' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.LegacyDocumentLibrary2013

 Built-in List Template 'Legacy Document Library' with ID '200' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.Issueslist

 Built-in List Template 'Issues list' with ID '1100' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.SupportFeatureConvertedList

 Built-in List Template 'Support Feature Converted List' with ID '10102' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.InPlaceRecordslibrary

 Built-in List Template 'In Place Records library' with ID '1302' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.InputMethodEditorDictionary

 Built-in List Template 'Input Method Editor Dictionary' with ID '499' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.HolidaysList

 Built-in List Template 'Holidays List' with ID '421' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.HierarchyTasksList

 Built-in List Template 'Hierarchy Tasks List' with ID '171' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.HelpLibrary

 Built-in List Template 'Help Library' with ID '151' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.GridList

 Built-in List Template 'Grid List' with ID '120' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.GanttTasksList

 Built-in List Template 'Gantt Tasks List' with ID '150' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.FCGroupsList

 Built-in List Template 'FC Groups List' with ID '401' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.FacilityList

 Built-in List Template 'Facility List' with ID '402' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.ExternalSubscriptions

 Built-in List Template 'External Subscriptions' with ID '2001' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.ExternalList

 Built-in List Template 'External List' with ID '600' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.EventsList

 Built-in List Template 'Events List' with ID '106' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.Eduentity

 Built-in List Template 'Eduentity' with ID '10051' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.Eduusersetting

 Built-in List Template 'Eduusersetting' with ID '10060' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.Eduannouncement

 Built-in List Template 'Eduannouncement' with ID '10401' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.Educalendar

 Built-in List Template 'Educalendar' with ID '10631' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.Eduentity1

 Built-in List Template 'Eduentity' with ID '10001' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.Eduexternalsyncsetting

 Built-in List Template 'Eduexternalsyncsetting' with ID '10061' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.Edudocument

 Built-in List Template 'Edudocument' with ID '10101' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.Eduannouncement1

 Built-in List Template 'Eduannouncement' with ID '10401' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.EduWorkItem

 Built-in List Template 'EduWorkItem' with ID '10007' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.EduQuiz

 Built-in List Template 'EduQuiz' with ID '10008' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.EDiscoverySources

 Built-in List Template 'EDiscovery Sources' with ID '1305' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.EDiscoverySourceInstances

 Built-in List Template 'EDiscovery Source Instances' with ID '1306' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.EDiscoverySourceGroups

 Built-in List Template 'EDiscovery Source Groups' with ID '1307' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.EDiscoveryCustodians

 Built-in List Template 'EDiscovery Custodians' with ID '1308' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.EDiscoverySavedSearches

 Built-in List Template 'EDiscovery Saved Searches' with ID '1309' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.EDiscoveryExports

 Built-in List Template 'EDiscovery Exports' with ID '1310' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.DocumentLibrary

 Built-in List Template 'Document Library' with ID '101' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.AcquisitionHistoryList

 Built-in List Template 'Acquisition History List' with ID '10099' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.DiscussionsList

 Built-in List Template 'Discussions List' with ID '108' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.DraftAppsList

 Built-in List Template 'Draft Apps List' with ID '1230' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.DataSourceLibrary

 Built-in List Template 'Data Source Library' with ID '110' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.DataConnectionLibrary

 Built-in List Template 'Data Connection Library' with ID '130' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.CustomList

 Built-in List Template 'Custom List' with ID '100' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.CorporateCatalog

 Built-in List Template 'Corporate Catalog' with ID '330' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.ContentFollowingList

 Built-in List Template 'Content Following List' with ID '530' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.Contactslist

 Built-in List Template 'Contacts list' with ID '105' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.CirculationList

 Built-in List Template 'Circulation List' with ID '405' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.Categorieslist

 Built-in List Template 'Categories list' with ID '500' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.PhoneCallMemoList

 Built-in List Template 'Phone Call Memo List' with ID '404' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.BlogSitePostslist

 Built-in List Template 'Blog Site Posts list' with ID '301' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.BlogSiteCommentslist

 Built-in List Template 'Blog Site Comments list' with ID '302' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.BlogSiteCategorieslist

 Built-in List Template 'Blog Site Categories list' with ID '303' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.SharePointPortalServerStatusIndicatorList

 Built-in List Template 'SharePoint Portal Server Status Indicator List' with ID '432' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.BIDataConnectionsLibrary

 Built-in List Template 'BI Data Connections Library' with ID '470' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.BIDashboardsLibrary

 Built-in List Template 'BI Dashboards Library' with ID '480' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.AssetLibrary

 Built-in List Template 'Asset Library' with ID '851' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.AppRequestList

 Built-in List Template 'App Request List' with ID '333' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.AnnouncementsList

 Built-in List Template 'Announcements List' with ID '104' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.AccessServicesUserApplicationLog

 Built-in List Template 'Access Services User Application Log' with ID '398' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.AccessServicesRestrictedList

 Built-in List Template 'Access Services Restricted List' with ID '397' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.AccessServicesSystemObjects

 Built-in List Template 'Access Services System Objects' with ID '399' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.AccessRequests

 Built-in List Template 'Access Requests' with ID '160' 



---
##### P:GSoft.Dynamite.Lists.Constants.BuiltInListTemplates.AbuseReportsList

 Built-in List Template 'Abuse Reports List' with ID '925' 



---
# T:GSoft.Dynamite.Lists.MetadataNavigationSettingsInfo

 Configuration object for metadata navigation and filtering for a list 



---
##### M:GSoft.Dynamite.Lists.MetadataNavigationSettingsInfo.#ctor

 Default constructor for serialization purposes 



---
##### M:GSoft.Dynamite.Lists.MetadataNavigationSettingsInfo.#ctor(GSoft.Dynamite.Lists.ListInfo,System.Boolean,System.Boolean,System.Boolean,System.Collections.Generic.IList{System.String},System.Collections.Generic.IList{System.String})

 Creates a new instance of MetadataNavigationSettingsInfo. Use this constructor if you have custom configurations 

|Name | Description |
|-----|------|
|list: |The associated list|
|Name | Description |
|-----|------|
|addFolderDefaultHierarchy: |True to view the folder hierachy in the treeview. False otherwise|
|Name | Description |
|-----|------|
|addContentTypeDefaultHierarchy: |True to view the content type hierachy in the treeview. False otherwise|
|Name | Description |
|-----|------|
|addContentTypeDefaultKeyFilter: |True to view the content type key filter. False otherwise|
|Name | Description |
|-----|------|
|hierachies: |Treeview hierachies to add based on fields internal names|
|Name | Description |
|-----|------|
|keyFilters: |Fields internal names act as key filters|


---
##### M:GSoft.Dynamite.Lists.MetadataNavigationSettingsInfo.#ctor(GSoft.Dynamite.Lists.ListInfo,System.Boolean,System.Boolean,System.Boolean)

 Creates a new instance of MetadataNavigationSettingsInfo. Use this constructor if you don't have any custom configurations 

|Name | Description |
|-----|------|
|list: |The associated list|
|Name | Description |
|-----|------|
|addFolderDefaultHierarchy: |True to view the folder hierachy in the treeview. False otherwise|
|Name | Description |
|-----|------|
|addContentTypeDefaultHierarchy: |True to view the content type hierachy in the treeview. False otherwise|
|Name | Description |
|-----|------|
|addContentTypeDefaultKeyFilter: |True to view the content type key filter. False otherwise|


---
##### P:GSoft.Dynamite.Lists.MetadataNavigationSettingsInfo.List

 The associated list 



---
##### P:GSoft.Dynamite.Lists.MetadataNavigationSettingsInfo.KeyFilters

 Fields internal names act as key filters 



---
##### P:GSoft.Dynamite.Lists.MetadataNavigationSettingsInfo.Hierarchies

 Treeview hierachies to add based on fields internal names 



---
##### P:GSoft.Dynamite.Lists.MetadataNavigationSettingsInfo.AddFolderDefaultHierarchy

 True to view the folder hierachy in the treeview. False otherwise 



---
##### P:GSoft.Dynamite.Lists.MetadataNavigationSettingsInfo.AddContentTypeDefaultHierarchy

 True to view the content type hierachy in the treeview. False otherwise 



---
##### P:GSoft.Dynamite.Lists.MetadataNavigationSettingsInfo.AddContentTypeDefaultKeyFilter

 True to view the content type key filter. False otherwise 



---
# T:GSoft.Dynamite.Navigation.ManagedNavigationInfo

 Metadata for taxonomy navigation configuration 



---
##### M:GSoft.Dynamite.Navigation.ManagedNavigationInfo.#ctor

 Default constructor for serialization purposes 



---
##### M:GSoft.Dynamite.Navigation.ManagedNavigationInfo.#ctor(GSoft.Dynamite.Taxonomy.TermSetInfo,System.Globalization.CultureInfo)

 Initializes a new [[|T:GSoft.Dynamite.Navigation.ManagedNavigationInfo]] instance 

|Name | Description |
|-----|------|
|termSet: |Metadata about the term set driving navigation|
|Name | Description |
|-----|------|
|language: |The current language being configured|


---
##### M:GSoft.Dynamite.Navigation.ManagedNavigationInfo.#ctor(GSoft.Dynamite.Taxonomy.TermSetInfo,GSoft.Dynamite.Taxonomy.TermGroupInfo,System.Globalization.CultureInfo)

 Initializes a new [[|T:GSoft.Dynamite.Navigation.ManagedNavigationInfo]] instance 

|Name | Description |
|-----|------|
|termSet: |Metadata about the term set driving navigation|
|Name | Description |
|-----|------|
|termGroup: |Metadata about the parent group of the term set driving navigation|
|Name | Description |
|-----|------|
|language: |The current language being configured|


---
##### M:GSoft.Dynamite.Navigation.ManagedNavigationInfo.#ctor(GSoft.Dynamite.Taxonomy.TermSetInfo,GSoft.Dynamite.Taxonomy.TermGroupInfo,System.Globalization.CultureInfo,System.Boolean,System.Boolean,System.Boolean)

 Initializes a new [[|T:GSoft.Dynamite.Navigation.ManagedNavigationInfo]] instance 

|Name | Description |
|-----|------|
|termSet: |Metadata about the term set driving navigation|
|Name | Description |
|-----|------|
|termGroup: |Metadata about the parent group of the term set driving navigation|
|Name | Description |
|-----|------|
|language: |The current language being configured|
|Name | Description |
|-----|------|
|addNewPagesToNavigation: |Whether new pages should be added to navigation term set automatically|
|Name | Description |
|-----|------|
|createFriendlyUrlsForNewsPages: |Whether catalog-type pages (such as news items) should use friendly URLs|
|Name | Description |
|-----|------|
|preserveTaggingOnTermSet: |Whether tagging with the term set should still be allowed|


---
##### P:GSoft.Dynamite.Navigation.ManagedNavigationInfo.AssociatedLanguage

 Link to navigation's language 



---
##### P:GSoft.Dynamite.Navigation.ManagedNavigationInfo.AddNewPagesToNavigation

 Gets or sets a value indicating whether to [add new pages to navigation]. 

`true` if [add new pages to navigation]; otherwise, `false`. 



---
##### P:GSoft.Dynamite.Navigation.ManagedNavigationInfo.CreateFriendlyUrlsForNewsPages

 Whether friendly URLs should be created for Catalog-type pages 



> TODO: Change this from News to something more general 



---
##### P:GSoft.Dynamite.Navigation.ManagedNavigationInfo.TermSet

 Gets or sets the name of the term set. 

 The name of the term set. 



---
##### P:GSoft.Dynamite.Navigation.ManagedNavigationInfo.TermGroup

 Gets or sets the name of the term group. 

 The name of the term group. 



---
##### P:GSoft.Dynamite.Navigation.ManagedNavigationInfo.PreserveTaggingOnTermSet

 Gets or sets a value indicating whether [preserve tagging on term set]. 

`true` if [preserve tagging on term set]; otherwise, `false`. 



---
# T:GSoft.Dynamite.Pages.IPageHelper

 Helper for SharePoint publishing pages 



---
##### M:GSoft.Dynamite.Pages.IPageHelper.EnsurePage(Microsoft.SharePoint.SPList,Microsoft.SharePoint.SPFolder,System.Collections.Generic.ICollection{GSoft.Dynamite.Pages.PageInfo})

 Ensure a collection of pages in a folder 

|Name | Description |
|-----|------|
|library: |The library|
|Name | Description |
|-----|------|
|folder: |The folder|
|Name | Description |
|-----|------|
|pages: |The page information|
Returns: A collection of publishing pages



---
##### M:GSoft.Dynamite.Pages.IPageHelper.EnsurePage(Microsoft.SharePoint.SPList,Microsoft.SharePoint.SPFolder,GSoft.Dynamite.Pages.PageInfo)

 Ensure a publishing page in a folder 

|Name | Description |
|-----|------|
|library: |The library|
|Name | Description |
|-----|------|
|folder: |The folder|
|Name | Description |
|-----|------|
|page: |The page information|
Returns: The publishing page object



---
##### M:GSoft.Dynamite.Pages.IPageHelper.GetPageLayout(Microsoft.SharePoint.Publishing.PublishingSite,System.String,System.Boolean)

 Get the page layout 

|Name | Description |
|-----|------|
|publishingSite: |the current publishing site|
|Name | Description |
|-----|------|
|pageLayoutName: |the page layout name|
|Name | Description |
|-----|------|
|excludeObsolete: |exclude obsolete page layout|
Returns: the page layout



---
##### M:GSoft.Dynamite.Pages.IPageHelper.EnsurePageLayout(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Pages.PageLayoutInfo)

 Configures a page layout 

|Name | Description |
|-----|------|
|site: |The site|
|Name | Description |
|-----|------|
|pageLayoutInfo: |The page layout info|
Returns: The page layout



---
# T:GSoft.Dynamite.Search.FacetedNavigationInfo

 Represents faceted navigation configuration for a taxonomy term 



---
##### M:GSoft.Dynamite.Search.FacetedNavigationInfo.#ctor

 Default constructor for serialization purposes 



---
##### M:GSoft.Dynamite.Search.FacetedNavigationInfo.#ctor(GSoft.Dynamite.Taxonomy.TermInfo,System.Collections.Generic.IList{GSoft.Dynamite.Search.RefinerInfo})

 Creates a new FacetedNavigationInfo object 

|Name | Description |
|-----|------|
|term: |The term information|
|Name | Description |
|-----|------|
|refiners: |The refiners|


---
##### P:GSoft.Dynamite.Search.FacetedNavigationInfo.Term

 The taxonomy term 



---
##### P:GSoft.Dynamite.Search.FacetedNavigationInfo.Refiners

 The refiners list 



---
# T:GSoft.Dynamite.Search.RefinerInfo

 Defines a refiner for a faceted search configuration 



---
##### M:GSoft.Dynamite.Search.RefinerInfo.#ctor

 Default constructor for serialization purposes 



---
##### M:GSoft.Dynamite.Search.RefinerInfo.#ctor(System.String,GSoft.Dynamite.Search.Enums.RefinerType,System.String,System.String,System.Int32,GSoft.Dynamite.Search.Enums.RefinerSortBy,GSoft.Dynamite.Search.Enums.RefinerSortOrder,System.String,System.Boolean)

 Creates a new refiner info 

|Name | Description |
|-----|------|
|managedPropertyName: |The managed property name|
|Name | Description |
|-----|------|
|type: |The type of the refiner|
|Name | Description |
|-----|------|
|displayTemplateJsFile: |The display template url (relative site collection JavaScript file)|
|Name | Description |
|-----|------|
|displayName: |The display name which will appear in the refinement panel web part|
|Name | Description |
|-----|------|
|maxNumberRefinementOptions: |The maximum number of refinements|
|Name | Description |
|-----|------|
|sortBy: |The sort by|
|Name | Description |
|-----|------|
|sortOrder: |The sort order|
|Name | Description |
|-----|------|
|intervals: |The intervals (only if it is a DateTime)|
|Name | Description |
|-----|------|
|useDefaultDateIntervals: |Specifies if the refiner must use the default intervals (only in the case of DateTime)|


---
##### M:GSoft.Dynamite.Search.RefinerInfo.#ctor(System.String,GSoft.Dynamite.Search.Enums.RefinerType,System.Boolean)

 Creates a new refiner info 

|Name | Description |
|-----|------|
|managedPropertyName: |The managed property name|
|Name | Description |
|-----|------|
|type: |The type of the refiner|
|Name | Description |
|-----|------|
|isMultivalue: |Specifies the default display template to use (simple or multi value)|


---
##### P:GSoft.Dynamite.Search.RefinerInfo.SortOrder

 The sort order. Possible values: "ascending", "descending" 



---
##### P:GSoft.Dynamite.Search.RefinerInfo.MaxNumberRefinementOptions

 The maximum number or refinements that appear in the refinement panel web part 



---
##### P:GSoft.Dynamite.Search.RefinerInfo.ManagedPropertyName

 Specifies the search managed property name which the refiner belongs to 



---
##### P:GSoft.Dynamite.Search.RefinerInfo.IsMultivalue

 If no display template is chosen, specifies the default display template to use (simple or multi value) 



---
##### P:GSoft.Dynamite.Search.RefinerInfo.RefinerType

 The refiner type (Text or DateTime) 



---
##### P:GSoft.Dynamite.Search.RefinerInfo.SortBy

 The sort by option (By name, By count or By number) 



---
##### P:GSoft.Dynamite.Search.RefinerInfo.DisplayTemplateJsLocation

 Relative site collection (with tilde) display template JavaScript file url 



---
##### P:GSoft.Dynamite.Search.RefinerInfo.DisplayName

 The display name which will appear in the refinement panel web part 



---
##### P:GSoft.Dynamite.Search.RefinerInfo.UseDefaultDateIntervals

 Specifies if the refiner must use the default intervals (only in the case of DateTime) 



---
##### P:GSoft.Dynamite.Search.RefinerInfo.RefinerSpecStringOverride

 Specifies an override of the refiner specification 



---
##### P:GSoft.Dynamite.Search.RefinerInfo.Intervals

 The intervals (only if it is a DateTime) 



---
##### P:GSoft.Dynamite.Search.RefinerInfo.RefinementString

 The auto calculated refinement string for the term custom property 



---
##### P:GSoft.Dynamite.Search.RefinerInfo.Alias

 The alias of the refiner 



---
# T:GSoft.Dynamite.Search.Enums.RefinerSortOrder

 Sort order for a refiner 



---
##### F:GSoft.Dynamite.Search.Enums.RefinerSortOrder.Ascending

 Ascending sort 



---
##### F:GSoft.Dynamite.Search.Enums.RefinerSortOrder.Descending

 Descending sort 



---
# T:GSoft.Dynamite.Search.Enums.RefinerSortBy

 Sort by type for a refiner 



---
##### F:GSoft.Dynamite.Search.Enums.RefinerSortBy.Name

 Sort by name (for text refiners) 



---
##### F:GSoft.Dynamite.Search.Enums.RefinerSortBy.Count

 Sort by count (i.e. the number of results that match this refiner) 



---
##### F:GSoft.Dynamite.Search.Enums.RefinerSortBy.Number

 Sort by number (for integer refiners) 



---
# T:GSoft.Dynamite.Search.Enums.RefinerType

 Refiner type 



---
##### F:GSoft.Dynamite.Search.Enums.RefinerType.DateTime

 DateTime refiner 



---
##### F:GSoft.Dynamite.Search.Enums.RefinerType.Text

 Text refiner 



---
##### F:GSoft.Dynamite.Search.Enums.RefinerType.Integer

 Integer refiner 



---
# T:GSoft.Dynamite.Search.ResultTypeInfo

 Easily serializable SharePoint search result type metadata 



---
##### M:GSoft.Dynamite.Search.ResultTypeInfo.#ctor

 Default constructor for serialization purposes only 



---
##### M:GSoft.Dynamite.Search.ResultTypeInfo.#ctor(System.String,GSoft.Dynamite.Branding.DisplayTemplateInfo,GSoft.Dynamite.Search.ResultSourceInfo)

 Initializes a new [[|T:GSoft.Dynamite.Search.ResultTypeInfo]] instance 

|Name | Description |
|-----|------|
|name: |The name of the type|
|Name | Description |
|-----|------|
|displayTemplate: |Display template metadata|
|Name | Description |
|-----|------|
|resultSource: |Result source metadata|


---
##### P:GSoft.Dynamite.Search.ResultTypeInfo.Name

 Name of the result type 



---
##### P:GSoft.Dynamite.Search.ResultTypeInfo.OptimizeForFrequenUse

 Whether the result type is optimized for frequent use 



---
##### P:GSoft.Dynamite.Search.ResultTypeInfo.Priority

 The priority of the result type 



---
##### P:GSoft.Dynamite.Search.ResultTypeInfo.DisplayTemplate

 Associated display template metadata 



---
##### P:GSoft.Dynamite.Search.ResultTypeInfo.ResultSource

 Associated result source metadata 



---
##### P:GSoft.Dynamite.Search.ResultTypeInfo.Rules

 The type's rules 



---
##### P:GSoft.Dynamite.Search.ResultTypeInfo.DisplayProperties

 The type's managed property metadata 



---
# T:GSoft.Dynamite.Search.ResultTypeRuleInfo

 Result type rule metadata 



---
##### M:GSoft.Dynamite.Search.ResultTypeRuleInfo.#ctor

 Default constructor for serialization purposes 



---
##### M:GSoft.Dynamite.Search.ResultTypeRuleInfo.#ctor(GSoft.Dynamite.Search.ManagedPropertyInfo,Microsoft.Office.Server.Search.Administration.PropertyRuleOperator.DefaultOperator,System.Collections.Generic.ICollection{System.String})

 Initializes a new result type rule 

|Name | Description |
|-----|------|
|property: |Managed property metadata|
|Name | Description |
|-----|------|
|propertyOperator: |The operator|
|Name | Description |
|-----|------|
|values: |The associated values|


---
##### P:GSoft.Dynamite.Search.ResultTypeRuleInfo.PropertyName

 The managed property name 



---
##### P:GSoft.Dynamite.Search.ResultTypeRuleInfo.Operator

 The operator 



---
##### P:GSoft.Dynamite.Search.ResultTypeRuleInfo.Values

 The associated values 



---
# T:GSoft.Dynamite.Search.Enums.ResultSourceUpdateBehavior

 The update mode for the result source 



---
##### F:GSoft.Dynamite.Search.Enums.ResultSourceUpdateBehavior.OverwriteResultSource

 Delete and recreate the result source if already exists 



---
##### F:GSoft.Dynamite.Search.Enums.ResultSourceUpdateBehavior.OverwriteQuery

 Overwrite only the query string of the result source 



---
##### F:GSoft.Dynamite.Search.Enums.ResultSourceUpdateBehavior.AppendToQuery

 Append string to the existing query 



---
##### F:GSoft.Dynamite.Search.Enums.ResultSourceUpdateBehavior.RevertQuery

 Rollback the query to its previous state 



---
##### F:GSoft.Dynamite.Search.Enums.ResultSourceUpdateBehavior.NoChangesIfAlreadyExists

 Don't make any changes on the result source if already exists 



---
# T:GSoft.Dynamite.Sites.SiteInfo

 Site Collection definition 



---
##### M:GSoft.Dynamite.Sites.SiteInfo.#ctor(System.String,System.String)

 Initializes a new site metadata object 

|Name | Description |
|-----|------|
|url: |The site's Uri-parse-able URL|
|Name | Description |
|-----|------|
|name: |The site's name|


---
##### M:GSoft.Dynamite.Sites.SiteInfo.#ctor(System.Uri,System.String)

 Initializes a new site metadata object 

|Name | Description |
|-----|------|
|url: |The site's Uri-parse-able URL|
|Name | Description |
|-----|------|
|name: |The site's name|


---
##### P:GSoft.Dynamite.Sites.SiteInfo.Url

 Site collection Url 



---
##### P:GSoft.Dynamite.Sites.SiteInfo.Name

 Name of the site collection 



---
# T:GSoft.Dynamite.Pages.TermDrivenPageSettingInfo

 Definition for Term/TermSet navigation settings 



---
##### M:GSoft.Dynamite.Pages.TermDrivenPageSettingInfo.#ctor

 Default constructor for serialization purposes 



---
##### M:GSoft.Dynamite.Pages.TermDrivenPageSettingInfo.#ctor(GSoft.Dynamite.Taxonomy.TermSetInfo,System.String,System.String)

 Initializes a new [[|T:GSoft.Dynamite.Pages.TermDrivenPageSettingInfo]] instance 

|Name | Description |
|-----|------|
|termSet: |The term set|
|Name | Description |
|-----|------|
|targetUrlForChildTerms: |The target page for child terms|
|Name | Description |
|-----|------|
|catalogTargetUrlForChildTerms: |The target catalog page for child terms|


---
##### M:GSoft.Dynamite.Pages.TermDrivenPageSettingInfo.#ctor(GSoft.Dynamite.Taxonomy.TermInfo,System.String,System.String,System.String,System.String,System.Boolean,System.Boolean)

 Initializes a new [[|T:GSoft.Dynamite.Pages.TermDrivenPageSettingInfo]] instance 

|Name | Description |
|-----|------|
|term: |The target term|
|Name | Description |
|-----|------|
|targetUrl: |The destination URL|
|Name | Description |
|-----|------|
|catalogTargetUrl: |The catalog destination URL|
|Name | Description |
|-----|------|
|targetUrlForChildTerms: |The target URL for child terms|
|Name | Description |
|-----|------|
|catalogTargetUrlForChildTerms: |The catalog target URL for child terms|
|Name | Description |
|-----|------|
|excludeFromGlobalNav: |Whether the term should be excluded from global navigation|
|Name | Description |
|-----|------|
|excludeFromCurrentNav: |Whether the term should be excluded from current navigation|


---
##### M:GSoft.Dynamite.Pages.TermDrivenPageSettingInfo.#ctor(GSoft.Dynamite.Taxonomy.TermInfo,System.String)

 Initializes a new [[|T:GSoft.Dynamite.Pages.TermDrivenPageSettingInfo]] instance 

|Name | Description |
|-----|------|
|term: |The target term|
|Name | Description |
|-----|------|
|simpleLinkOrHeader: |The simple link or header metadata|


---
##### P:GSoft.Dynamite.Pages.TermDrivenPageSettingInfo.TermSet

 Term set of the page's term 



---
##### P:GSoft.Dynamite.Pages.TermDrivenPageSettingInfo.Term

 The page's associated term 



---
##### P:GSoft.Dynamite.Pages.TermDrivenPageSettingInfo.IsTermSet

 Was defined with a term set 



---
##### P:GSoft.Dynamite.Pages.TermDrivenPageSettingInfo.IsTerm

 Was defined with a term 



---
##### P:GSoft.Dynamite.Pages.TermDrivenPageSettingInfo.TargetUrl

 Target navigation URL for items tagged with the current term 



---
##### P:GSoft.Dynamite.Pages.TermDrivenPageSettingInfo.TargetUrlForChildTerms

 Target navigation URL for all items tagged with child terms of the current term 



---
##### P:GSoft.Dynamite.Pages.TermDrivenPageSettingInfo.CatalogTargetUrl

 The catalog target URL 



---
##### P:GSoft.Dynamite.Pages.TermDrivenPageSettingInfo.CatalogTargetUrlForChildTerms

 The catalog child terms target URL 



---
##### P:GSoft.Dynamite.Pages.TermDrivenPageSettingInfo.ExcludeFromGlobalNavigation

 Whether term should be excluded from global navigation 



---
##### P:GSoft.Dynamite.Pages.TermDrivenPageSettingInfo.ExcludeFromCurrentNavigation

 Whether term should be excluded from current navigation 



---
##### P:GSoft.Dynamite.Pages.TermDrivenPageSettingInfo.SimpleLinkOrHeader

 Simple link or header metadata 



---
##### P:GSoft.Dynamite.Pages.TermDrivenPageSettingInfo.IsSimpleLinkOrHeader

 Whether simple link or header metadata is provided 



---
# T:GSoft.Dynamite.Globalization.Variations.VariationSettingsInfo

 Variations settings definition 



---
##### M:GSoft.Dynamite.Globalization.Variations.VariationSettingsInfo.#ctor

 Default constructor 



---
##### P:GSoft.Dynamite.Globalization.Variations.VariationSettingsInfo.CreateHierarchies

 Gets or sets the create hierarchies flag 



---
##### P:GSoft.Dynamite.Globalization.Variations.VariationSettingsInfo.EnableAutoSpawn

 Enable ("true") or disable ("false") auto spawn 



---
##### P:GSoft.Dynamite.Globalization.Variations.VariationSettingsInfo.AutoSpawnStopAfterDelete

 Enable ("true") or disable ("false") auto spawn stop after delete 



---
##### P:GSoft.Dynamite.Globalization.Variations.VariationSettingsInfo.UpdateWebParts

 Enable ("true") or disable ("false") the web parts' update process 



---
##### P:GSoft.Dynamite.Globalization.Variations.VariationSettingsInfo.CopyResources

 Enable ("true") or disable ("false") the resources copy 



---
##### P:GSoft.Dynamite.Globalization.Variations.VariationSettingsInfo.SendNotificationEmail

 Enable ("true") or disable ("false") the email notification 



---
##### P:GSoft.Dynamite.Globalization.Variations.VariationSettingsInfo.SourceVarRootWebTemplate

 The source web template ("CMSPUBLISHING#0") 



---
##### P:GSoft.Dynamite.Globalization.Variations.VariationSettingsInfo.Labels

 Supported language labels 



---
# T:GSoft.Dynamite.Fields.Types.GuidFieldInfo

 Definition of a GUID field 



---
##### M:GSoft.Dynamite.Fields.Types.GuidFieldInfo.#ctor(System.String,System.Guid,System.String,System.String,System.String)

 Initializes a new [[|T:GSoft.Dynamite.Fields.Types.GuidFieldInfo]] instance 

|Name | Description |
|-----|------|
|internalName: |The internal name of the field|
|Name | Description |
|-----|------|
|id: |The field identifier|
|Name | Description |
|-----|------|
|displayNameResourceKey: |Display name resource key|
|Name | Description |
|-----|------|
|descriptionResourceKey: |Description resource key|
|Name | Description |
|-----|------|
|groupResourceKey: |Content group resource key|


---
##### M:GSoft.Dynamite.Fields.Types.GuidFieldInfo.Schema(System.Xml.Linq.XElement)

 Extends a basic XML schema with the field type's extra attributes 

|Name | Description |
|-----|------|
|baseFieldSchema: | The basic field schema XML (Id, InternalName, DisplayName, etc.) on top of which we want to add field type-specific attributes |
Returns: The full field XML schema



---
# T:GSoft.Dynamite.Globalization.IMuiHelper

 A helper for dealing with the Multilanguage UI. 



---
##### M:GSoft.Dynamite.Globalization.IMuiHelper.EnsureLanguageSupport(Microsoft.SharePoint.SPWeb,System.Globalization.CultureInfo)

 Ensures the language support for the specified language. 

|Name | Description |
|-----|------|
|web: |The web|
|Name | Description |
|-----|------|
|language: |The UI language you wish to ensure support for (language pack must be installed)|


---
# T:GSoft.Dynamite.Globalization.Languages

 Class to interact with all the languages 



---
##### F:GSoft.Dynamite.Globalization.Languages.AvailableLanguages

 Private list of all languages available in Dynamite 



---
##### M:GSoft.Dynamite.Globalization.Languages.TwoLetterISOLanguageNameToFullName(System.String)

 Method to get the language full name from the TwoLetter ISO language 

|Name | Description |
|-----|------|
|twoLetterIsoLanguage: |The two letter representing the language in ISO|
Returns: The full name string



---
# T:GSoft.Dynamite.Globalization.Variations.IVariationHelper

 SharePoint variations helper 



---
##### M:GSoft.Dynamite.Globalization.Variations.IVariationHelper.IsCurrentWebSourceLabel(Microsoft.SharePoint.SPWeb)

 Determines whether [the specified web] [is current web source label]. 

|Name | Description |
|-----|------|
|web: |The web.|
Returns: A boolean value which indicates if the current web is the source variation label.



---
##### M:GSoft.Dynamite.Globalization.Variations.IVariationHelper.IsVariationsEnabled(Microsoft.SharePoint.SPSite)

 Determines if variations are enabled on a site. 

|Name | Description |
|-----|------|
|site: |The site.|
Returns: A boolean value which indicates if the current site has variations enabled.



---
##### M:GSoft.Dynamite.Globalization.Variations.IVariationHelper.GetVariationLabels(Microsoft.SharePoint.SPSite,System.String)

 Get the variations labels for the site collection. NOTE: Also possible with the static Microsoft.SharePoint.Publishing Variations object by faking a SPContext 

|Name | Description |
|-----|------|
|site: |The site.|
|Name | Description |
|-----|------|
|labelToSync: |The label name to Sync. example: `"en"` or `"fr"`.|
Returns: A collection of unique label.



---
##### M:GSoft.Dynamite.Globalization.Variations.IVariationHelper.GetVariationLabels(Microsoft.SharePoint.SPSite)

 Get the variations labels for the site collection. NOTE: Also possible with the static Microsoft.SharePoint.Publishing Variations object by faking a SPContext 

|Name | Description |
|-----|------|
|site: |The site.|
Returns: A collection of unique label.



---
##### M:GSoft.Dynamite.Globalization.Variations.IVariationHelper.GetVariationLabels(System.Uri,System.Boolean)

 Get the variations labels using current the current SPContext 

|Name | Description |
|-----|------|
|currentUrl: |The current url context|
Returns: A collection of unique label.

|Name | Description |
|-----|------|
|excludeCurrentLabel: |True to exclude the current context label. False otherwise|


---
##### M:GSoft.Dynamite.Globalization.Variations.IVariationHelper.SetupVariations(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Globalization.Variations.VariationSettingsInfo)

 Setup variations on a site 

|Name | Description |
|-----|------|
|site: |The site|
|Name | Description |
|-----|------|
|variationSettings: |The variation settings|


---
##### M:GSoft.Dynamite.Globalization.Variations.IVariationHelper.GetVariationLabelHiddenList(Microsoft.SharePoint.SPSite)

 Get the hidden relationships list for a site collection. 

|Name | Description |
|-----|------|
|site: |The site.|
Returns: The relationships list.



---
##### M:GSoft.Dynamite.Globalization.Variations.IVariationHelper.GetRelationshipsHiddenList(Microsoft.SharePoint.SPSite)

 Get the hidden variation labels for a site collection. 

|Name | Description |
|-----|------|
|site: |The site.|
Returns: the variation labels list.



---
# T:GSoft.Dynamite.Globalization.Variations.IVariationSyncHelper

 Forces the synchronization (i.e. copy from source label to destination language) of lists and webs in the variations process 



---
##### M:GSoft.Dynamite.Globalization.Variations.IVariationSyncHelper.SyncList(Microsoft.SharePoint.SPWeb,GSoft.Dynamite.Lists.ListInfo,System.Collections.Generic.IList{GSoft.Dynamite.Globalization.Variations.VariationLabelInfo})

 Sync a SPList for multiple target labels 

|Name | Description |
|-----|------|
|web: |The web|
|Name | Description |
|-----|------|
|listInfo: |The source list metadata|
|Name | Description |
|-----|------|
|labels: |The destination labels|


---
##### M:GSoft.Dynamite.Globalization.Variations.IVariationSyncHelper.SyncList(Microsoft.SharePoint.SPList,System.String)

 Sync a SPList for a target label 

|Name | Description |
|-----|------|
|listToSync: |The source SPList instance to sync.|
|Name | Description |
|-----|------|
|labelToSync: |The label name to Sync. example: `"en"` or `"fr"`.|


---
##### M:GSoft.Dynamite.Globalization.Variations.IVariationSyncHelper.SyncWeb(Microsoft.SharePoint.SPWeb,System.Collections.Generic.IList{GSoft.Dynamite.Globalization.Variations.VariationLabelInfo})

 Sync a SPList for multiple target labels 

|Name | Description |
|-----|------|
|web: |The web|
|Name | Description |
|-----|------|
|labels: |Variations labels|


---
##### M:GSoft.Dynamite.Globalization.Variations.IVariationSyncHelper.SyncWeb(Microsoft.SharePoint.SPWeb,System.String)

 Sync a SPWeb with variations 

|Name | Description |
|-----|------|
|web: |The source web instance to sync.|
|Name | Description |
|-----|------|
|labelToSync: |Source label to sync|


---
# T:GSoft.Dynamite.Branding.DisplayTemplateHelper

 Helper class for display template work 



---
##### M:GSoft.Dynamite.Branding.DisplayTemplateHelper.#ctor(GSoft.Dynamite.Logging.ILogger)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Branding.DisplayTemplateHelper]] class. 

|Name | Description |
|-----|------|
|logger: |The logger.|


---
##### M:GSoft.Dynamite.Branding.DisplayTemplateHelper.GenerateJavaScriptFile(System.Collections.Generic.IList{Microsoft.SharePoint.SPFile})

 Generates the java script file corresponding to the HTML file. 

|Name | Description |
|-----|------|
|htmlFiles: |The HTML files.|


---
##### P:GSoft.Dynamite.Branding.DisplayTemplateHelper.DisplayTemplatesFolder

 Folder name for Display Templates 



---
##### P:GSoft.Dynamite.Branding.DisplayTemplateHelper.ContentWebPartFolder

 Folder name for Content WebPart Folder 



---
##### P:GSoft.Dynamite.Branding.DisplayTemplateHelper.SearchFolder

 Folder name for Search 



---
##### P:GSoft.Dynamite.Branding.DisplayTemplateHelper.FilterFolder

 Folder name for Filter 



---
# T:GSoft.Dynamite.Branding.ImageRenditionHelper

 Helper class to work with image matchingRenditions 



---
##### M:GSoft.Dynamite.Branding.ImageRenditionHelper.#ctor(GSoft.Dynamite.Logging.ILogger)

 Default constructor 

|Name | Description |
|-----|------|
|logger: |The logger|


---
##### M:GSoft.Dynamite.Branding.ImageRenditionHelper.EnsureImageRendition(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Branding.ImageRenditionInfo)

 Method to ensure an image matchingRenditions in the current site 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|imageRenditionInfo: |The image matchingRenditions to add/update|


---
##### M:GSoft.Dynamite.Branding.ImageRenditionHelper.RemoveImageRendition(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Branding.ImageRenditionInfo)

 Method to remove an image matchingRenditions if is exist 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|imageRenditionInfo: |The image matchingRenditions to remove|


---
##### M:GSoft.Dynamite.Branding.ImageRenditionHelper.RemoveImageRendition(Microsoft.SharePoint.SPSite,System.String)

 Method to remove an image matchingRenditions if is exist 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|containsPattern: |Pattern to match to remove Image Rendition|


---
# T:GSoft.Dynamite.Caml.ICamlUtils

 CAML utility methods. 



---
##### M:GSoft.Dynamite.Caml.ICamlUtils.TrimIfNotNullOrEmpty(System.String)

 Trimming utility for rich text content returned from SPQueries 

|Name | Description |
|-----|------|
|toTrim: |The content to trim|
Returns: The trimmed string



---
# T:GSoft.Dynamite.Configuration.IPropertyBagHelper

 Helper to interact with the Property bags 



---
##### M:GSoft.Dynamite.Configuration.IPropertyBagHelper.GetMostNestedValue(Microsoft.SharePoint.SPWeb,System.String)

 Method to get the most nested value for the key 

|Name | Description |
|-----|------|
|web: |The web to start looking for the key|
|Name | Description |
|-----|------|
|key: |The key|
Returns: A serialized version of the value or null if not found



---
##### M:GSoft.Dynamite.Configuration.IPropertyBagHelper.SetWebValues(System.Uri,System.Collections.Generic.IList{GSoft.Dynamite.Configuration.PropertyBagValue})

 Method to Set a value in a Web scoped property bag 

|Name | Description |
|-----|------|
|webUrl: |The Url of the web|
|Name | Description |
|-----|------|
|propertyBagValues: |The property bag values|


---
##### M:GSoft.Dynamite.Configuration.IPropertyBagHelper.SetWebValues(Microsoft.SharePoint.SPWeb,System.Collections.Generic.IList{GSoft.Dynamite.Configuration.PropertyBagValue})

 Method to Set a value in a Web scoped property bag 

|Name | Description |
|-----|------|
|web: |The web|
|Name | Description |
|-----|------|
|propertyBagValues: |The property bag values|


---
##### M:GSoft.Dynamite.Configuration.IPropertyBagHelper.GetWebValue(Microsoft.SharePoint.SPWeb,System.String)

 Method to Get a value in the Web scoped property bag 

|Name | Description |
|-----|------|
|web: |The web to get the value from|
|Name | Description |
|-----|------|
|key: |The key|
Returns: A serialized version of the object stored or null if no key found



---
##### M:GSoft.Dynamite.Configuration.IPropertyBagHelper.GetSiteValue(Microsoft.SharePoint.SPSite,System.String)

 Method to Get a value in the Site scoped property bag 

|Name | Description |
|-----|------|
|site: |The Site to get the value from|
|Name | Description |
|-----|------|
|key: |The key|
Returns: A serialized version of the object stored or null if no key found



---
##### M:GSoft.Dynamite.Configuration.IPropertyBagHelper.GetWebApplicationValue(Microsoft.SharePoint.Administration.SPWebApplication,System.String)

 Method to get the Web Application value for the key 

|Name | Description |
|-----|------|
|webApplication: |The WebApplication|
|Name | Description |
|-----|------|
|key: |The Key|
Returns: A serialized version of the value or null if not found



---
##### M:GSoft.Dynamite.Configuration.IPropertyBagHelper.SetWebApplicationValue(System.Uri,System.Collections.Generic.IList{GSoft.Dynamite.Configuration.PropertyBagValue})

 Method to set a web application value 

|Name | Description |
|-----|------|
|webApplicationUrl: |The url of the Web Application|
|Name | Description |
|-----|------|
|propertyBagValues: |The property bag values to insert|


---
# T:GSoft.Dynamite.Configuration.PropertyBagConfiguration

 Implementation of the IConfiguration interface using the PropertyBag to get values 



---
# T:GSoft.Dynamite.Configuration.IConfiguration

 Configuration Interface. Describe the contract to implement to be able to get some configuration data. 



---
##### M:GSoft.Dynamite.Configuration.IConfiguration.GetByKeyByMostNestedScope(Microsoft.SharePoint.SPWeb,System.String)

 Method to get a configuration value with a specific Key 

|Name | Description |
|-----|------|
|web: |The current web|
|Name | Description |
|-----|------|
|key: |A key to retrieve the value|
Returns: A serialized version of the value



> The implementation of this method should check on the most nested scope first than fallback on the next. Web > Site > WebApplication > Farm 



---
##### M:GSoft.Dynamite.Configuration.IConfiguration.GetErrorEmailByMostNestedScope(Microsoft.SharePoint.SPWeb)

 Method to get the Mail to send exception and errors 

|Name | Description |
|-----|------|
|web: |The current web|
Returns: Comma separated emails



> The implementation of this method should check on the most nested scope first than fallback on the next. Web > Site > WebApplication > Farm 



---
##### M:GSoft.Dynamite.Configuration.IConfiguration.GetGoogleAnalyticsIdByMostNestedScope(Microsoft.SharePoint.SPWeb)

 Method to get the google analytics Id 

|Name | Description |
|-----|------|
|web: |The current web|
Returns: the google analytics id



> The implementation of this method should check on the most nested scope first than fallback on the next. Web > Site > WebApplication > Farm 



---
##### M:GSoft.Dynamite.Configuration.PropertyBagConfiguration.#ctor(GSoft.Dynamite.Configuration.IPropertyBagHelper)

 Property Bag Configuration item 

|Name | Description |
|-----|------|
|propertyBagHelper: |The property bag helper|


---
##### M:GSoft.Dynamite.Configuration.PropertyBagConfiguration.GetByKeyByMostNestedScope(Microsoft.SharePoint.SPWeb,System.String)

 Method to get a configuration value with a specific Key in the property bags 

|Name | Description |
|-----|------|
|web: |The current web|
|Name | Description |
|-----|------|
|key: |A key to retrieve the value|
Returns: A serialized version of the value



> The implementation of this method should check on the most nested scope first than fallback on the next. Web > Site > WebApplication > Farm 



---
##### M:GSoft.Dynamite.Configuration.PropertyBagConfiguration.GetErrorEmailByMostNestedScope(Microsoft.SharePoint.SPWeb)

 Method to get the Mail to send exception and errors in the property bags 

|Name | Description |
|-----|------|
|web: |The current web|
Returns: Comma separated emails



> The implementation of this method should check on the most nested scope first than fallback on the next. Web > Site > WebApplication > Farm 



---
##### M:GSoft.Dynamite.Configuration.PropertyBagConfiguration.GetGoogleAnalyticsIdByMostNestedScope(Microsoft.SharePoint.SPWeb)

 Method to get the google analytics Id 

|Name | Description |
|-----|------|
|web: |The current web|
Returns: the google analytics id



> The implementation of this method should check on the most nested scope first than fallback on the next. Web > Site > WebApplication > Farm 



---
# T:GSoft.Dynamite.Configuration.PropertyBagHelper

 Helper class to interact with the Property bags 



---
##### M:GSoft.Dynamite.Configuration.PropertyBagHelper.#ctor(GSoft.Dynamite.Logging.ILogger)

 Default constructor 

|Name | Description |
|-----|------|
|logger: |A logger|


---
##### M:GSoft.Dynamite.Configuration.PropertyBagHelper.GetMostNestedValue(Microsoft.SharePoint.SPWeb,System.String)

 Method to get the most nested value for the key 

|Name | Description |
|-----|------|
|web: |The web to start looking for the key|
|Name | Description |
|-----|------|
|key: |The key|
Returns: A serialized version of the value or null if not found



---
##### M:GSoft.Dynamite.Configuration.PropertyBagHelper.SetWebValues(System.Uri,System.Collections.Generic.IList{GSoft.Dynamite.Configuration.PropertyBagValue})

 Method to Set a value in a Web scoped property bag 

|Name | Description |
|-----|------|
|webUrl: |The Url of the web|
|Name | Description |
|-----|------|
|propertyBagValues: |The property bag values|


---
##### M:GSoft.Dynamite.Configuration.PropertyBagHelper.SetWebValues(Microsoft.SharePoint.SPWeb,System.Collections.Generic.IList{GSoft.Dynamite.Configuration.PropertyBagValue})

 Method to Set a value in a Web scoped property bag 

|Name | Description |
|-----|------|
|web: |The web|
|Name | Description |
|-----|------|
|propertyBagValues: |The property bag values|


---
##### M:GSoft.Dynamite.Configuration.PropertyBagHelper.GetWebValue(Microsoft.SharePoint.SPWeb,System.String)

 Method to Get a value in the Web scoped property bag 

|Name | Description |
|-----|------|
|web: |The web to get the value from|
|Name | Description |
|-----|------|
|key: |The key|
Returns: A serialized version of the object stored or null if no key found



---
##### M:GSoft.Dynamite.Configuration.PropertyBagHelper.GetSiteValue(Microsoft.SharePoint.SPSite,System.String)

 Method to Get a value in the Site scoped property bag 

|Name | Description |
|-----|------|
|site: |The Site to get the value from|
|Name | Description |
|-----|------|
|key: |The key|
Returns: A serialized version of the object stored or null if no key found



---
##### M:GSoft.Dynamite.Configuration.PropertyBagHelper.GetWebApplicationValue(Microsoft.SharePoint.Administration.SPWebApplication,System.String)

 Method to get the Web Application value for the key 

|Name | Description |
|-----|------|
|webApplication: |The WebApplication|
|Name | Description |
|-----|------|
|key: |The Key|
Returns: A serialized version of the value or null if not found



---
##### M:GSoft.Dynamite.Configuration.PropertyBagHelper.SetWebApplicationValue(System.Uri,System.Collections.Generic.IList{GSoft.Dynamite.Configuration.PropertyBagValue})

 Method to set a web application value 

|Name | Description |
|-----|------|
|webApplicationUrl: |The url of the Web Application|
|Name | Description |
|-----|------|
|propertyBagValues: |The property bag values to insert|


---
# T:GSoft.Dynamite.Configuration.PropertyBagValue

 A property bag value 



---
##### P:GSoft.Dynamite.Configuration.PropertyBagValue.Key

 Gets or sets the key. 

 The key. 



---
##### P:GSoft.Dynamite.Configuration.PropertyBagValue.Value

 Gets or sets the value. 

 The value. 



---
##### P:GSoft.Dynamite.Configuration.PropertyBagValue.Overwrite

 Gets or sets a value indicating whether [overwrite]. 

`true` if [overwrite]; otherwise, `false`. 



---
##### P:GSoft.Dynamite.Configuration.PropertyBagValue.Indexed

 Gets or sets a value indicating whether [indexed]. 

`true` if [indexed]; otherwise, `false`. 



---
# T:GSoft.Dynamite.Catalogs.CatalogInfo

 Definition for a catalog 



---
# T:GSoft.Dynamite.Lists.ListInfo

 Definition for a list 



---
##### M:GSoft.Dynamite.Lists.ListInfo.#ctor

 Default constructor for serialization purposes 



---
##### M:GSoft.Dynamite.Lists.ListInfo.#ctor(System.Uri,System.String,System.String)

 Initializes a new ListInfo 

|Name | Description |
|-----|------|
|webRelativeUrl: |The web-relative URL of the list|
|Name | Description |
|-----|------|
|displayNameResourceKey: |Display name resource key|
|Name | Description |
|-----|------|
|descriptionResourceKey: |Description resource key|


---
##### M:GSoft.Dynamite.Lists.ListInfo.#ctor(System.String,System.String,System.String)

 Initializes a new ListInfo 

|Name | Description |
|-----|------|
|webRelativeUrl: |The web-relative URL of the list|
|Name | Description |
|-----|------|
|displayNameResourceKey: |Display name resource key|
|Name | Description |
|-----|------|
|descriptionResourceKey: |Description resource key|


---
##### P:GSoft.Dynamite.Lists.ListInfo.WebRelativeUrl

 Gets or sets the root folder URL. 

 The root folder URL. 



---
##### P:GSoft.Dynamite.Lists.ListInfo.ListTemplateInfo

 Gets or sets the list template information (List Template ID and its Feature ID) 

 The list template information. 



---
##### P:GSoft.Dynamite.Lists.ListInfo.Overwrite

 Gets or sets a value indicating whether [overwrite]. 

`true` if [overwrite]; otherwise, `false`. 



---
##### P:GSoft.Dynamite.Lists.ListInfo.RemoveDefaultContentType

 Gets or sets a value indicating whether [remove default content type]. 

`true` if [remove default content type]; otherwise, `false`. 



---
##### P:GSoft.Dynamite.Lists.ListInfo.HasDraftVisibilityType

 Gets or sets a value indicating whether [has draft visibility type]. 

`true` if [has draft visibility type]; otherwise, `false`. 



---
##### P:GSoft.Dynamite.Lists.ListInfo.DraftVisibilityType

 Gets or sets the type of the draft visibility. 

 The type of the draft visibility. 



---
##### P:GSoft.Dynamite.Lists.ListInfo.EnableRatings

 Gets or sets a value indicating whether [enable ratings]. 

`true` if [enable ratings]; otherwise, `false`. 



---
##### P:GSoft.Dynamite.Lists.ListInfo.RatingType

 Gets or sets the type of the rating. 

 The type of the rating. 



---
##### P:GSoft.Dynamite.Lists.ListInfo.WriteSecurity

 Gets or sets the write security. 1 — All users can modify all items. 2 — Users can modify only items that they create. 4 — Users cannot modify any list item. 

 The write security. 



---
##### P:GSoft.Dynamite.Lists.ListInfo.ContentTypes

 Content types definitions. If content types are specified, content type management should be turned on in your list. If not content types are specified, the collection of FieldDefinitions should be used to add fields to your list. 



---
##### P:GSoft.Dynamite.Lists.ListInfo.AddToQuickLaunch

 Add the list to quick launch 



---
##### P:GSoft.Dynamite.Lists.ListInfo.EnableAttachements

 Enable attachments on the list 



---
##### P:GSoft.Dynamite.Lists.ListInfo.DefaultViewFields

 The default view fields for the list 



---
##### P:GSoft.Dynamite.Lists.ListInfo.FieldDefinitions

 List field definitions. Use to override site column definitions that come from ContentTypeInfo. If no ContentTypes are specified, these definitions should be used to add columns directly on your custom list. 



---
##### P:GSoft.Dynamite.Lists.ListInfo.PropertyBagKeyForListId

 Name of the key for the property that stores the list ID (GUID) once the list is created. If this property is empty, then the 'ensure' method will not store any value in the property bag. If this property is filled in, the 'ensure' method will write the list ID in a property with the related key in the web property bag 



---
##### M:GSoft.Dynamite.Catalogs.CatalogInfo.#ctor

 Default constructor for serialization purposes 



---
##### M:GSoft.Dynamite.Catalogs.CatalogInfo.#ctor(System.Uri,System.String,System.String)

 Initializes a new CatalogInfo 

|Name | Description |
|-----|------|
|webRelativeUrl: |The web-relative URL of the list|
|Name | Description |
|-----|------|
|displayNameResourceKey: |Display name resource key|
|Name | Description |
|-----|------|
|descriptionResourceKey: |Description resource key|


---
##### M:GSoft.Dynamite.Catalogs.CatalogInfo.#ctor(System.String,System.String,System.String)

 Initializes a new CatalogInfo 

|Name | Description |
|-----|------|
|webRelativeUrl: |The web-relative URL of the list|
|Name | Description |
|-----|------|
|displayNameResourceKey: |Display name resource key|
|Name | Description |
|-----|------|
|descriptionResourceKey: |Description resource key|


---
##### P:GSoft.Dynamite.Catalogs.CatalogInfo.TaxonomyFieldMap

 Taxonomy field used for navigation 



---
##### P:GSoft.Dynamite.Catalogs.CatalogInfo.ManagedProperties

 Managed properties exposed through the catalog 



---
##### P:GSoft.Dynamite.Catalogs.CatalogInfo.IsAnonymous

 Specifies if the catalog must be anonymous 



---
# T:GSoft.Dynamite.Folders.FolderInfo

 Definition of a folder in a library 



---
##### M:GSoft.Dynamite.Folders.FolderInfo.#ctor

 Default constructor for serialization purposes 



---
##### M:GSoft.Dynamite.Folders.FolderInfo.#ctor(System.String)

 Initializes a new [[|T:GSoft.Dynamite.Folders.FolderInfo]] instance 

|Name | Description |
|-----|------|
|name: |Folder name (path relative to parent)|


---
##### P:GSoft.Dynamite.Folders.FolderInfo.Name

 Name of the folder (i.e. its path relative to its parent folder) 



---
##### P:GSoft.Dynamite.Folders.FolderInfo.Pages

 Pages in the folder (only supported if folder is ensured within a publishing Pages library) 



---
##### P:GSoft.Dynamite.Folders.FolderInfo.Subfolders

 Sub folders 



---
##### P:GSoft.Dynamite.Folders.FolderInfo.FieldDefaultValues

 Represents the folder's field metadata defaults (per-folder column default values). 



---
##### P:GSoft.Dynamite.Folders.FolderInfo.UniqueContentTypeOrder

 Determines the list of content types that will be suggested in the folder's "Add Item" dropdown menu (in the SharePoint ribbon). 



---
##### P:GSoft.Dynamite.Folders.FolderInfo.WelcomePage

 The Welcome Page of the folder (for automatic redirection when the visitors hit the folder's URL). When left unspecified, if a page default.aspx exists in the folder, then that default page will be used as redirection destination. 



---
##### P:GSoft.Dynamite.Folders.FolderInfo.Locale

 The specific web culture for which this folder hierarchy was prepared. If null, the folder hierarchy should be ensured regardless of the web locale. 



---
# T:GSoft.Dynamite.Fields.Types.ImageFieldInfo

 Definition of a ImageFieldInfo info 



---
##### M:GSoft.Dynamite.Fields.Types.ImageFieldInfo.#ctor(System.String,System.Guid,System.String,System.String,System.String)

 Initializes a new HtmlFieldInfo 

|Name | Description |
|-----|------|
|internalName: |The internal name of the field|
|Name | Description |
|-----|------|
|id: |The field identifier|
|Name | Description |
|-----|------|
|displayNameResourceKey: |Display name resource key|
|Name | Description |
|-----|------|
|descriptionResourceKey: |Description resource key|
|Name | Description |
|-----|------|
|groupResourceKey: |Content group resource key|


---
##### M:GSoft.Dynamite.Fields.Types.ImageFieldInfo.#ctor(System.Xml.Linq.XElement)

 Creates a new FieldInfo object from an existing field schema XML 

|Name | Description |
|-----|------|
|fieldSchemaXml: |Field's XML definition|


---
##### M:GSoft.Dynamite.Fields.Types.ImageFieldInfo.Schema(System.Xml.Linq.XElement)

 Extends a basic XML schema with the field type's extra attributes 

|Name | Description |
|-----|------|
|baseFieldSchema: | The basic field schema XML (Id, InternalName, DisplayName, etc.) on top of which we want to add field type-specific attributes |
Returns: The full field XML schema



---
# T:GSoft.Dynamite.Fields.Types.HtmlFieldInfo

 Definition of a HtmlFieldInfo info. Represents a Publishing HTML field definition. 



---
##### M:GSoft.Dynamite.Fields.Types.HtmlFieldInfo.#ctor(System.String,System.Guid,System.String,System.String,System.String)

 Initializes a new HtmlFieldInfo 

|Name | Description |
|-----|------|
|internalName: |The internal name of the field|
|Name | Description |
|-----|------|
|id: |The field identifier|
|Name | Description |
|-----|------|
|displayNameResourceKey: |Display name resource key|
|Name | Description |
|-----|------|
|descriptionResourceKey: |Description resource key|
|Name | Description |
|-----|------|
|groupResourceKey: |Content group resource key|


---
##### M:GSoft.Dynamite.Fields.Types.HtmlFieldInfo.#ctor(System.Xml.Linq.XElement)

 Creates a new FieldInfo object from an existing field schema XML 

|Name | Description |
|-----|------|
|fieldSchemaXml: |Field's XML definition|


---
##### M:GSoft.Dynamite.Fields.Types.HtmlFieldInfo.Schema(System.Xml.Linq.XElement)

 Extends a basic XML schema with the field type's extra attributes 

|Name | Description |
|-----|------|
|baseFieldSchema: | The basic field schema XML (Id, InternalName, DisplayName, etc.) on top of which we want to add field type-specific attributes (RichText=TRUE and RichTextMode=ThemeHtml, as should be the default for HTML type fields) |
Returns: The full field XML schema



---
# T:GSoft.Dynamite.Fields.Types.LookupMultiFieldInfo

 Definition of a LookupMultiFieldInfo 



---
##### M:GSoft.Dynamite.Fields.Types.LookupMultiFieldInfo.#ctor(System.String,System.Guid,System.String,System.String,System.String)

 Initializes a new LookupMultiFieldInfo 

|Name | Description |
|-----|------|
|internalName: |The internal name of the field|
|Name | Description |
|-----|------|
|id: |The field identifier|
|Name | Description |
|-----|------|
|displayNameResourceKey: |Display name resource key|
|Name | Description |
|-----|------|
|descriptionResourceKey: |Description resource key|
|Name | Description |
|-----|------|
|groupResourceKey: |Content group resource key|


---
##### M:GSoft.Dynamite.Fields.Types.LookupMultiFieldInfo.#ctor(System.Xml.Linq.XElement)

 Creates a new FieldInfo object from an existing field schema XML 

|Name | Description |
|-----|------|
|fieldSchemaXml: |Field's XML definition|


---
##### M:GSoft.Dynamite.Fields.Types.LookupMultiFieldInfo.Schema(System.Xml.Linq.XElement)

 Extends a basic XML schema with the field type's extra attributes 

|Name | Description |
|-----|------|
|baseFieldSchema: | The basic field schema XML (Id, InternalName, DisplayName, etc.) on top of which we want to add field type-specific attributes |
Returns: The full field XML schema



---
##### P:GSoft.Dynamite.Fields.Types.LookupMultiFieldInfo.ShowField

 The internal name of the field of which we want to see the value in the lookup 



---
##### P:GSoft.Dynamite.Fields.Types.LookupMultiFieldInfo.ListId

 The looked-up list identifier 



---
# T:GSoft.Dynamite.Fields.Types.LookupFieldInfo

 Definition of a LookupFieldInfo 



---
##### M:GSoft.Dynamite.Fields.Types.LookupFieldInfo.#ctor(System.String,System.Guid,System.String,System.String,System.String)

 Initializes a new LookupFieldInfo 

|Name | Description |
|-----|------|
|internalName: |The internal name of the field|
|Name | Description |
|-----|------|
|id: |The field identifier|
|Name | Description |
|-----|------|
|displayNameResourceKey: |Display name resource key|
|Name | Description |
|-----|------|
|descriptionResourceKey: |Description resource key|
|Name | Description |
|-----|------|
|groupResourceKey: |Content group resource key|


---
##### M:GSoft.Dynamite.Fields.Types.LookupFieldInfo.#ctor(System.Xml.Linq.XElement)

 Creates a new FieldInfo object from an existing field schema XML 

|Name | Description |
|-----|------|
|fieldSchemaXml: |Field's XML definition|


---
##### M:GSoft.Dynamite.Fields.Types.LookupFieldInfo.Schema(System.Xml.Linq.XElement)

 Extends a basic XML schema with the field type's extra attributes 

|Name | Description |
|-----|------|
|baseFieldSchema: | The basic field schema XML (Id, InternalName, DisplayName, etc.) on top of which we want to add field type-specific attributes |
Returns: The full field XML schema



---
##### P:GSoft.Dynamite.Fields.Types.LookupFieldInfo.ShowField

 The internal name of the field of which we want to see the value in the lookup 



---
##### P:GSoft.Dynamite.Fields.Types.LookupFieldInfo.ListId

 The looked-up list identifier 



---
# T:GSoft.Dynamite.Fields.Types.NumberFieldInfo

 Definition of a NumberFieldInfo info 



---
##### M:GSoft.Dynamite.Fields.Types.NumberFieldInfo.#ctor(System.String,System.Guid,System.String,System.String,System.String)

 Initializes a new NumberFieldInfo 

|Name | Description |
|-----|------|
|internalName: |The internal name of the field|
|Name | Description |
|-----|------|
|id: |The field identifier|
|Name | Description |
|-----|------|
|displayNameResourceKey: |Display name resource key|
|Name | Description |
|-----|------|
|descriptionResourceKey: |Description resource key|
|Name | Description |
|-----|------|
|groupResourceKey: |Content group resource key|


---
##### M:GSoft.Dynamite.Fields.Types.NumberFieldInfo.#ctor(System.Xml.Linq.XElement)

 Creates a new FieldInfo object from an existing field schema XML 

|Name | Description |
|-----|------|
|fieldSchemaXml: |Field's XML definition|


---
##### M:GSoft.Dynamite.Fields.Types.NumberFieldInfo.Schema(System.Xml.Linq.XElement)

 Extends a basic XML schema with the field type's extra attributes 

|Name | Description |
|-----|------|
|baseFieldSchema: | The basic field schema XML (Id, InternalName, DisplayName, etc.) on top of which we want to add field type-specific attributes |
Returns: The full field XML schema



---
##### P:GSoft.Dynamite.Fields.Types.NumberFieldInfo.Decimals

 Number of decimal places shown 



---
##### P:GSoft.Dynamite.Fields.Types.NumberFieldInfo.IsPercentage

 Percent display toggle 



---
##### P:GSoft.Dynamite.Fields.Types.NumberFieldInfo.Min

 Minimum value allowed 



---
##### P:GSoft.Dynamite.Fields.Types.NumberFieldInfo.Max

 Maximum value allowed 



---
# T:GSoft.Dynamite.Fields.Types.UserMultiFieldInfo

 Definition of a UserMultiField info 



---
##### M:GSoft.Dynamite.Fields.Types.UserMultiFieldInfo.#ctor(System.String,System.Guid,System.String,System.String,System.String)

 Initializes a new UserMultiFieldFieldInfo 

|Name | Description |
|-----|------|
|internalName: |The internal name of the field|
|Name | Description |
|-----|------|
|id: |The field identifier|
|Name | Description |
|-----|------|
|displayNameResourceKey: |Display name resource key|
|Name | Description |
|-----|------|
|descriptionResourceKey: |Description resource key|
|Name | Description |
|-----|------|
|groupResourceKey: |Content group resource key|


---
##### M:GSoft.Dynamite.Fields.Types.UserMultiFieldInfo.#ctor(System.Xml.Linq.XElement)

 Creates a new FieldInfo object from an existing field schema XML 

|Name | Description |
|-----|------|
|fieldSchemaXml: |Field's XML definition|


---
##### M:GSoft.Dynamite.Fields.Types.UserMultiFieldInfo.Schema(System.Xml.Linq.XElement)

 Extends a basic XML schema with the field type's extra attributes 

|Name | Description |
|-----|------|
|baseFieldSchema: | The basic field schema XML (Id, InternalName, DisplayName, etc.) on top of which we want to add field type-specific attributes |
Returns: The full field XML schema



---
##### P:GSoft.Dynamite.Fields.Types.UserMultiFieldInfo.ShowField

 User profile property that will be shown 



---
##### P:GSoft.Dynamite.Fields.Types.UserMultiFieldInfo.UserSelectionMode

 Selection mode can be PeopleOnly or PeopleAndGroups 



---
##### P:GSoft.Dynamite.Fields.Types.UserMultiFieldInfo.UserSelectionScope

 The id of the group from which we want people to select people 



---
# T:GSoft.Dynamite.Fields.Types.UserFieldInfo

 Definition of a UserField info 



---
##### M:GSoft.Dynamite.Fields.Types.UserFieldInfo.#ctor(System.String,System.Guid,System.String,System.String,System.String)

 Initializes a new UserFieldInfo 

|Name | Description |
|-----|------|
|internalName: |The internal name of the field|
|Name | Description |
|-----|------|
|id: |The field identifier|
|Name | Description |
|-----|------|
|displayNameResourceKey: |Display name resource key|
|Name | Description |
|-----|------|
|descriptionResourceKey: |Description resource key|
|Name | Description |
|-----|------|
|groupResourceKey: |Content group resource key|


---
##### M:GSoft.Dynamite.Fields.Types.UserFieldInfo.#ctor(System.Xml.Linq.XElement)

 Creates a new FieldInfo object from an existing field schema XML 

|Name | Description |
|-----|------|
|fieldSchemaXml: |Field's XML definition|


---
##### M:GSoft.Dynamite.Fields.Types.UserFieldInfo.Schema(System.Xml.Linq.XElement)

 Extends a basic XML schema with the field type's extra attributes 

|Name | Description |
|-----|------|
|baseFieldSchema: | The basic field schema XML (Id, InternalName, DisplayName, etc.) on top of which we want to add field type-specific attributes |
Returns: The full field XML schema



---
##### P:GSoft.Dynamite.Fields.Types.UserFieldInfo.ShowField

 User profile property that will be shown 



---
##### P:GSoft.Dynamite.Fields.Types.UserFieldInfo.UserSelectionMode

 Selection mode can be PeopleOnly or PeopleAndGroups 



---
##### P:GSoft.Dynamite.Fields.Types.UserFieldInfo.UserSelectionScope

 The id of the group from which we want people to select people 



---
# T:GSoft.Dynamite.Fields.Types.UrlFieldInfo

 Definition of a UrlField info 



---
##### M:GSoft.Dynamite.Fields.Types.UrlFieldInfo.#ctor(System.String,System.Guid,System.String,System.String,System.String)

 Initializes a new UrlFieldFieldInfo 

|Name | Description |
|-----|------|
|internalName: |The internal name of the field|
|Name | Description |
|-----|------|
|id: |The field identifier|
|Name | Description |
|-----|------|
|displayNameResourceKey: |Display name resource key|
|Name | Description |
|-----|------|
|descriptionResourceKey: |Description resource key|
|Name | Description |
|-----|------|
|groupResourceKey: |Content group resource key|


---
##### M:GSoft.Dynamite.Fields.Types.UrlFieldInfo.#ctor(System.Xml.Linq.XElement)

 Creates a new FieldInfo object from an existing field schema XML 

|Name | Description |
|-----|------|
|fieldSchemaXml: |Field's XML definition|


---
##### M:GSoft.Dynamite.Fields.Types.UrlFieldInfo.Schema(System.Xml.Linq.XElement)

 Extends a basic XML schema with the field type's extra attributes 

|Name | Description |
|-----|------|
|baseFieldSchema: | The basic field schema XML (Id, InternalName, DisplayName, etc.) on top of which we want to add field type-specific attributes |
Returns: The full field XML schema



---
##### P:GSoft.Dynamite.Fields.Types.UrlFieldInfo.Format

 Format can be Hyperlink or Image 



---
# T:GSoft.Dynamite.Fields.Types.MinimalFieldInfo`1

 Field Info type mostly used to document SharePoint OOTB (built-in) field definitions 

# T

The field type's associated value type

---


---
##### M:GSoft.Dynamite.Fields.Types.MinimalFieldInfo`1.#ctor(System.String,System.Guid)

 TODO: document proper field types and get rid of this 

|Name | Description |
|-----|------|
|internalName: |Internal name of the site column|
|Name | Description |
|-----|------|
|id: |Unique ID of the column|


---
##### M:GSoft.Dynamite.Fields.Types.MinimalFieldInfo`1.Schema(System.Xml.Linq.XElement)

 Extends a basic XML schema with the field type's extra attributes 

|Name | Description |
|-----|------|
|baseFieldSchema: | The basic field schema XML (Id, InternalName, DisplayName, etc.) on top of which we want to add field type-specific attributes |
Returns: The full field XML schema



---
# T:GSoft.Dynamite.Search.ManagedPropertyInfo

 Definition for a managed property 



---
##### M:GSoft.Dynamite.Search.ManagedPropertyInfo.#ctor

 Default constructor for serialization purposes 



---
##### M:GSoft.Dynamite.Search.ManagedPropertyInfo.#ctor(System.String,Microsoft.Office.Server.Search.Administration.ManagedDataType)

 Initializes a new ManagedPropertyInfo 

|Name | Description |
|-----|------|
|name: |The name of the managed property|
|Name | Description |
|-----|------|
|type: |The type of the managed property|


---
##### M:GSoft.Dynamite.Search.ManagedPropertyInfo.#ctor(System.String)

 Default constructor 

|Name | Description |
|-----|------|
|name: |Name of the managed property|


---
##### P:GSoft.Dynamite.Search.ManagedPropertyInfo.Name

 Name of the managed property 



---
##### P:GSoft.Dynamite.Search.ManagedPropertyInfo.Context

 Gets or sets the context group this managed property should be ranked in. 



---
##### P:GSoft.Dynamite.Search.ManagedPropertyInfo.Queryable

 Gets or sets whether this managed property can be queried with a scoped query. 



---
##### P:GSoft.Dynamite.Search.ManagedPropertyInfo.Searchable

 Gets or sets whether this managed property should end up in the full text index. 



---
##### P:GSoft.Dynamite.Search.ManagedPropertyInfo.Retrievable

 Gets or sets a Boolean value indicating whether a managed property value is retrievable. 



---
##### P:GSoft.Dynamite.Search.ManagedPropertyInfo.Sortable

 Gets or sets whether this managed property can be sorted. 



---
##### P:GSoft.Dynamite.Search.ManagedPropertyInfo.SortableType

 Gets or sets the type of sort info created for this managed property. 



---
##### P:GSoft.Dynamite.Search.ManagedPropertyInfo.Refinable

 Gets or sets whether this managed property has refiners enabled. 



---
##### P:GSoft.Dynamite.Search.ManagedPropertyInfo.DataType

 Gets the data type of a managed property. 



---
##### P:GSoft.Dynamite.Search.ManagedPropertyInfo.CrawledProperties

 Mapped crawled properties names 



---
##### P:GSoft.Dynamite.Search.ManagedPropertyInfo.RespectPriority

 Gets whether this managed property will only be mapped from the single crawled property with the lowest mapping order, or from all mapped crawled properties. 



---
##### P:GSoft.Dynamite.Search.ManagedPropertyInfo.HasMultipleValues

 Gets a Boolean value indicating whether a managed property contains multiple values. 



---
##### P:GSoft.Dynamite.Search.ManagedPropertyInfo.FullTextIndex

 Gets or sets the name of the full-text index catalog this managed property is indexed in. 



---
##### P:GSoft.Dynamite.Search.ManagedPropertyInfo.SafeForAnonymous

 Gets or sets whether this managed property should be returned for queries executed by anonymous users. 



---
##### P:GSoft.Dynamite.Search.ManagedPropertyInfo.OverwriteIfAlreadyExists

 Gets or sets the upgrade behavior of this managed property definition. If true, any existing managed property will be deleted, then re-created when re-ensured through ISearchHelper.EnsureManagedProperty. 



---
# T:GSoft.Dynamite.Pages.PageInfo

 Definition of a publishing page 



---
##### M:GSoft.Dynamite.Pages.PageInfo.#ctor

 Default PageInfo constructor for serialization purposes 



---
##### M:GSoft.Dynamite.Pages.PageInfo.#ctor(System.String,GSoft.Dynamite.Pages.PageLayoutInfo)

 Creates a new [[|T:GSoft.Dynamite.Pages.PageInfo]]

|Name | Description |
|-----|------|
|fileName: | Name of the file for the page without the ".aspx" extension. |
|Name | Description |
|-----|------|
|pageLayout: | Page layout metadata for the page instance. This will also determine the page's content type (through the page layout's AssociatedContentTypeId) |


---
##### P:GSoft.Dynamite.Pages.PageInfo.FileName

 Name of the file for the page without the ".aspx" extension. 



---
##### P:GSoft.Dynamite.Pages.PageInfo.Title

 Title of the page 



---
##### P:GSoft.Dynamite.Pages.PageInfo.PageLayout

 The page layout of the page (also determines the page's content type, through the PageLayout's AssociatedContentTypeId. 



---
##### P:GSoft.Dynamite.Pages.PageInfo.WebParts

 WebParts by zone 



---
##### P:GSoft.Dynamite.Pages.PageInfo.SiteTokenizedTermDrivenPageUrl

 Get the site relative url to use in term driven page setting 



---
##### P:GSoft.Dynamite.Pages.PageInfo.LibraryRelativePageUrl

 Get the site relative url to use in term driven page setting 



---
##### P:GSoft.Dynamite.Pages.PageInfo.IsPublished

 Are we publishing this page or not ? 



---
##### P:GSoft.Dynamite.Pages.PageInfo.FieldValues

 The values to be assigned to the page when its created. 



---
# T:GSoft.Dynamite.Pages.PageLayoutInfo

 Definition of a page layout info 



---
##### M:GSoft.Dynamite.Pages.PageLayoutInfo.#ctor

 Initializes a new [[|T:GSoft.Dynamite.Pages.PageLayoutInfo]] instance 



---
##### M:GSoft.Dynamite.Pages.PageLayoutInfo.#ctor(System.String,System.String)

 Initializes a new [[|T:GSoft.Dynamite.Pages.PageLayoutInfo]] instance 

|Name | Description |
|-----|------|
|name: |Page layout file name (including the .aspx)|
|Name | Description |
|-----|------|
|associatedContentTypeId: |Associated page content type ID|


---
##### M:GSoft.Dynamite.Pages.PageLayoutInfo.#ctor(System.String,Microsoft.SharePoint.SPContentTypeId)

 Initializes a new [[|T:GSoft.Dynamite.Pages.PageLayoutInfo]] instance 

|Name | Description |
|-----|------|
|name: |Page layout file name (including the .aspx)|
|Name | Description |
|-----|------|
|associatedContentTypeId: |Associated page content type ID|


---
##### P:GSoft.Dynamite.Pages.PageLayoutInfo.Name

 Name of the Page Layout (including the .aspx) 



---
##### P:GSoft.Dynamite.Pages.PageLayoutInfo.ZoneNames

 Names of the zones in the page layout 



---
##### P:GSoft.Dynamite.Pages.PageLayoutInfo.AssociatedContentTypeId

 The associated content type id 



---
##### P:GSoft.Dynamite.Pages.PageLayoutInfo.AssociatedContentTypeIdAsString

 String representation of the content type ID, convenient for serialization/deserialization. 



---
# T:GSoft.Dynamite.Search.ResultSourceInfo

 Definition of a search result source 



---
##### M:GSoft.Dynamite.Search.ResultSourceInfo.#ctor

 Default constructor 



---
##### P:GSoft.Dynamite.Search.ResultSourceInfo.Name

 Name of the result source 



---
##### P:GSoft.Dynamite.Search.ResultSourceInfo.Level

 Level of the result source 



---
##### P:GSoft.Dynamite.Search.ResultSourceInfo.SortSettings

 The sorting setting by field. The Key corresponds the field name. 



---
##### P:GSoft.Dynamite.Search.ResultSourceInfo.UpdateMode

 Set the update behavior for the result source 



---
##### P:GSoft.Dynamite.Search.ResultSourceInfo.Query

 The KQL Query 



---
##### P:GSoft.Dynamite.Search.ResultSourceInfo.IsDefaultResultSourceForOwner

 Whether this result source should be flagged as default result source when registered on a particular owner (site or search service app). 



---
##### P:GSoft.Dynamite.Search.ResultSourceInfo.SearchProvider

 The Search Provider 



---
# T:GSoft.Dynamite.Fields.Types.DateTimeFieldInfo

 Definition of a DateTime info 



---
##### M:GSoft.Dynamite.Fields.Types.DateTimeFieldInfo.#ctor(System.String,System.Guid,System.String,System.String,System.String)

 Initializes a new DateTimeFieldInfo 

|Name | Description |
|-----|------|
|internalName: |The internal name of the field|
|Name | Description |
|-----|------|
|id: |The field identifier|
|Name | Description |
|-----|------|
|displayNameResourceKey: |Display name resource key|
|Name | Description |
|-----|------|
|descriptionResourceKey: |Description resource key|
|Name | Description |
|-----|------|
|groupResourceKey: |Content group resource key|


---
##### M:GSoft.Dynamite.Fields.Types.DateTimeFieldInfo.#ctor(System.Xml.Linq.XElement)

 Creates a new FieldInfo object from an existing field schema XML 

|Name | Description |
|-----|------|
|fieldSchemaXml: |Field's XML definition|


---
##### M:GSoft.Dynamite.Fields.Types.DateTimeFieldInfo.Schema(System.Xml.Linq.XElement)

 Extends a basic XML schema with the field type's extra attributes 

|Name | Description |
|-----|------|
|baseFieldSchema: | The basic field schema XML (Id, InternalName, DisplayName, etc.) on top of which we want to add field type-specific attributes |
Returns: The full field XML schema



---
##### P:GSoft.Dynamite.Fields.Types.DateTimeFieldInfo.Format

 Format can be DateTime or DateOnly 



---
##### P:GSoft.Dynamite.Fields.Types.DateTimeFieldInfo.HasFriendlyRelativeDisplay

 Toggle to show a friendly relative-time string instead of timestamp 



---
# T:GSoft.Dynamite.Fields.Types.TaxonomyMultiFieldInfo

 Definition for a TaxonomyMulti field 



---
##### M:GSoft.Dynamite.Fields.Types.TaxonomyMultiFieldInfo.#ctor(System.String,System.Guid,System.String,System.String,System.String)

 Initializes a new FieldInfo 

|Name | Description |
|-----|------|
|internalName: |The internal name of the field|
|Name | Description |
|-----|------|
|id: |The field identifier|
|Name | Description |
|-----|------|
|displayNameResourceKey: |Display name resource key|
|Name | Description |
|-----|------|
|descriptionResourceKey: |Description resource key|
|Name | Description |
|-----|------|
|groupResourceKey: |Content group resource key|


---
##### M:GSoft.Dynamite.Fields.Types.TaxonomyMultiFieldInfo.Schema(System.Xml.Linq.XElement)

 Extends a basic XML schema with the field type's extra attributes 

|Name | Description |
|-----|------|
|baseFieldSchema: | The basic field schema XML (Id, InternalName, DisplayName, etc.) on top of which we want to add field type-specific attributes |
Returns: The full field XML schema



---
##### P:GSoft.Dynamite.Fields.Types.TaxonomyMultiFieldInfo.IsPathRendered

 If true, the full parent-to-children path to the term will be rendered in the UI whenever a term is associated to this field 



---
##### P:GSoft.Dynamite.Fields.Types.TaxonomyMultiFieldInfo.CreateValuesInEditForm

 If the associated TermSet is open and this value is true, then contributors will be able to "fill-in" taxonomy value 



---
##### P:GSoft.Dynamite.Fields.Types.TaxonomyMultiFieldInfo.TermStoreMapping

 Determines to which term set (and, optionally, which sub-term) the taxonomy column will be mapped, limiting the user's choices in the Edit Form's taxonomy picker. 



---
# T:GSoft.Dynamite.Fields.Types.TaxonomyFieldInfo

 Definition for a Taxonomy field 



---
##### M:GSoft.Dynamite.Fields.Types.TaxonomyFieldInfo.#ctor(System.String,System.Guid,System.String,System.String,System.String)

 Initializes a new FieldInfo 

|Name | Description |
|-----|------|
|internalName: |The internal name of the field|
|Name | Description |
|-----|------|
|id: |The field identifier|
|Name | Description |
|-----|------|
|displayNameResourceKey: |Display name resource key|
|Name | Description |
|-----|------|
|descriptionResourceKey: |Description resource key|
|Name | Description |
|-----|------|
|groupResourceKey: |Content group resource key|


---
##### M:GSoft.Dynamite.Fields.Types.TaxonomyFieldInfo.Schema(System.Xml.Linq.XElement)

 Extends a basic XML schema with the field type's extra attributes 

|Name | Description |
|-----|------|
|baseFieldSchema: | The basic field schema XML (Id, InternalName, DisplayName, etc.) on top of which we want to add field type-specific attributes |
Returns: The full field XML schema



---
##### M:GSoft.Dynamite.Fields.Types.TaxonomyFieldInfo.TaxonomyFieldCustomizationSchema(System.Guid,System.Boolean,System.Boolean)

 Helper method to format a taxonomy field XML schema 

|Name | Description |
|-----|------|
|associatedNoteFieldId: |Unique ID of the taxonomy field's associated note field|
|Name | Description |
|-----|------|
|isPathRendered: |Whether the full parent-to-child path to the term should be rendered in the SharePoint UI|
|Name | Description |
|-----|------|
|createValuesInEditForm: |Whether the field allow creating new values from the taxonomy picker|
Returns: The field schema XML



---
##### P:GSoft.Dynamite.Fields.Types.TaxonomyFieldInfo.IsPathRendered

 If true, the full parent-to-children path to the term will be rendered in the UI whenever a term is associated to this field 



---
##### P:GSoft.Dynamite.Fields.Types.TaxonomyFieldInfo.CreateValuesInEditForm

 If the associated TermSet is open and this value is true, then contributors will be able to "fill-in" taxonomy value 



---
##### P:GSoft.Dynamite.Fields.Types.TaxonomyFieldInfo.TermStoreMapping

 Determines to which term set (and, optionally, which sub-term) the taxonomy column will be mapped, limiting the user's choices in the Edit Form's taxonomy picker. 



---
# T:GSoft.Dynamite.Taxonomy.TermStoreInfo

 Encapsulates Taxonomy Term Store properties 



---
##### M:GSoft.Dynamite.Taxonomy.TermStoreInfo.#ctor

 Default constructor for TermStoreInfo for serialization purposes 



---
##### M:GSoft.Dynamite.Taxonomy.TermStoreInfo.#ctor(System.Guid,System.String)

 Constructor for TermStoreInfo 

|Name | Description |
|-----|------|
|id: |The term store's ID|
|Name | Description |
|-----|------|
|name: |The term store's name|


---
##### M:GSoft.Dynamite.Taxonomy.TermStoreInfo.#ctor(Microsoft.SharePoint.Taxonomy.TermStore)

 Convenience constructor to create TermStoreInfo objects from SharePoint TermStore instances 

|Name | Description |
|-----|------|
|sharePointTermStore: |The SharePoint taxonomy store|


---
##### P:GSoft.Dynamite.Taxonomy.TermStoreInfo.Id

 Id of the group 



---
##### P:GSoft.Dynamite.Taxonomy.TermStoreInfo.Name

 Name of the group 



---
# T:GSoft.Dynamite.Taxonomy.TermGroupInfo

 Encapsulates Taxonomy Term Group properties 



---
##### M:GSoft.Dynamite.Taxonomy.TermGroupInfo.#ctor

 Default constructor for TermGroupInfo for serialization purposes 



---
##### M:GSoft.Dynamite.Taxonomy.TermGroupInfo.#ctor(System.Guid,System.String)

 Constructor for TermGroupInfo belonging to default Farm term store 

|Name | Description |
|-----|------|
|id: |The term group id|
|Name | Description |
|-----|------|
|name: |The term group name|


---
##### M:GSoft.Dynamite.Taxonomy.TermGroupInfo.#ctor(System.Guid,System.String,GSoft.Dynamite.Taxonomy.TermStoreInfo)

 Constructor for TermGroupInfo belonging to specific term store 

|Name | Description |
|-----|------|
|id: |The term group's ID|
|Name | Description |
|-----|------|
|name: |The term group's name|
|Name | Description |
|-----|------|
|termStore: |The parent term store|


---
##### M:GSoft.Dynamite.Taxonomy.TermGroupInfo.#ctor(Microsoft.SharePoint.Taxonomy.Group)

 Convenience constructor to create TeermGroupInfo objects from SharePoint's taxonomy group instances 

|Name | Description |
|-----|------|
|sharePointTermGroup: |The SharePoint taxonomy group|


---
##### P:GSoft.Dynamite.Taxonomy.TermGroupInfo.Id

 Id of the group 



---
##### P:GSoft.Dynamite.Taxonomy.TermGroupInfo.Name

 Name of the group (non-localizable) 



---
##### P:GSoft.Dynamite.Taxonomy.TermGroupInfo.TermStore

 Parent term store definition. 



---
##### P:GSoft.Dynamite.Taxonomy.TermGroupInfo.IsSiteCollectionSpecificTermGroup

 True, if this is the Publishing automatic per-site-collection term group. False, if this is a farm-wide (typical) term group. 



---
# T:GSoft.Dynamite.Taxonomy.TermInfo

 Definition of a Taxonomy Term 



---
##### M:GSoft.Dynamite.Taxonomy.TermInfo.#ctor

 Default constructor for TermInfo for serialization purposes 



---
##### M:GSoft.Dynamite.Taxonomy.TermInfo.#ctor(System.Guid,System.String,GSoft.Dynamite.Taxonomy.TermSetInfo)

 Constructor for single language (CurrentUICulture) TermInfo belonging to specific term set 

|Name | Description |
|-----|------|
|id: |The term's ID|
|Name | Description |
|-----|------|
|label: |The term's default label|
|Name | Description |
|-----|------|
|termSet: |The parent term set|


---
##### M:GSoft.Dynamite.Taxonomy.TermInfo.#ctor(System.Guid,System.Collections.Generic.IDictionary{System.Globalization.CultureInfo,System.String},GSoft.Dynamite.Taxonomy.TermSetInfo)

 Constructor for fully translated TermInfo belonging to specific term set 

|Name | Description |
|-----|------|
|id: |The term's ID|
|Name | Description |
|-----|------|
|labels: |All default labels|
|Name | Description |
|-----|------|
|termSet: |The parent term set|


---
##### M:GSoft.Dynamite.Taxonomy.TermInfo.#ctor(Microsoft.SharePoint.Taxonomy.Term)

 Convenience constructor to create TermInfo objects out of SharePoint's Term instances 

|Name | Description |
|-----|------|
|sharePointTerm: |The SharePoint taxonomy term|


---
##### P:GSoft.Dynamite.Taxonomy.TermInfo.Id

 GUID of the term 



---
##### P:GSoft.Dynamite.Taxonomy.TermInfo.Label

 Default term label in the current MUI language 



---
##### P:GSoft.Dynamite.Taxonomy.TermInfo.Labels

 Default labels by language (LCID) for the Term 



---
##### P:GSoft.Dynamite.Taxonomy.TermInfo.TermSet

 Parent Term Set definition 



---
##### P:GSoft.Dynamite.Taxonomy.TermInfo.CustomSortPosition

 Gets or sets the custom sort position. 



---
# T:GSoft.Dynamite.Taxonomy.TermSetInfo

 Encapsulates taxonomy Term Set properties 



---
##### M:GSoft.Dynamite.Taxonomy.TermSetInfo.#ctor

 Default constructor for TermSetInfo for serialization purposes 



---
##### M:GSoft.Dynamite.Taxonomy.TermSetInfo.#ctor(System.Guid,System.String)

 Constructor for single language (CurrentUICulture) TermSetInfo belonging to default site collection term group 

|Name | Description |
|-----|------|
|id: |The term set's ID|
|Name | Description |
|-----|------|
|label: |The term set's default name|


---
##### M:GSoft.Dynamite.Taxonomy.TermSetInfo.#ctor(System.Guid,System.String,GSoft.Dynamite.Taxonomy.TermGroupInfo)

 Constructor for single language (CurrentUICulture) TermSetInfo belonging to specific farm-wide term group 

|Name | Description |
|-----|------|
|id: |The term set's ID|
|Name | Description |
|-----|------|
|label: |The term set's default name|
|Name | Description |
|-----|------|
|termGroup: |The parent term group|


---
##### M:GSoft.Dynamite.Taxonomy.TermSetInfo.#ctor(System.Guid,System.Collections.Generic.IDictionary{System.Globalization.CultureInfo,System.String})

 Constructor for fully translated TermSetInfo belonging to default site collection term group 

|Name | Description |
|-----|------|
|id: |The term set's ID|
|Name | Description |
|-----|------|
|labels: |The term set's default labels|


---
##### M:GSoft.Dynamite.Taxonomy.TermSetInfo.#ctor(System.Guid,System.Collections.Generic.IDictionary{System.Globalization.CultureInfo,System.String},GSoft.Dynamite.Taxonomy.TermGroupInfo)

 Constructor for fully translated TermSetInfo belonging to specific farm-wide term group 

|Name | Description |
|-----|------|
|id: |The term set's ID|
|Name | Description |
|-----|------|
|labels: |The term set's default labels|
|Name | Description |
|-----|------|
|termGroup: |The parent term group|


---
##### M:GSoft.Dynamite.Taxonomy.TermSetInfo.#ctor(Microsoft.SharePoint.Taxonomy.TermSet)

 Convenience constructor to create TermSetInfo instances from SharePoint term set objects 

|Name | Description |
|-----|------|
|sharePointTermSet: |The SharePoint taxonomy term set|


---
##### P:GSoft.Dynamite.Taxonomy.TermSetInfo.Id

 Id of the term set 



---
##### P:GSoft.Dynamite.Taxonomy.TermSetInfo.Label

 Term set label in the current MUI language 



---
##### P:GSoft.Dynamite.Taxonomy.TermSetInfo.Labels

 Labels by languages (LCID) for the Term Set 



---
##### P:GSoft.Dynamite.Taxonomy.TermSetInfo.Group

 Parent Term Group definition. If this value is null, assume default site collection term group and default farm term store. 



---
# T:GSoft.Dynamite.Fields.Types.NoteFieldInfo

 Definition of a NoteField info 



---
##### M:GSoft.Dynamite.Fields.Types.NoteFieldInfo.#ctor(System.String,System.Guid,System.String,System.String,System.String)

 Initializes a new NoteFieldInfo 

|Name | Description |
|-----|------|
|internalName: |The internal name of the field|
|Name | Description |
|-----|------|
|id: |The field identifier|
|Name | Description |
|-----|------|
|displayNameResourceKey: |Display name resource key|
|Name | Description |
|-----|------|
|descriptionResourceKey: |Description resource key|
|Name | Description |
|-----|------|
|groupResourceKey: |Content group resource key|


---
##### M:GSoft.Dynamite.Fields.Types.NoteFieldInfo.#ctor(System.Xml.Linq.XElement)

 Creates a new FieldInfo object from an existing field schema XML 

|Name | Description |
|-----|------|
|fieldSchemaXml: |Field's XML definition|


---
##### M:GSoft.Dynamite.Fields.Types.NoteFieldInfo.Schema(System.Xml.Linq.XElement)

 Extends a basic XML schema with the field type's extra attributes 

|Name | Description |
|-----|------|
|baseFieldSchema: | The basic field schema XML (Id, InternalName, DisplayName, etc.) on top of which we want to add field type-specific attributes |
Returns: The full field XML schema



---
##### P:GSoft.Dynamite.Fields.Types.NoteFieldInfo.NumLines

 Number of lines shown when editing 



---
##### P:GSoft.Dynamite.Fields.Types.NoteFieldInfo.HasRichText

 RichText toggle 



---
# T:GSoft.Dynamite.Fields.Types.TextFieldInfo

 Definition of a TextField info 



---
##### M:GSoft.Dynamite.Fields.Types.TextFieldInfo.#ctor(System.String,System.Guid,System.String,System.String,System.String)

 Initializes a new TextFieldInfo 

|Name | Description |
|-----|------|
|internalName: |The internal name of the field|
|Name | Description |
|-----|------|
|id: |The field identifier|
|Name | Description |
|-----|------|
|displayNameResourceKey: |Display name resource key|
|Name | Description |
|-----|------|
|descriptionResourceKey: |Description resource key|
|Name | Description |
|-----|------|
|groupResourceKey: |Content group resource key|


---
##### M:GSoft.Dynamite.Fields.Types.TextFieldInfo.#ctor(System.Xml.Linq.XElement)

 Creates a new FieldInfo object from an existing field schema XML 

|Name | Description |
|-----|------|
|fieldSchemaXml: |Field's XML definition|


---
##### M:GSoft.Dynamite.Fields.Types.TextFieldInfo.Schema(System.Xml.Linq.XElement)

 Extends a basic XML schema with the field type's extra attributes 

|Name | Description |
|-----|------|
|baseFieldSchema: | The basic field schema XML (Id, InternalName, DisplayName, etc.) on top of which we want to add field type-specific attributes |
Returns: The full field XML schema



---
##### P:GSoft.Dynamite.Fields.Types.TextFieldInfo.MaxLength

 Maximum number of characters in text field 



---
# T:GSoft.Dynamite.Sites.WebInfo

 Definition for a web 



---
##### M:GSoft.Dynamite.Sites.WebInfo.#ctor

 Default constructor for serialization purposes 



---
##### P:GSoft.Dynamite.Sites.WebInfo.Lists

 Lists of the web 



---
##### P:GSoft.Dynamite.Sites.WebInfo.Name

 The web's name 



---
##### P:GSoft.Dynamite.Sites.WebInfo.Path

 The relative-to-parent path to the web 



---
##### P:GSoft.Dynamite.Sites.WebInfo.Template

 The web template to be applied 



---
# T:GSoft.Dynamite.ValueTypes.TaxonomyValueCollection

 Multiple taxonomy values. 



---
##### M:GSoft.Dynamite.ValueTypes.TaxonomyValueCollection.#ctor

 Initializes a new instance of the [[|T:GSoft.Dynamite.ValueTypes.TaxonomyValueCollection]] class. 



---
##### M:GSoft.Dynamite.ValueTypes.TaxonomyValueCollection.#ctor(System.Collections.Generic.IList{GSoft.Dynamite.ValueTypes.TaxonomyValue})

 Initializes a new instance of the [[|T:GSoft.Dynamite.ValueTypes.TaxonomyValueCollection]] class. 

|Name | Description |
|-----|------|
|taxonomyValues: |The taxonomy value.|


---
##### M:GSoft.Dynamite.ValueTypes.TaxonomyValueCollection.#ctor(System.Collections.Generic.IList{Microsoft.SharePoint.Taxonomy.Term})

 Initializes a new instance of the [[|T:GSoft.Dynamite.ValueTypes.TaxonomyValueCollection]] class. 

|Name | Description |
|-----|------|
|termsCollection: |The taxonomy values.|


---
##### M:GSoft.Dynamite.ValueTypes.TaxonomyValueCollection.#ctor(Microsoft.SharePoint.Taxonomy.TaxonomyFieldValueCollection)

 Initializes a new instance of the [[|T:GSoft.Dynamite.ValueTypes.TaxonomyValueCollection]] class. 



>This constructor will not ensure that the labels respect the CurrentUICulture

|Name | Description |
|-----|------|
|taxonomyFieldValueCollection: |The taxonomy values.|


---
# T:GSoft.Dynamite.ValueTypes.MediaValue

 A rich media (publishing video) value entity. 



---
##### M:GSoft.Dynamite.ValueTypes.MediaValue.#ctor

 Initializes a new instance of the [[|T:GSoft.Dynamite.ValueTypes.MediaValue]] class. 



---
##### M:GSoft.Dynamite.ValueTypes.MediaValue.#ctor(Microsoft.SharePoint.Publishing.Fields.MediaFieldValue)

 Initializes a new instance of the [[|T:GSoft.Dynamite.ValueTypes.MediaValue]] class. 

|Name | Description |
|-----|------|
|fieldMediaValue: |The SharePoint field Media value.|


---
##### P:GSoft.Dynamite.ValueTypes.MediaValue.Title

 Gets or sets title of video/audio file 



---
##### P:GSoft.Dynamite.ValueTypes.MediaValue.Url

 Gets or sets the source URL of the video/audio file (MediaSource property). 



---
##### P:GSoft.Dynamite.ValueTypes.MediaValue.PreviewImageUrl

 Gets or sets the source URL video/audio preview image. 



---
##### P:GSoft.Dynamite.ValueTypes.MediaValue.DisplayMode

 Gets or sets the video/audio's display mode (Inline, Overlay or FullScreen) 



---
##### P:GSoft.Dynamite.ValueTypes.MediaValue.XamlTemplateUrl

 Gets or sets the XAML document URL that will determine the media player's skin 



---
##### P:GSoft.Dynamite.ValueTypes.MediaValue.InlineHeight

 CSS height of the media player which displayed in page 



---
##### P:GSoft.Dynamite.ValueTypes.MediaValue.InlineWidth

 CSS width of the media player which displayed in page 



---
##### P:GSoft.Dynamite.ValueTypes.MediaValue.IsAutoPlay

 Gets or sets whether the media should start playing as soon as the page loads 



---
##### P:GSoft.Dynamite.ValueTypes.MediaValue.IsLoop

 Gets or sets whether the video/audio should replay automatically 



---
# T:GSoft.Dynamite.WebParts.WebPartInfo

 Definition of a WebPart 



---
##### M:GSoft.Dynamite.WebParts.WebPartInfo.#ctor

 Default constructor for serialization purposes 



---
##### M:GSoft.Dynamite.WebParts.WebPartInfo.#ctor(System.String,System.Web.UI.WebControls.WebParts.WebPart)

 Initializes a new [[|T:GSoft.Dynamite.WebParts.WebPartInfo]] instance 

|Name | Description |
|-----|------|
|zoneName: |The name of zone in which the web part should be instantiated|
|Name | Description |
|-----|------|
|webPart: |The WebPart object that should be instantiated|


---
##### M:GSoft.Dynamite.WebParts.WebPartInfo.#ctor(System.String,System.Web.UI.WebControls.WebParts.WebPart,System.Int32)

 Initializes a new [[|T:GSoft.Dynamite.WebParts.WebPartInfo]] instance 

|Name | Description |
|-----|------|
|zoneName: |The name of zone in which the web part should be instantiated|
|Name | Description |
|-----|------|
|webPart: |The WebPart object that should be instantiated|
|Name | Description |
|-----|------|
|zoneIndex: |The index in which the web part will find itself in the zone.|


---
##### P:GSoft.Dynamite.WebParts.WebPartInfo.ZoneName

 Name of the WebPartZone to which to add the web part 



---
##### P:GSoft.Dynamite.WebParts.WebPartInfo.ZoneIndex

 The index in which the web part will find itself in the zone. 



---
##### P:GSoft.Dynamite.WebParts.WebPartInfo.WebPart

 The WebPart object that should be provisioned 



---
# T:GSoft.Dynamite.Utils.CatchallExceptionHandler

 Wrap your code with this handler to swallow and log all exceptions 



> This is meant as a presentation utility to prevent errors in Web Parts from making whole pages explode. Do not use this utility in internal or service-level code, because catching all exception types is usually considered a bad practice. 



---
# T:GSoft.Dynamite.Utils.ICatchallExceptionHandler

 Wrap your code with this handler to swallow and log all exceptions 



> This is meant as a presentation utility to prevent errors in Web Parts from making whole pages explode. Do not use this utility in internal or service-level code, because catching all exception types is usually considered a bad practice. 



---
##### M:GSoft.Dynamite.Utils.ICatchallExceptionHandler.Execute(Microsoft.SharePoint.SPWeb,System.Action)

 Calls the void-returning method and swallows (+ logs) all exceptions types 

|Name | Description |
|-----|------|
|web: |The context's web.|
|Name | Description |
|-----|------|
|methodToInvoke: |The delegate to invoke.|


---
##### M:GSoft.Dynamite.Utils.CatchallExceptionHandler.#ctor(GSoft.Dynamite.Logging.ILogger,GSoft.Dynamite.Configuration.IConfiguration)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Utils.CatchallExceptionHandler]] class. 

|Name | Description |
|-----|------|
|logger: |The logger.|
|Name | Description |
|-----|------|
|configuration: |The project configuration|


---
##### M:GSoft.Dynamite.Utils.CatchallExceptionHandler.Execute(Microsoft.SharePoint.SPWeb,System.Action)

 Calls the void-returning method and swallows (+ logs) all exceptions types 

|Name | Description |
|-----|------|
|web: |The context's web.|
|Name | Description |
|-----|------|
|methodToInvoke: |The delegate to invoke.|


---
# T:GSoft.Dynamite.TimerJobs.ITimerJobHelper

 The timer job helper 



---
##### M:GSoft.Dynamite.TimerJobs.ITimerJobHelper.CreateJob(Microsoft.SharePoint.SPSite,System.Guid)

 The create job. 

|Name | Description |
|-----|------|
|site: | The site. |
|Name | Description |
|-----|------|
|workItemType: | The work item type. |
Returns:  The [[|T:System.Guid]]. 



---
##### M:GSoft.Dynamite.TimerJobs.ITimerJobHelper.StartJob(Microsoft.SharePoint.SPSite,System.String)

 The start job. 

|Name | Description |
|-----|------|
|site: | The site. |
|Name | Description |
|-----|------|
|jobName: | The job name. |
[[T:System.ArgumentException|T:System.ArgumentException]]:  If jobName is not found, exception is thrown 

Returns:  The job id[[|T:System.Guid]]. 



---
##### M:GSoft.Dynamite.TimerJobs.ITimerJobHelper.WaitForJob(Microsoft.SharePoint.SPSite,System.Guid,System.DateTime)

 The wait for job. 

|Name | Description |
|-----|------|
|site: | The site. |
|Name | Description |
|-----|------|
|jobId: | The job id. |
|Name | Description |
|-----|------|
|startDate: | The start date. |


---
# T:GSoft.Dynamite.Lists.PublishedLinksEditor

 Use to create Published Links in a publishing site 



---
# T:GSoft.Dynamite.Lists.IPublishedLinksEditor

 Use to create Published Links in a publishing site 



---
##### M:GSoft.Dynamite.Lists.IPublishedLinksEditor.EnsurePublishedLinks(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Lists.Entities.PublishedLink)

 Method to create if not exist the publishing link in a Publishing link list of the site 

|Name | Description |
|-----|------|
|site: |The current Site to create the publishing link.|
|Name | Description |
|-----|------|
|publishedLink: |The publishing link to create|


---
##### M:GSoft.Dynamite.Lists.PublishedLinksEditor.#ctor(GSoft.Dynamite.Lists.IListLocator,GSoft.Dynamite.Binding.ISharePointEntityBinder)

 Initializes a new instance of [[|T:GSoft.Dynamite.Lists.PublishedLinksEditor]]

|Name | Description |
|-----|------|
|listLocator: |The list locator|
|Name | Description |
|-----|------|
|entityBinder: |The entity binder|


---
##### M:GSoft.Dynamite.Lists.PublishedLinksEditor.EnsurePublishedLinks(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Lists.Entities.PublishedLink)

 Method to create if not exist the publishing link in a Publishing link list of the site 

|Name | Description |
|-----|------|
|site: |The current Site to create the publishing link.|
|Name | Description |
|-----|------|
|publishedLink: |The publishing link to create|


---
# T:GSoft.Dynamite.Events.EventReceiverHelper

 Helper class the manage event receivers. 



---
# T:GSoft.Dynamite.Events.IEventReceiverHelper

 Helper the manage event receivers. 



---
##### M:GSoft.Dynamite.Events.IEventReceiverHelper.EventReceiverDefinitionExist(Microsoft.SharePoint.SPEventReceiverDefinitionCollection,Microsoft.SharePoint.SPEventReceiverType,System.String,System.String)

 Does the event receiver definition exist in the collection? 

|Name | Description |
|-----|------|
|collection: |The event receiver definition collection.|
|Name | Description |
|-----|------|
|type: |The event receiver type.|
|Name | Description |
|-----|------|
|assemblyFullName: |Full name of the assembly.|
|Name | Description |
|-----|------|
|classFullName: |Full name of the class.|
Returns: `True` if the event receiver definition is found, else `False`. 

[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: For any null parameter.



---
##### M:GSoft.Dynamite.Events.IEventReceiverHelper.GetEventReceiverDefinition(Microsoft.SharePoint.SPEventReceiverDefinitionCollection,Microsoft.SharePoint.SPEventReceiverType,System.String,System.String)

 Gets the event receiver definition. 

|Name | Description |
|-----|------|
|collection: |The event receiver definition collection.|
|Name | Description |
|-----|------|
|type: |The event receiver type.|
|Name | Description |
|-----|------|
|assemblyFullName: |Full name of the assembly.|
|Name | Description |
|-----|------|
|classFullName: |Full name of the class.|
Returns: The event receiver definition if found, else null.

[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: For any null parameter.



---
##### M:GSoft.Dynamite.Events.IEventReceiverHelper.AddEventReceiverDefinition(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Events.EventReceiverInfo)

 Add an event receiver 

|Name | Description |
|-----|------|
|site: |The site|
|Name | Description |
|-----|------|
|eventReceiver: |The event receiver definition|


---
##### M:GSoft.Dynamite.Events.IEventReceiverHelper.DeleteEventReceiverDefinition(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Events.EventReceiverInfo)

 Remove an event receiver 

|Name | Description |
|-----|------|
|site: |The site|
|Name | Description |
|-----|------|
|eventReceiver: |The event receiver definition|


---
##### M:GSoft.Dynamite.Events.EventReceiverHelper.#ctor

 Initializes a new [[|T:GSoft.Dynamite.Events.EventReceiverHelper]] instance. 



---
##### M:GSoft.Dynamite.Events.EventReceiverHelper.EventReceiverDefinitionExist(Microsoft.SharePoint.SPEventReceiverDefinitionCollection,Microsoft.SharePoint.SPEventReceiverType,System.String,System.String)

 Does the event receiver definition exist in the collection? 

|Name | Description |
|-----|------|
|collection: |The event receiver definition collection.|
|Name | Description |
|-----|------|
|type: |The event receiver type.|
|Name | Description |
|-----|------|
|assemblyFullName: |Full name of the assembly.|
|Name | Description |
|-----|------|
|classFullName: |Full name of the class.|
Returns: `True` if the event receiver definition is found, else `False`. 

[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: For any null parameter.



---
##### M:GSoft.Dynamite.Events.EventReceiverHelper.GetEventReceiverDefinition(Microsoft.SharePoint.SPEventReceiverDefinitionCollection,Microsoft.SharePoint.SPEventReceiverType,System.String,System.String)

 Gets the event receiver definition. 

|Name | Description |
|-----|------|
|collection: |The event receiver definition collection.|
|Name | Description |
|-----|------|
|type: |The event receiver type.|
|Name | Description |
|-----|------|
|assemblyFullName: |Full name of the assembly.|
|Name | Description |
|-----|------|
|classFullName: |Full name of the class.|
Returns: The event receiver definition if found, else null.

[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: For any null parameter.



---
##### M:GSoft.Dynamite.Events.EventReceiverHelper.AddEventReceiverDefinition(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Events.EventReceiverInfo)

 Add an event receiver 

|Name | Description |
|-----|------|
|site: |The site|
|Name | Description |
|-----|------|
|eventReceiver: |The event receiver definition|


---
##### M:GSoft.Dynamite.Events.EventReceiverHelper.DeleteEventReceiverDefinition(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Events.EventReceiverInfo)

 Remove an event receiver 

|Name | Description |
|-----|------|
|site: |The site|
|Name | Description |
|-----|------|
|eventReceiver: |The event receiver definition|


---
##### M:GSoft.Dynamite.Events.EventReceiverHelper.DeleteEventReceiverDefinition(Microsoft.SharePoint.SPContentType,Microsoft.SharePoint.SPEventReceiverType,System.String)

 Remove the event receiver definition for the content type. 

|Name | Description |
|-----|------|
|contentType: |The content type.|
|Name | Description |
|-----|------|
|type: |The receiver type.|
|Name | Description |
|-----|------|
|className: |Name of the class.|


---
##### M:GSoft.Dynamite.Events.EventReceiverHelper.AddEventReceiverDefinition(Microsoft.SharePoint.SPContentType,Microsoft.SharePoint.SPEventReceiverType,System.String,System.String,Microsoft.SharePoint.SPEventReceiverSynchronization)

 Adds the event receiver definition to the content type. 

|Name | Description |
|-----|------|
|contentType: |The content type.|
|Name | Description |
|-----|------|
|type: |The receiver type.|
|Name | Description |
|-----|------|
|assemblyName: |Name of the assembly.|
|Name | Description |
|-----|------|
|className: |Name of the class.|
|Name | Description |
|-----|------|
|syncType: |The synchronization type|
Returns: The event receiver definition



---
##### M:GSoft.Dynamite.Events.EventReceiverHelper.AddEventReceiverDefinition(Microsoft.SharePoint.SPContentType,Microsoft.SharePoint.SPEventReceiverType,System.Reflection.Assembly,System.String,Microsoft.SharePoint.SPEventReceiverSynchronization)

 Adds the event receiver definition to the content type. 

|Name | Description |
|-----|------|
|contentType: |The content type.|
|Name | Description |
|-----|------|
|type: |The receiver type.|
|Name | Description |
|-----|------|
|assembly: |The assembly.|
|Name | Description |
|-----|------|
|className: |Name of the class.|
|Name | Description |
|-----|------|
|syncType: |The synchronization type|
Returns: The event receiver definition



---
# T:GSoft.Dynamite.Navigation.NavigationHelper

 Navigation configuration helper. 



---
# T:GSoft.Dynamite.Navigation.INavigationHelper

 Navigation configuration helper. 



---
##### M:GSoft.Dynamite.Navigation.INavigationHelper.SetWebNavigationSettings(Microsoft.SharePoint.SPWeb,GSoft.Dynamite.Navigation.ManagedNavigationInfo)

 Sets the web navigation settings. 

|Name | Description |
|-----|------|
|web: |The web.|
|Name | Description |
|-----|------|
|settings: |The settings.|


---
##### M:GSoft.Dynamite.Navigation.INavigationHelper.FindNavigationTermById(System.Collections.Generic.IEnumerable{Microsoft.SharePoint.Publishing.Navigation.NavigationTerm},System.Guid)

 Looks for the navigation term by identifier through the specified terms and recursively through their children. 

|Name | Description |
|-----|------|
|navigationTerms: |The navigation terms we want to look through (and their children).|
|Name | Description |
|-----|------|
|id: |The term identifier.|
Returns: The navigation term if found, null otherwise.



---
##### M:GSoft.Dynamite.Navigation.INavigationHelper.GetNavigationParentTerms(Microsoft.SharePoint.Publishing.Navigation.NavigationTerm)

 Gets the navigation parent terms. 

|Name | Description |
|-----|------|
|navigationTerm: |The navigation term.|
Returns: A collection of parent terms, traversing upwards.



---
##### M:GSoft.Dynamite.Navigation.INavigationHelper.GenerateFriendlyUrlSlug(System.String)

 Generates the friendly URL slug with a default maximum length. 

|Name | Description |
|-----|------|
|phrase: |The phrase.|
Returns: A friendly URL slug containing human readable characters.



---
##### M:GSoft.Dynamite.Navigation.INavigationHelper.GenerateFriendlyUrlSlug(System.String,System.Int32)

 Generates the friendly URL slug. 

|Name | Description |
|-----|------|
|phrase: |The phrase.|
|Name | Description |
|-----|------|
|maxLength: |The maximum length.|
Returns: A friendly URL slug containing human readable characters.



---
##### M:GSoft.Dynamite.Navigation.INavigationHelper.SetTermDrivenPageSettings(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Pages.TermDrivenPageSettingInfo)

 Set term driven page settings in the term store 

|Name | Description |
|-----|------|
|site: |The site|
|Name | Description |
|-----|------|
|termDrivenPageInfo: |The term driven page setting info|


---
##### M:GSoft.Dynamite.Navigation.INavigationHelper.ResetWebNavigationToDefault(Microsoft.SharePoint.SPWeb,GSoft.Dynamite.Navigation.ManagedNavigationInfo)

 Reset web navigation to its default configuration. Disabled the term set as avigation term set. 

|Name | Description |
|-----|------|
|web: |The web|
|Name | Description |
|-----|------|
|settings: |The managed navigation settings. Set null if you want to keep the associated termset unchanged|


---
##### M:GSoft.Dynamite.Navigation.NavigationHelper.#ctor(GSoft.Dynamite.Taxonomy.ITaxonomyService)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Navigation.NavigationHelper]] class. 

|Name | Description |
|-----|------|
|taxonomyService: |The taxonomy service|


---
##### M:GSoft.Dynamite.Navigation.NavigationHelper.SetWebNavigationSettings(Microsoft.SharePoint.SPWeb,GSoft.Dynamite.Navigation.ManagedNavigationInfo)

 Sets the web navigation settings. 

|Name | Description |
|-----|------|
|web: |The web.|
|Name | Description |
|-----|------|
|settings: |The settings.|


---
##### M:GSoft.Dynamite.Navigation.NavigationHelper.ResetWebNavigationToDefault(Microsoft.SharePoint.SPWeb,GSoft.Dynamite.Navigation.ManagedNavigationInfo)

 Reset web navigation to its default configuration. Disabled the term set as navigation term set. 

|Name | Description |
|-----|------|
|web: |The web|
|Name | Description |
|-----|------|
|settings: |The managed navigation settings. Set null if you want to keep the associated termset unchanged|


---
##### M:GSoft.Dynamite.Navigation.NavigationHelper.FindNavigationTermById(System.Collections.Generic.IEnumerable{Microsoft.SharePoint.Publishing.Navigation.NavigationTerm},System.Guid)

 Gets the navigation term by identifier. 

|Name | Description |
|-----|------|
|navigationTerms: |The navigation terms.|
|Name | Description |
|-----|------|
|id: |The identifier.|
Returns: The navigation term.



---
##### M:GSoft.Dynamite.Navigation.NavigationHelper.GetNavigationParentTerms(Microsoft.SharePoint.Publishing.Navigation.NavigationTerm)

 Gets the navigation parent terms. 

|Name | Description |
|-----|------|
|navigationTerm: |The navigation term.|
Returns: A collection of parent terms, traversing upwards.



---
##### M:GSoft.Dynamite.Navigation.NavigationHelper.GenerateFriendlyUrlSlug(System.String)

 Generates the friendly URL slug with a default maximum length of 75 characters. 

|Name | Description |
|-----|------|
|phrase: |The phrase.|
Returns: A friendly URL slug containing human readable characters.



---
##### M:GSoft.Dynamite.Navigation.NavigationHelper.GenerateFriendlyUrlSlug(System.String,System.Int32)

 Generates the friendly URL slug. 

|Name | Description |
|-----|------|
|phrase: |The phrase.|
|Name | Description |
|-----|------|
|maxLength: |The maximum length.|
Returns: A friendly URL slug containing human readable characters.



---
##### M:GSoft.Dynamite.Navigation.NavigationHelper.SetTermDrivenPageSettings(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Pages.TermDrivenPageSettingInfo)

 Set term driven page settings in the term store 

|Name | Description |
|-----|------|
|site: |The site|
|Name | Description |
|-----|------|
|termDrivenPageInfo: |The term driven page setting info|


---
# T:GSoft.Dynamite.TimerJobs.TimerJobHelper

 The timer job helper 



---
##### M:GSoft.Dynamite.TimerJobs.TimerJobHelper.CreateJob(Microsoft.SharePoint.SPSite,System.Guid)

 The create job. 

|Name | Description |
|-----|------|
|site: | The site. |
|Name | Description |
|-----|------|
|workItemType: | The work item type. |
Returns:  The [[|T:System.Guid]]. 



---
##### M:GSoft.Dynamite.TimerJobs.TimerJobHelper.StartJob(Microsoft.SharePoint.SPSite,System.String)

 The start job. 

|Name | Description |
|-----|------|
|site: | The site. |
|Name | Description |
|-----|------|
|jobName: | The job name. |
[[T:System.ArgumentException|T:System.ArgumentException]]:  If jobName is not found, exception is thrown 

Returns:  The job id[[|T:System.Guid]]. 



---
##### M:GSoft.Dynamite.TimerJobs.TimerJobHelper.WaitForJob(Microsoft.SharePoint.SPSite,System.Guid,System.DateTime)

 The wait for job. 

|Name | Description |
|-----|------|
|site: | The site. |
|Name | Description |
|-----|------|
|jobId: | The job id. |
|Name | Description |
|-----|------|
|startDate: | The start date. |


---
# T:GSoft.Dynamite.Helpers.VariationHelper

 SharePoint variations helpers 



---
##### M:GSoft.Dynamite.Helpers.VariationHelper.#ctor(GSoft.Dynamite.Logging.ILogger,GSoft.Dynamite.TimerJobs.ITimerJobHelper)

 Default constructor with dependency injection 

|Name | Description |
|-----|------|
|logger: |The logger|
|Name | Description |
|-----|------|
|timerJobHelper: |The timer job helper|


---
##### M:GSoft.Dynamite.Helpers.VariationHelper.IsCurrentWebSourceLabel(Microsoft.SharePoint.SPWeb)

 Determines whether [the specified web] [is current web source label]. 

|Name | Description |
|-----|------|
|web: |The web.|
Returns: A boolean value which indicates if the current web is the source variation label.



---
##### M:GSoft.Dynamite.Helpers.VariationHelper.IsVariationsEnabled(Microsoft.SharePoint.SPSite)

 Determines if variations are enabled on a site. 

|Name | Description |
|-----|------|
|site: |The site.|
Returns: A boolean value which indicates if the current site has variations enabled.



---
##### M:GSoft.Dynamite.Helpers.VariationHelper.GetVariationLabels(Microsoft.SharePoint.SPSite,System.String)

 Get the variations labels for the site collection. NOTE: Also possible with the static Microsoft.SharePoint.Publishing Variations object by faking a SPContext 

|Name | Description |
|-----|------|
|site: |The site.|
|Name | Description |
|-----|------|
|labelToSync: |The label name to Sync. example: `"en"` or `"fr"`.|
Returns: A collection of unique label.



---
##### M:GSoft.Dynamite.Helpers.VariationHelper.GetVariationLabels(Microsoft.SharePoint.SPSite)

 Get the variations labels for the site collection. NOTE: Also possible with the static Microsoft.SharePoint.Publishing Variations object by faking a SPContext 

|Name | Description |
|-----|------|
|site: |The site.|
Returns: A collection of unique label.



---
##### M:GSoft.Dynamite.Helpers.VariationHelper.GetVariationLabels(System.Uri,System.Boolean)

 Get the variations labels using current the current SPContext 

|Name | Description |
|-----|------|
|currentUrl: |The current url context|
|Name | Description |
|-----|------|
|excludeCurrentLabel: |True to exclude the current context label. False otherwise|
Returns: A collection of unique label.



---
##### M:GSoft.Dynamite.Helpers.VariationHelper.EnsureVariationsSettings(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Globalization.Variations.VariationSettingsInfo)

 The configure variations settings method. 

|Name | Description |
|-----|------|
|site: | The site collection. |
|Name | Description |
|-----|------|
|variationSettings: |The variations settings|


---
##### M:GSoft.Dynamite.Helpers.VariationHelper.EnsureVariationlabels(Microsoft.SharePoint.SPSite,System.Collections.Generic.IList{GSoft.Dynamite.Globalization.Variations.VariationLabelInfo})

 The create variations method. 

|Name | Description |
|-----|------|
|site: | The site collection. |
|Name | Description |
|-----|------|
|labels: |The label metadata for all that should be synched. example: `"en"` or `"fr"`.|


---
##### M:GSoft.Dynamite.Helpers.VariationHelper.CreateHierarchies(Microsoft.SharePoint.SPSite,System.Collections.Generic.IList{GSoft.Dynamite.Globalization.Variations.VariationLabelInfo})

 The create hierarchies. 

|Name | Description |
|-----|------|
|site: | The site. |
|Name | Description |
|-----|------|
|labels: |The variation labels|


---
##### M:GSoft.Dynamite.Helpers.VariationHelper.SetupVariations(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Globalization.Variations.VariationSettingsInfo)

 Setup variations on a site 

|Name | Description |
|-----|------|
|site: |The site|
|Name | Description |
|-----|------|
|variationSettings: |The variation settings|


---
##### M:GSoft.Dynamite.Helpers.VariationHelper.GetVariationLabelHiddenList(Microsoft.SharePoint.SPSite)

 Get the hidden relationships list for a site collection. 

|Name | Description |
|-----|------|
|site: |The site.|
Returns: The relationships list.



---
##### M:GSoft.Dynamite.Helpers.VariationHelper.GetRelationshipsHiddenList(Microsoft.SharePoint.SPSite)

 Get the hidden variation labels for a site collection. 

|Name | Description |
|-----|------|
|site: |The site.|
Returns: the variation labels list.



---
# T:GSoft.Dynamite.Folders.FolderHelper

 Helper class for SharePoint folders 



---
##### M:GSoft.Dynamite.Folders.FolderHelper.#ctor(GSoft.Dynamite.Logging.ILogger,GSoft.Dynamite.Pages.IPageHelper,GSoft.Dynamite.ValueTypes.Writers.IFieldValueWriter)

 Constructor for FolderHelper 

|Name | Description |
|-----|------|
|logger: |The logger helper instance|
|Name | Description |
|-----|------|
|pageHelper: |The page helper instance|
|Name | Description |
|-----|------|
|valueWriter: |Field value initializer|


---
##### M:GSoft.Dynamite.Folders.FolderHelper.EnsureFolderHierarchy(Microsoft.SharePoint.SPList,GSoft.Dynamite.Folders.FolderInfo)

 Ensure a folder hierarchy in a list or library 

|Name | Description |
|-----|------|
|list: |The SharePoint list or library|
|Name | Description |
|-----|------|
|rootFolderInfo: |The metadata that should define the root folder of the list|
Returns: The list's root folder instance



---
##### M:GSoft.Dynamite.Folders.FolderHelper.ResetWelcomePageToDefault(Microsoft.SharePoint.SPWeb)

 Method to revert to home page to the default web page 

|Name | Description |
|-----|------|
|web: |The web|


---
# T:GSoft.Dynamite.Pages.PageHelper

 Helper class for SharePoint publishing pages 



---
##### M:GSoft.Dynamite.Pages.PageHelper.#ctor(GSoft.Dynamite.WebParts.IWebPartHelper,GSoft.Dynamite.Logging.ILogger,GSoft.Dynamite.ValueTypes.Writers.IFieldValueWriter)

 Initializes a new [[|T:GSoft.Dynamite.Pages.PageHelper]] instance 

|Name | Description |
|-----|------|
|webPartHelper: |Web Part helper|
|Name | Description |
|-----|------|
|logger: |The logger.|
|Name | Description |
|-----|------|
|itemValueWriter: |The item value writer.|


---
##### M:GSoft.Dynamite.Pages.PageHelper.EnsurePage(Microsoft.SharePoint.SPList,Microsoft.SharePoint.SPFolder,System.Collections.Generic.ICollection{GSoft.Dynamite.Pages.PageInfo})

 Ensure a collection of pages in a folder 

|Name | Description |
|-----|------|
|library: |The library|
|Name | Description |
|-----|------|
|folder: |The folder|
|Name | Description |
|-----|------|
|pages: |The page information|
Returns: A collection of publishing pages



---
##### M:GSoft.Dynamite.Pages.PageHelper.EnsurePage(Microsoft.SharePoint.SPList,Microsoft.SharePoint.SPFolder,GSoft.Dynamite.Pages.PageInfo)

 Ensure a publishing page in a folder 

|Name | Description |
|-----|------|
|library: |The library|
|Name | Description |
|-----|------|
|folder: |The folder|
|Name | Description |
|-----|------|
|page: |The page information|
Returns: The publishing page object



---
##### M:GSoft.Dynamite.Pages.PageHelper.GetPageLayout(Microsoft.SharePoint.Publishing.PublishingSite,System.String,System.Boolean)

 Get the page layout 

|Name | Description |
|-----|------|
|publishingSite: |the current publishing site|
|Name | Description |
|-----|------|
|pageLayoutName: |the page layout name|
|Name | Description |
|-----|------|
|excludeObsolete: |exclude obsolete page layout|
Returns: the page layout



---
##### M:GSoft.Dynamite.Pages.PageHelper.EnsurePageLayout(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Pages.PageLayoutInfo)

 Configures a page layout 

|Name | Description |
|-----|------|
|site: |The site|
|Name | Description |
|-----|------|
|pageLayoutInfo: |The page layout info|
Returns: The page layout



---
# T:GSoft.Dynamite.Helpers.VariationSyncHelper

 Forces the synchronization (i.e. copy from source label to destination language) of lists and webs in the variations process 



---
##### M:GSoft.Dynamite.Helpers.VariationSyncHelper.#ctor(GSoft.Dynamite.Logging.ILogger,GSoft.Dynamite.Globalization.Variations.IVariationHelper,GSoft.Dynamite.Lists.IListHelper)

 Initializes a new [[|T:GSoft.Dynamite.Helpers.VariationSyncHelper]] instance 

|Name | Description |
|-----|------|
|logger: |Logging utility|
|Name | Description |
|-----|------|
|variationHelper: |Variations helper|
|Name | Description |
|-----|------|
|listHelper: |List helper|


---
##### M:GSoft.Dynamite.Helpers.VariationSyncHelper.SyncList(Microsoft.SharePoint.SPWeb,GSoft.Dynamite.Lists.ListInfo,System.Collections.Generic.IList{GSoft.Dynamite.Globalization.Variations.VariationLabelInfo})

 Sync a SPList for multiple target labels 

|Name | Description |
|-----|------|
|web: |The web|
|Name | Description |
|-----|------|
|listInfo: |The source list metadata|
|Name | Description |
|-----|------|
|labels: |The destination labels|


---
##### M:GSoft.Dynamite.Helpers.VariationSyncHelper.SyncList(Microsoft.SharePoint.SPList,System.String)

 Sync a SPList for a target label 

|Name | Description |
|-----|------|
|listToSync: |The source SPList instance to sync.|
|Name | Description |
|-----|------|
|labelToSync: |The label name to Sync. example: `"en"` or `"fr"`.|


---
##### M:GSoft.Dynamite.Helpers.VariationSyncHelper.SyncWeb(Microsoft.SharePoint.SPWeb,System.Collections.Generic.IList{GSoft.Dynamite.Globalization.Variations.VariationLabelInfo})

 Sync a SPList for multiple target labels 

|Name | Description |
|-----|------|
|web: |The web|
|Name | Description |
|-----|------|
|labels: |Variations labels|


---
##### M:GSoft.Dynamite.Helpers.VariationSyncHelper.SyncWeb(Microsoft.SharePoint.SPWeb,System.String)

 Sync a SPWeb with variations 

|Name | Description |
|-----|------|
|web: |The source web instance to sync.|
|Name | Description |
|-----|------|
|labelToSync: |Source label to sync|


---
# T:GSoft.Dynamite.Lists.Entities.PublishedLink

 Element in a PublishedLinks list 



---
# T:GSoft.Dynamite.BaseEntity

 Base class for SPListItem-mapped entities. Feed such entities to a [[|T:GSoft.Dynamite.Binding.ISharePointEntityBinder]] to map their properties to their corresponding SPListItem. 



---
##### P:GSoft.Dynamite.BaseEntity.Id

 Item identifier within its list 



---
##### P:GSoft.Dynamite.BaseEntity.Title

 Item title 



---
##### P:GSoft.Dynamite.BaseEntity.Created

 Created date 



---
##### P:GSoft.Dynamite.BaseEntity.Modified

 Created date 



---
##### P:GSoft.Dynamite.BaseEntity.ContentTypeName

 Gets or sets the Content Type name associated 

 The Content Type name associated. 



---
##### M:GSoft.Dynamite.Lists.Entities.PublishedLink.#ctor

 Default constructor 



---
##### M:GSoft.Dynamite.Lists.Entities.PublishedLink.#ctor(System.String,System.String,System.Uri,System.String)

 Constructor with parameters 

|Name | Description |
|-----|------|
|title: |The title of the item|
|Name | Description |
|-----|------|
|description: |The description of the published link|
|Name | Description |
|-----|------|
|url: |The url of the link|
|Name | Description |
|-----|------|
|linkDescription: |The description of the url|


---
##### M:GSoft.Dynamite.Lists.Entities.PublishedLink.#ctor(System.String,System.String,System.String,System.String)

 Constructor with parameters 

|Name | Description |
|-----|------|
|title: |The title of the item|
|Name | Description |
|-----|------|
|description: |The description of the published link|
|Name | Description |
|-----|------|
|url: |The url of the link|
|Name | Description |
|-----|------|
|linkDescription: |The description of the url|


---
##### P:GSoft.Dynamite.Lists.Entities.PublishedLink.PublishedLinksDescription

 Gets or sets the description. 

 The name. 



---
##### P:GSoft.Dynamite.Lists.Entities.PublishedLink.PublishedLinksPath

 Gets or sets published links url 

 The display order. 



---
# T:GSoft.Dynamite.Lists.IListHelper

 Helper to manage lists. 



---
##### M:GSoft.Dynamite.Lists.IListHelper.EnsureList(Microsoft.SharePoint.SPWeb,GSoft.Dynamite.Lists.ListInfo)

Creates the list or returns the existing one.



>The list name and description will not be translated

[[T:Microsoft.SharePoint.SPException|T:Microsoft.SharePoint.SPException]]: If the list already exists but doesn't have the specified list template.

|Name | Description |
|-----|------|
|web: |The current web|
|Name | Description |
|-----|------|
|listInfo: |The list Info.|
Returns: The new list or the existing list



---
##### M:GSoft.Dynamite.Lists.IListHelper.EnsureList(Microsoft.SharePoint.SPWeb,System.Collections.Generic.ICollection{GSoft.Dynamite.Lists.ListInfo})

The ensure list.

|Name | Description |
|-----|------|
|web: |The web.|
|Name | Description |
|-----|------|
|listInfos: |The list information.|
Returns: The [[|!:IEnumerable]].



---
##### M:GSoft.Dynamite.Lists.IListHelper.SetRatings(Microsoft.SharePoint.SPList,System.String,System.Boolean)

 Enable or disable ratings on a SPList 

|Name | Description |
|-----|------|
|list: |The list.|
|Name | Description |
|-----|------|
|ratingType: |The rating type. Can be "Likes" or "Ratings" |
|Name | Description |
|-----|------|
|ratingStatus: |True to enable. False to disable.|


---
##### M:GSoft.Dynamite.Lists.IListHelper.SetWriteSecurity(Microsoft.SharePoint.SPList,GSoft.Dynamite.Lists.WriteSecurityOptions)

 Set WriteSecurity on a SPList 

|Name | Description |
|-----|------|
|list: |The list.|
|Name | Description |
|-----|------|
|writeSecurityOptions: |The Write Security option|


---
##### M:GSoft.Dynamite.Lists.IListHelper.RemoveItemContentType(Microsoft.SharePoint.SPList)

 Method to remove the Item Content Type from the List 

|Name | Description |
|-----|------|
|list: |The current List|


---
##### M:GSoft.Dynamite.Lists.IListHelper.SetMetadataNavigation(Microsoft.SharePoint.SPWeb,GSoft.Dynamite.Lists.MetadataNavigationSettingsInfo)

 Set the metadata navigation settings for the current list 

|Name | Description |
|-----|------|
|web: |The web that store the list|
|Name | Description |
|-----|------|
|settings: |The metadata settings|


---
##### M:GSoft.Dynamite.Lists.IListHelper.AddFieldsToDefaultView(Microsoft.SharePoint.SPList,System.Collections.Generic.ICollection{GSoft.Dynamite.Fields.BaseFieldInfo})

 Add fields in the default view of the list 

|Name | Description |
|-----|------|
|list: |the current list|
|Name | Description |
|-----|------|
|fields: |the collection of fields|


---
##### M:GSoft.Dynamite.Lists.IListHelper.AddFieldsToDefaultView(Microsoft.SharePoint.SPList,System.Collections.Generic.ICollection{GSoft.Dynamite.Fields.BaseFieldInfo},System.Boolean)

 Add fields in the default view of the list 

|Name | Description |
|-----|------|
|list: |the current list|
|Name | Description |
|-----|------|
|fields: |the collection of fields|
|Name | Description |
|-----|------|
|removeExistingViewFields: |if set to `true` [remove existing view fields].|


---
##### M:GSoft.Dynamite.Lists.IListHelper.EnsureFieldInView(Microsoft.SharePoint.SPViewFieldCollection,System.String)

 Ensure the field in the view 

|Name | Description |
|-----|------|
|fieldCollection: |the collection of fields|
|Name | Description |
|-----|------|
|fieldInternalName: |the current field|


---
##### M:GSoft.Dynamite.Lists.IListHelper.AddtoQuickLaunch(Microsoft.SharePoint.SPList)

 Makes sure the list appears in Quick Launch links on its parent web 

|Name | Description |
|-----|------|
|list: |List that should be added to Quick Launch|


---
# T:GSoft.Dynamite.Lists.IListLocator

 List locator is a helper to help find a SPList object. 



---
##### M:GSoft.Dynamite.Lists.IListLocator.GetByUrl(Microsoft.SharePoint.SPWeb,System.Uri)

 Find a list by its web-relative url 

|Name | Description |
|-----|------|
|web: |The context's web|
|Name | Description |
|-----|------|
|listUrl: |The web-relative path to the list|
Returns: The list



---
##### M:GSoft.Dynamite.Lists.IListLocator.GetByUrl(Microsoft.SharePoint.SPWeb,System.String)

 Find a list by its web-relative url 

|Name | Description |
|-----|------|
|web: |The context's web|
|Name | Description |
|-----|------|
|listUrl: |The web-relative path to the list|
Returns: The list



---
##### M:GSoft.Dynamite.Lists.IListLocator.GetByNameResourceKey(Microsoft.SharePoint.SPWeb,System.String)

 Find a list by its name's resource key 

|Name | Description |
|-----|------|
|web: |The context's web|
|Name | Description |
|-----|------|
|listNameResourceKey: |The web-relative path to the list|
Returns: The list



---
##### M:GSoft.Dynamite.Lists.IListLocator.TryGetList(Microsoft.SharePoint.SPWeb,System.String)

 Attempts to find a list by trying to match with: 1) the name of the list, 2) the web-relative URL of the list, 3) the list's root folder name (relative to /Lists/), 4) by resolving the list's title through its resource key 

|Name | Description |
|-----|------|
|web: |The web in which we should look for the list.|
|Name | Description |
|-----|------|
|titleOrUrlOrResourceString: | Can be 1) list title or 2) the web-relative URL of the list or 3) the list's root folder name (i.e. the list's /Lists/-relative URL) or 4) a resource string formatted like "$Resources:Resource.File.Name,TitleResource.Key" or 5) the list's title resource key (i.e. TitleResource.Key only). |
Returns: The list if it was found, null otherwise.



---
# T:GSoft.Dynamite.Lists.IListSecurityHelper

 Utility to change lists' permissions 



---
##### M:GSoft.Dynamite.Lists.IListSecurityHelper.SetListToReadOnlyExceptAdmin(Microsoft.SharePoint.SPSecurableObject)

 Method to remove the collaboration rights to all members excepts administrator 

|Name | Description |
|-----|------|
|list: |The list to affect the change|


---
##### M:GSoft.Dynamite.Lists.IListSecurityHelper.SetListHiddenExceptAdmin(Microsoft.SharePoint.SPSecurableObject)

 Method to remove the collaboration rights to all members excepts administrator 

|Name | Description |
|-----|------|
|list: |The list to affect the change|


---
# T:GSoft.Dynamite.Branding.IMasterPageHelper

 Utility to help manage master pages 



---
##### M:GSoft.Dynamite.Branding.IMasterPageHelper.ApplyMasterPage(Microsoft.SharePoint.SPWeb,System.String,System.String)

 Applies the master page url on a web. 

|Name | Description |
|-----|------|
|currentWeb: |The web to update.|
|Name | Description |
|-----|------|
|systemMasterPageWebRelativeUrl: |Web relative Url to the default master page|
|Name | Description |
|-----|------|
|publishingMasterPageWebRelativeUrl: |Web relative Url to the custom master page|


---
##### M:GSoft.Dynamite.Branding.IMasterPageHelper.ApplyMasterPage(Microsoft.SharePoint.SPWeb,System.Uri,System.Uri)

 Applies the master page url on a web. 

|Name | Description |
|-----|------|
|currentWeb: |The web to update.|
|Name | Description |
|-----|------|
|systemMasterPageWebRelativeUrl: |Web relative Url to the default master page|
|Name | Description |
|-----|------|
|publishingMasterPageWebRelativeUrl: |Web relative Url to the custom master page|


---
##### M:GSoft.Dynamite.Branding.IMasterPageHelper.ApplyMasterPage(Microsoft.SharePoint.SPSite,System.String,System.String)

 Applies the master page url on a web. 

|Name | Description |
|-----|------|
|site: |The web to update.|
|Name | Description |
|-----|------|
|systemMasterPageWebRelativeUrl: |Path to the default master page|
|Name | Description |
|-----|------|
|publishingMasterPageWebRelativeUrl: |Path to the custom master page|


---
##### M:GSoft.Dynamite.Branding.IMasterPageHelper.ApplyMasterPage(Microsoft.SharePoint.SPSite,System.Uri,System.Uri)

 Applies the master page url on a web. 

|Name | Description |
|-----|------|
|site: |The web to update.|
|Name | Description |
|-----|------|
|systemMasterPageWebRelativeUrl: |Path to the default master page|
|Name | Description |
|-----|------|
|publishingMasterPageWebRelativeUrl: |Path to the custom master page|


---
##### M:GSoft.Dynamite.Branding.IMasterPageHelper.ApplyRootMasterPage(Microsoft.SharePoint.SPSite,System.String,System.String)

 Applies the master page url on all the web of a site. 

|Name | Description |
|-----|------|
|site: |The web to update.|
|Name | Description |
|-----|------|
|systemMasterPageFileName: |System MasterPage filename|
|Name | Description |
|-----|------|
|publishingMasterPageFileName: |Publishing MasterPage filename|


---
##### M:GSoft.Dynamite.Branding.IMasterPageHelper.RevertToSeattle(Microsoft.SharePoint.SPWeb)

 Reverts the master page url of a web to Seattle. 

|Name | Description |
|-----|------|
|web: |The web to update.|


---
##### M:GSoft.Dynamite.Branding.IMasterPageHelper.RevertToSeattle(Microsoft.SharePoint.SPSite)

 Reverts the master page url of all the web in a site to Seattle. 

|Name | Description |
|-----|------|
|site: |The site containing all the web to update.|


---
##### M:GSoft.Dynamite.Branding.IMasterPageHelper.GenerateMasterPage(Microsoft.SharePoint.SPSite,System.String)

 Generates the master page file corresponding to the HTML file. 

|Name | Description |
|-----|------|
|site: |The site.|
|Name | Description |
|-----|------|
|htmlFileName: |The filename of the HTML file. This file is supposed to be on the MasterPage gallery root.|


---
# T:GSoft.Dynamite.Branding.Minification

 Small utility to help in linking to minified JavaScript or CSS files 



---
##### M:GSoft.Dynamite.Branding.Minification.MinifyPathIfNotDebug(System.String)

 Adds MIN prefix to any CSS or JS extension in Release mode. 

|Name | Description |
|-----|------|
|pathToMinify: |The URL containing a CSS or JS file extension|
Returns: The modified URL, if Release mode.



---
##### M:GSoft.Dynamite.Branding.Minification.GenerateCssRegistration(System.String,System.String)

 Generates the CSS registration. CSS link elements need to be generated on the fly - rewriting their arguments from code-behind doesn't work. 

|Name | Description |
|-----|------|
|serverRelativeUrl: |The server relative url|
|Name | Description |
|-----|------|
|serverRelativeCssUrl: |The server relative CSS URL.|
Returns: A CSS registration control.



---
##### M:GSoft.Dynamite.Branding.Minification.GenerateCssRegistration(Microsoft.SharePoint.SPSite,System.String)

 Generates the CSS registration. CSS link elements need to be generated on the fly - rewriting their arguments from code-behind doesn't work. 

|Name | Description |
|-----|------|
|site: |The current Site|
|Name | Description |
|-----|------|
|serverRelativeCssUrl: |The server relative CSS URL.|
Returns: A CSS registration control.



---
##### M:GSoft.Dynamite.Branding.Minification.GenerateCssRegistration(Microsoft.SharePoint.SPSite,System.String,System.String)

 Generates the CSS registration. CSS link elements need to be generated on the fly - rewriting their arguments from code-behind doesn't work. 

|Name | Description |
|-----|------|
|site: |The current Site|
|Name | Description |
|-----|------|
|serverRelativeCssUrl: |The server relative CSS URL.|
|Name | Description |
|-----|------|
|afterCss: |To put the CSS registration after this script|
Returns: A CSS registration control.



---
##### M:GSoft.Dynamite.Branding.Minification.GenerateCssRegistration(System.String,System.String,System.Boolean,System.String)

 Generates the CSS registration. CSS link elements need to be generated on the fly - rewriting their arguments from code-behind doesn't work. 

|Name | Description |
|-----|------|
|serverRelativeUrl: |The server relative url|
|Name | Description |
|-----|------|
|serverRelativeCssUrl: |The server relative CSS URL.|
|Name | Description |
|-----|------|
|useVersionTag: |Boolean to override the use of a version tag. It's easier to break into JavaScript if the version doesn't change on every load.|
|Name | Description |
|-----|------|
|afterCss: |To put the CSS registration after this script|
Returns: A CSS registration control.



---
# T:GSoft.Dynamite.Extensions.AssemblyExtensions

 Extension methods for [[|T:System.Reflection.Assembly]]. 



---
##### M:GSoft.Dynamite.Extensions.AssemblyExtensions.GetLoadableTypes(System.Reflection.Assembly)

 Safely returns the set of loadable types from an assembly. Borrowed (THANKS!!) from `Autofac` to back port an assembly scanning fix. 

|Name | Description |
|-----|------|
|assembly: |The [[|T:System.Reflection.Assembly]] from which to load types.|
Returns:  The set of types from the # assembly



---
, or the subset of types that could be loaded if there was any error. 

[[T:System.ArgumentNullException|T:System.ArgumentNullException]]:  Thrown if # assembly



---
 is 

. 



---
# T:GSoft.Dynamite.Navigation.INavigationService

 Service for main menu navigation nodes. 



---
##### M:GSoft.Dynamite.Navigation.INavigationService.GetAllNavigationNodes(Microsoft.SharePoint.SPWeb,GSoft.Dynamite.Navigation.NavigationQueryParameters)

 Gets all the navigation terms. 

|Name | Description |
|-----|------|
|web: |The Current web|
|Name | Description |
|-----|------|
|queryParameters: |The navigation query parameters.|
Returns:  List of navigation node. 



---
# T:GSoft.Dynamite.Navigation.NavigationNode

 Navigation Node class. 



---
##### M:GSoft.Dynamite.Navigation.NavigationNode.#ctor

 Initializes a new instance of the [[|T:GSoft.Dynamite.Navigation.NavigationNode]] class. 



---
##### M:GSoft.Dynamite.Navigation.NavigationNode.#ctor(Microsoft.SharePoint.Publishing.Navigation.NavigationTerm)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Navigation.NavigationNode]] class using a navigation term. 

|Name | Description |
|-----|------|
|term: |The navigation term.|


---
##### M:GSoft.Dynamite.Navigation.NavigationNode.#ctor(Microsoft.SharePoint.Publishing.Navigation.NavigationTerm,Microsoft.SharePoint.Publishing.Navigation.NavigationTerm,System.Collections.Generic.IEnumerable{Microsoft.SharePoint.Publishing.Navigation.NavigationTerm})

 Initializes a new instance of the [[|T:GSoft.Dynamite.Navigation.NavigationNode]] class. 

|Name | Description |
|-----|------|
|term: |The term.|
|Name | Description |
|-----|------|
|currentTerm: |The current term.|
|Name | Description |
|-----|------|
|currentBranchTerms: |The terms in the current branch.|


---
##### M:GSoft.Dynamite.Navigation.NavigationNode.#ctor(System.Data.DataRow,System.String)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Navigation.NavigationNode]] class. 

|Name | Description |
|-----|------|
|row: |The data row from a SharePoint search results table.|
|Name | Description |
|-----|------|
|navigationManagedProperty: |The navigation managed property.|


---
##### M:GSoft.Dynamite.Navigation.NavigationNode.SetCurrentBranchProperties(Microsoft.SharePoint.Publishing.Navigation.NavigationTerm,System.Collections.Generic.IEnumerable{Microsoft.SharePoint.Publishing.Navigation.NavigationTerm})

 Sets the current branch properties for the node. 

|Name | Description |
|-----|------|
|currentTerm: |The current term.|
|Name | Description |
|-----|------|
|currentBranchTerms: |The current branch terms.|


---
##### P:GSoft.Dynamite.Navigation.NavigationNode.Id

 Gets or sets the identifier. 

 The identifier. 



---
##### P:GSoft.Dynamite.Navigation.NavigationNode.Title

 Gets or sets the title. 

 The title. 



---
##### P:GSoft.Dynamite.Navigation.NavigationNode.Url

 Gets or sets the URL. 

 The URL. 



---
##### P:GSoft.Dynamite.Navigation.NavigationNode.IsCurrentNode

 Gets or sets a value indicating whether [is current node]. 

`true` if [is current node]; otherwise, `false`. 



---
##### P:GSoft.Dynamite.Navigation.NavigationNode.IsNodeInCurrentBranch

 Gets or sets a value indicating whether [is node in current branch]. 

`true` if [is node in current branch]; otherwise, `false`. 



---
##### P:GSoft.Dynamite.Navigation.NavigationNode.ParentNodeId

 Gets or sets the parent node ID. 

 The parent node ID. 



---
##### P:GSoft.Dynamite.Navigation.NavigationNode.ChildNodes

 Gets or sets the child nodes. 

 The child nodes. 



---
# T:GSoft.Dynamite.Navigation.NavigationService

 Service for main menu navigation nodes. 



---
##### M:GSoft.Dynamite.Navigation.NavigationService.#ctor(GSoft.Dynamite.Logging.ILogger,GSoft.Dynamite.Navigation.INavigationHelper,GSoft.Dynamite.Search.ISearchHelper,GSoft.Dynamite.Navigation.IVariationNavigationHelper)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Navigation.NavigationService]] class. 

|Name | Description |
|-----|------|
|logger: |The logger.|
|Name | Description |
|-----|------|
|navigationHelper: |The navigation helper.|
|Name | Description |
|-----|------|
|searchHelper: |The search helper.|
|Name | Description |
|-----|------|
|catalogNavigation: |The catalog navigation.|


---
##### M:GSoft.Dynamite.Navigation.NavigationService.GetAllNavigationNodes(Microsoft.SharePoint.SPWeb,GSoft.Dynamite.Navigation.NavigationQueryParameters)

 Gets all the navigation terms. 

|Name | Description |
|-----|------|
|web: |The Current web|
|Name | Description |
|-----|------|
|queryParameters: |The navigation query parameters.|
Returns:  List of navigation node. 



---
# T:GSoft.Dynamite.Repositories.ItemLocator

 The item locator. 



---
# T:GSoft.Dynamite.Repositories.IItemLocator

 The ItemLocator interface. 



---
##### M:GSoft.Dynamite.Repositories.IItemLocator.GetByTitle(Microsoft.SharePoint.SPWeb,System.Uri,System.String)

 Get the list item corresponding to the given title 

|Name | Description |
|-----|------|
|web: |The web.|
|Name | Description |
|-----|------|
|listUrl: |The list path to reach the list.|
|Name | Description |
|-----|------|
|itemTitle: |The title of the list item.|
Returns:  The [[|T:Microsoft.SharePoint.SPSecurableObject]]. 



---
##### M:GSoft.Dynamite.Repositories.IItemLocator.GetByTitle(Microsoft.SharePoint.SPWeb,System.String,System.String)

 Get the list item corresponding to the given title 

|Name | Description |
|-----|------|
|web: |The web.|
|Name | Description |
|-----|------|
|listUrl: |The list path to reach the list.|
|Name | Description |
|-----|------|
|itemTitle: |The title of the list item.|
Returns:  The [[|T:Microsoft.SharePoint.SPSecurableObject]]. 



---
##### M:GSoft.Dynamite.Repositories.ItemLocator.#ctor(GSoft.Dynamite.Lists.IListLocator,GSoft.Dynamite.Caml.ICamlBuilder)

 Utility to find items by name or url 

|Name | Description |
|-----|------|
|listLocator: |List locator utility|
|Name | Description |
|-----|------|
|caml: |CAML building utility|


---
##### M:GSoft.Dynamite.Repositories.ItemLocator.GetByTitle(Microsoft.SharePoint.SPWeb,System.String,System.String)

 Get the list item corresponding to the given title 

|Name | Description |
|-----|------|
|web: |The web.|
|Name | Description |
|-----|------|
|listUrl: |The web-relative URL of the .|
|Name | Description |
|-----|------|
|itemTitle: |The title of the list item.|
Returns:  The [[|T:Microsoft.SharePoint.SPSecurableObject]]. 



---
##### M:GSoft.Dynamite.Repositories.ItemLocator.GetByTitle(Microsoft.SharePoint.SPWeb,System.Uri,System.String)

 Get the list item corresponding to the given title 

|Name | Description |
|-----|------|
|web: |The web.|
|Name | Description |
|-----|------|
|listUrl: |The list path to reach the list.|
|Name | Description |
|-----|------|
|itemTitle: |The title of the list item.|
Returns:  The [[|T:Microsoft.SharePoint.SPSecurableObject]]. 



---
# T:GSoft.Dynamite.Search.BuiltInManagedProperties

 Class to hold the constant for the already existing managed properties 



---
##### F:GSoft.Dynamite.Search.BuiltInManagedProperties.Title

 The title managed property 



---
##### F:GSoft.Dynamite.Search.BuiltInManagedProperties.Url

 The "Path" of the item is in reality his url 



---
##### F:GSoft.Dynamite.Search.BuiltInManagedProperties.ListId

 The "ListId" of the item 



---
##### F:GSoft.Dynamite.Search.BuiltInManagedProperties.SiteUrl

 The "SiteUrl" managed property 



---
##### F:GSoft.Dynamite.Search.BuiltInManagedProperties.ContentTypeId

 The "ContentTypeId" managed property 



---
##### F:GSoft.Dynamite.Search.BuiltInManagedProperties.ArticleStartDate

 Managed properties for the ArticleStartDate field 



---
##### F:GSoft.Dynamite.Search.BuiltInManagedProperties.PublishingImage

 Managed properties for the Publishing Image field 



---
##### F:GSoft.Dynamite.Search.BuiltInManagedProperties.MetaDescription

 Managed properties for the Meta Description field 



---
# T:GSoft.Dynamite.Caml.CamlBuilder

 CAML query builder, replacing the use of John Holiday's this.NET library. (thanks John, it was nice while it lasted!) 



---
# T:GSoft.Dynamite.Caml.ICamlBuilder

 CAML builder interface. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.And(System.String,System.String)

 Creates CAML and with the specified left and right conditions. 

|Name | Description |
|-----|------|
|leftCondition: |The left condition.|
|Name | Description |
|-----|------|
|rightCondition: |The right condition.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.BeginsWith(System.String,System.String)

 Creates CAML begins with with the specified field reference and value. 

|Name | Description |
|-----|------|
|fieldRefElement: |The field reference element.|
|Name | Description |
|-----|------|
|valueElement: |The value element.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.Contains(System.String,System.String)

 Creates CAML contains with the specified field reference and value. 

|Name | Description |
|-----|------|
|fieldRefElement: |The field reference element.|
|Name | Description |
|-----|------|
|valueElement: |The value element.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.DateRangesOverlap(System.String,System.String)

 Creates CAML date ranges overlap with the specified field reference and value. 

|Name | Description |
|-----|------|
|fieldRefElement: |The field reference element.|
|Name | Description |
|-----|------|
|valueElement: |The value element.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.Equal(System.String,System.String)

 Creates CAML equal with the specified left and right conditions. 

|Name | Description |
|-----|------|
|leftCondition: |The left condition.|
|Name | Description |
|-----|------|
|rightCondition: |The right condition.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.FieldRef(System.String)

 Creates CAML field reference with the specified field name. 

|Name | Description |
|-----|------|
|fieldName: |Name of the field.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.FieldRef(System.String,GSoft.Dynamite.Caml.CamlEnums.SortType)

 Creates CAML field reference with the specified field name. 

|Name | Description |
|-----|------|
|fieldName: |Name of the field.|
|Name | Description |
|-----|------|
|sortType: |Type of the sort.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.GreaterThanOrEqual(System.String,System.String)

 Creates CAML greater than or equal with the specified left and right conditions. 

|Name | Description |
|-----|------|
|leftCondition: |The left condition.|
|Name | Description |
|-----|------|
|rightCondition: |The right condition.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.GroupBy(System.String)

 Creates CAML group by with the specified field reference. 

|Name | Description |
|-----|------|
|fieldRefElement: |The field reference element.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.GroupBy(System.String,System.Boolean)

 Creates CAML group by with the specified field reference. 

|Name | Description |
|-----|------|
|fieldRefElement: |The field reference element.|
|Name | Description |
|-----|------|
|collapse: |if set to `true` [collapse].|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.GreaterThan(System.String,System.String)

 Creates CAML greater than with the specified left and right conditions. 

|Name | Description |
|-----|------|
|leftCondition: |The left condition.|
|Name | Description |
|-----|------|
|rightCondition: |The right condition.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.IsContentType(Microsoft.SharePoint.SPContentTypeId)

 Creates a CAML query to determine whether [is content type] [the specified content type identifier]. 

|Name | Description |
|-----|------|
|contentTypeId: |The content type identifier.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.IsOrInheritsContentType(Microsoft.SharePoint.SPContentTypeId)

 Creates a CAML query to determine whether [is or inherits content type] [the specified content type identifier]. 

|Name | Description |
|-----|------|
|contentTypeId: |The content type identifier.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.IsNotNull(System.String)

 Creates CAML is null by with the specified field reference. 

|Name | Description |
|-----|------|
|fieldRefElement: |The field reference element.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.IsNull(System.String)

 Creates CAML is null by with the specified field reference. 

|Name | Description |
|-----|------|
|fieldRefElement: |The field reference element.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.LesserThanOrEqual(System.String,System.String)

 Creates CAML lesser than or equal by with the specified left and right conditions. 

|Name | Description |
|-----|------|
|leftCondition: |The left condition.|
|Name | Description |
|-----|------|
|rightCondition: |The right condition.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.SafeIdentifier(System.String)

 Creates CAML safe identifier by with the specified identifier value. 

|Name | Description |
|-----|------|
|identifier: |The identifier.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.List(System.Guid)

 Creates CAML lists by with the specified arguments. 

|Name | Description |
|-----|------|
|listId: |The list identifier.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.Lists(System.String)

 Creates CAML lists by with the specified arguments. 

|Name | Description |
|-----|------|
|listElements: |The list elements.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.Lists(System.String,System.Boolean)

 Creates CAML lists by with the specified arguments. 

|Name | Description |
|-----|------|
|listElements: |The list elements.|
|Name | Description |
|-----|------|
|includeHiddenLists: |if set to `true` [include hidden lists].|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.Lists(System.String,System.Int32)

 Creates CAML lists by with the specified arguments. 

|Name | Description |
|-----|------|
|listElements: |The list elements.|
|Name | Description |
|-----|------|
|maxListLimit: |The maximum list limit.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.Lists(System.String,System.String,System.Boolean)

 Creates CAML lists by with the specified arguments. 

|Name | Description |
|-----|------|
|listElements: |The list elements.|
|Name | Description |
|-----|------|
|serverTemplate: |The server template.|
|Name | Description |
|-----|------|
|includeHiddenLists: |if set to `true` [include hidden lists].|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.Lists(GSoft.Dynamite.Caml.CamlEnums.BaseType,System.String)

 Creates CAML lists by with the specified arguments. 

|Name | Description |
|-----|------|
|baseType: |Type of the base.|
|Name | Description |
|-----|------|
|listElements: |The list elements.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.Lists(GSoft.Dynamite.Caml.CamlEnums.BaseType,System.String,System.String)

 Creates CAML lists by with the specified arguments. 

|Name | Description |
|-----|------|
|baseType: |Type of the base.|
|Name | Description |
|-----|------|
|listElements: |The list elements.|
|Name | Description |
|-----|------|
|serverTemplate: |The server template.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.Lists(GSoft.Dynamite.Caml.CamlEnums.BaseType,System.String,System.String,System.Boolean)

 Creates CAML lists by with the specified arguments. 

|Name | Description |
|-----|------|
|baseType: |Type of the base.|
|Name | Description |
|-----|------|
|listElements: |The list elements.|
|Name | Description |
|-----|------|
|serverTemplate: |The server template.|
|Name | Description |
|-----|------|
|includeHiddenLists: |if set to `true` [include hidden lists].|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.Lists(GSoft.Dynamite.Caml.CamlEnums.BaseType,System.String,System.String,System.Boolean,System.Int32)

 Creates CAML lists by with the specified arguments. 

|Name | Description |
|-----|------|
|baseType: |Type of the base.|
|Name | Description |
|-----|------|
|listElements: |The list elements.|
|Name | Description |
|-----|------|
|serverTemplate: |The server template.|
|Name | Description |
|-----|------|
|includeHiddenLists: |if set to `true` [include hidden lists].|
|Name | Description |
|-----|------|
|maxListLimit: |The maximum list limit.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.WithIndex(System.Guid,System.String)

 Creates CAML with index than with the specified field ID and value. 

|Name | Description |
|-----|------|
|fieldId: |The field identifier.|
|Name | Description |
|-----|------|
|fieldValue: |The field value.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.LesserThan(System.String,System.String)

 Creates CAML lesser than by with the specified left and right conditions. 

|Name | Description |
|-----|------|
|leftCondition: |The left condition.|
|Name | Description |
|-----|------|
|rightCondition: |The right condition.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.Membership(GSoft.Dynamite.Caml.CamlEnums.MembershipType)

 Creates CAML membership by with the specified membership type and value. 

|Name | Description |
|-----|------|
|type: |The membership type.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.Membership(GSoft.Dynamite.Caml.CamlEnums.MembershipType,System.String)

 Creates CAML membership by with the specified membership type and value. 

|Name | Description |
|-----|------|
|type: |The membership type.|
|Name | Description |
|-----|------|
|value: |The value.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.NotEqual(System.String,System.String)

 Creates CAML not equal by with the specified left and right conditions. 

|Name | Description |
|-----|------|
|leftCondition: |The left condition.|
|Name | Description |
|-----|------|
|rightCondition: |The right condition.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.Now

 Return the now CAML value. 

Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.Or(System.String,System.String)

 Creates CAML or by with the specified left and right conditions. 

|Name | Description |
|-----|------|
|leftCondition: |The left condition.|
|Name | Description |
|-----|------|
|rightCondition: |The right condition.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.OrderBy(System.String)

 Creates CAML order by with the specified field references. 

|Name | Description |
|-----|------|
|fieldRefElements: |The field reference elements.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.OrderBy(System.Object[])

 Creates CAML order by with the specified arguments. 

|Name | Description |
|-----|------|
|arguments: |The query arguments.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.Value(System.String)

 Creates CAML value with the specified value. 

|Name | Description |
|-----|------|
|fieldValue: |The field value.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.Value(System.Int32)

 Creates CAML value with the specified value. 

|Name | Description |
|-----|------|
|fieldValue: |The field value.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.Value(System.DateTime)

 Creates CAML value with the specified value. 

|Name | Description |
|-----|------|
|fieldValue: |The field value.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.Value(System.Boolean)

 Creates CAML value with the specified value. 

|Name | Description |
|-----|------|
|fieldValue: |The field value.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.Value(System.String,System.String)

 Creates CAML value with the specified type and value. 

|Name | Description |
|-----|------|
|valueType: |Type of the value.|
|Name | Description |
|-----|------|
|fieldValue: |The field value.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.ViewFields(System.Object[])

 Creates CAML view fields with the specified fields. 

|Name | Description |
|-----|------|
|fields: |The fields.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.ViewFieldsForEntityType(System.Type)

 Creates CAML view fields with the specified entity type. 

|Name | Description |
|-----|------|
|entityType: |Type of the entity.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.Webs(GSoft.Dynamite.Caml.CamlEnums.QueryScope)

 Creates CAML webs with the specified scope. 

|Name | Description |
|-----|------|
|scope: |The scope.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.ProjectProperty(System.String)

 Creates CAML project property with the specified property name. 

|Name | Description |
|-----|------|
|propertyName: |Name of the property.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.ProjectProperty(System.String,System.String)

 Creates CAML project property with the specified property name and default value. 

|Name | Description |
|-----|------|
|propertyName: |Name of the property.|
|Name | Description |
|-----|------|
|defaultValue: |The default value.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.ProjectProperty(System.String,System.String,GSoft.Dynamite.Caml.CamlEnums.AutoHyperlinkType,System.Boolean,System.Boolean,System.Boolean,System.Boolean,GSoft.Dynamite.Caml.CamlEnums.UrlEncodingType)

 Creates CAML project property with the specified condition. 

|Name | Description |
|-----|------|
|propertyName: |Name of the property.|
|Name | Description |
|-----|------|
|defaultValue: |The default value.|
|Name | Description |
|-----|------|
|autoHyperlinkType: |Type of the automatic hyperlink.|
|Name | Description |
|-----|------|
|autoNewLine: |if set to `true` [automatic new line].|
|Name | Description |
|-----|------|
|expandXml: |if set to `true` [expand XML].|
|Name | Description |
|-----|------|
|htmlEncode: |if set to `true` [HTML encode].|
|Name | Description |
|-----|------|
|stripWhiteSpace: |if set to `true` [strip white space].|
|Name | Description |
|-----|------|
|urlEncodingType: |Type of the URL encoding.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.Where(System.String)

 Creates CAML where with the specified condition. 

|Name | Description |
|-----|------|
|condition: |The condition.|
Returns: A string representation of the CAML query.



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.Xml(System.String)

 Creates CAML XML with the specified condition. 

|Name | Description |
|-----|------|
|condition: |The condition.|
Returns: A string representation of the CAML query.



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.TermFilter(Microsoft.SharePoint.SPList,System.String,Microsoft.SharePoint.Taxonomy.Term,System.Boolean)

 Generates a CAML filter for a Taxonomy Term 

|Name | Description |
|-----|------|
|list: |The list over which the query will be done|
|Name | Description |
|-----|------|
|taxonomyFieldInternalName: |The name of the site column associated with the term set|
|Name | Description |
|-----|------|
|term: |Term to match for|
|Name | Description |
|-----|------|
|includeDescendants: |Whether the Term's child terms should be query hits as well|
Returns: A string representation of the CAML query.



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.TermFilter(Microsoft.SharePoint.SPList,System.String,System.Guid,System.Boolean)

 Generates a CAML filter for a Taxonomy Term 

|Name | Description |
|-----|------|
|list: |The list over which the query will be done|
|Name | Description |
|-----|------|
|taxonomyFieldInternalName: |The name of the site column associated with the term set|
|Name | Description |
|-----|------|
|termId: |Term identifier to match for|
|Name | Description |
|-----|------|
|includeDescendants: |Whether the Term's child terms should be query hits as well|
Returns: A string representation of the CAML query.



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.TermFilter(Microsoft.SharePoint.SPList,System.String,System.Collections.Generic.IList{Microsoft.SharePoint.Taxonomy.Term},System.Boolean)

 Generates a CAML filter for a Taxonomy Term 

|Name | Description |
|-----|------|
|list: |The list over which the query will be done|
|Name | Description |
|-----|------|
|taxonomyFieldInternalName: |The name of the site column associated with the term set|
|Name | Description |
|-----|------|
|terms: |List of terms for why we want to match in an OR fashion|
|Name | Description |
|-----|------|
|includeDescendants: |Whether the Term's child terms should be query hits as well|
Returns: A string representation of the CAML query.



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.TermFilter(Microsoft.SharePoint.SPList,System.String,System.String,System.String,System.Boolean)

 Generates a CAML filter for a Taxonomy Term from the site-collection-reserved term store group 

|Name | Description |
|-----|------|
|list: |The list over which the query will be done|
|Name | Description |
|-----|------|
|taxonomyFieldInternalName: |The name of the site column associated with the term set|
|Name | Description |
|-----|------|
|termSetName: |Name of the term set|
|Name | Description |
|-----|------|
|termLabel: |Label by which to find the term (dupes not supported)|
|Name | Description |
|-----|------|
|includeDescendants: |Whether the Term's child terms should be query hits as well|
Returns: A string representation of the CAML query.



---
##### M:GSoft.Dynamite.Caml.ICamlBuilder.TermFilter(Microsoft.SharePoint.SPList,System.String,System.String,System.String,System.String,System.Boolean)

 Generates a CAML filter for a Taxonomy Term in a global farm term store group 

|Name | Description |
|-----|------|
|list: |The list over which the query will be done|
|Name | Description |
|-----|------|
|taxonomyFieldInternalName: |The name of the site column associated with the term set|
|Name | Description |
|-----|------|
|termStoreGroupName: |Name of the global farm term store group|
|Name | Description |
|-----|------|
|termSetName: |Name of the term set|
|Name | Description |
|-----|------|
|termLabel: |Label by which to find the term (dupes not supported)|
|Name | Description |
|-----|------|
|includeDescendants: |Whether the Term's child terms should be query hits as well|
Returns: A string representation of the CAML query.



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.#ctor(GSoft.Dynamite.Taxonomy.ITaxonomyService,GSoft.Dynamite.Logging.ILogger)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Caml.CamlBuilder]] class. 

|Name | Description |
|-----|------|
|taxonomyService: |The taxonomy service.|
|Name | Description |
|-----|------|
|logger: |The logger.|


---
##### M:GSoft.Dynamite.Caml.CamlBuilder.And(System.String,System.String)

 Creates CAML and with the specified left and right conditions. 

|Name | Description |
|-----|------|
|leftCondition: |The left condition.|
|Name | Description |
|-----|------|
|rightCondition: |The right condition.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.BeginsWith(System.String,System.String)

 Creates CAML begins with with the specified field reference and value. 

|Name | Description |
|-----|------|
|fieldRefElement: |The field reference element.|
|Name | Description |
|-----|------|
|valueElement: |The value element.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.Contains(System.String,System.String)

 Creates CAML contains with the specified field reference and value. 

|Name | Description |
|-----|------|
|fieldRefElement: |The field reference element.|
|Name | Description |
|-----|------|
|valueElement: |The value element.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.DateRangesOverlap(System.String,System.String)

 Creates CAML date ranges overlap with the specified field reference and value. 

|Name | Description |
|-----|------|
|fieldRefElement: |The field reference element.|
|Name | Description |
|-----|------|
|valueElement: |The value element.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.Equal(System.String,System.String)

 Creates CAML equal with the specified left and right conditions. 

|Name | Description |
|-----|------|
|leftCondition: |The left condition.|
|Name | Description |
|-----|------|
|rightCondition: |The right condition.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.FieldRef(System.String)

 Creates CAML field reference with the specified field name. 

|Name | Description |
|-----|------|
|fieldName: |Name of the field.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.FieldRef(System.String,GSoft.Dynamite.Caml.CamlEnums.SortType)

 Creates CAML field reference with the specified field name. 

|Name | Description |
|-----|------|
|fieldName: |Name of the field.|
|Name | Description |
|-----|------|
|sortType: |Type of the sort.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.GreaterThanOrEqual(System.String,System.String)

 Creates CAML greater than or equal with the specified left and right conditions. 

|Name | Description |
|-----|------|
|leftCondition: |The left condition.|
|Name | Description |
|-----|------|
|rightCondition: |The right condition.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.GroupBy(System.String)

 Creates CAML group by with the specified field reference. 

|Name | Description |
|-----|------|
|fieldRefElement: |The field reference element.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.GroupBy(System.String,System.Boolean)

 Creates CAML group by with the specified field reference. 

|Name | Description |
|-----|------|
|fieldRefElement: |The field reference element.|
|Name | Description |
|-----|------|
|collapse: |if set to `true` [collapse].|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.GreaterThan(System.String,System.String)

 Creates CAML greater than with the specified left and right conditions. 

|Name | Description |
|-----|------|
|leftCondition: |The left condition.|
|Name | Description |
|-----|------|
|rightCondition: |The right condition.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.IsContentType(Microsoft.SharePoint.SPContentTypeId)

 Creates a CAML query to determine whether [is content type] [the specified content type identifier]. 

|Name | Description |
|-----|------|
|contentTypeId: |The content type identifier.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.IsOrInheritsContentType(Microsoft.SharePoint.SPContentTypeId)

 Creates a CAML query to determine whether [is or inherits content type] [the specified content type identifier]. 

|Name | Description |
|-----|------|
|contentTypeId: |The content type identifier.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.IsNotNull(System.String)

 Creates CAML is null by with the specified field reference. 

|Name | Description |
|-----|------|
|fieldRefElement: |The field reference element.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.IsNull(System.String)

 Creates CAML is null by with the specified field reference. 

|Name | Description |
|-----|------|
|fieldRefElement: |The field reference element.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.LesserThanOrEqual(System.String,System.String)

 Creates CAML lesser than or equal by with the specified left and right conditions. 

|Name | Description |
|-----|------|
|leftCondition: |The left condition.|
|Name | Description |
|-----|------|
|rightCondition: |The right condition.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.SafeIdentifier(System.String)

 Creates CAML safe identifier by with the specified identifier value. 

|Name | Description |
|-----|------|
|identifier: |The identifier.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.List(System.Guid)

 Creates CAML lists by with the specified arguments. 

|Name | Description |
|-----|------|
|listId: |The list identifier.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.Lists(System.String)

 Creates CAML lists by with the specified arguments. 

|Name | Description |
|-----|------|
|listElements: |The list elements.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.Lists(System.String,System.Boolean)

 Creates CAML lists by with the specified arguments. 

|Name | Description |
|-----|------|
|listElements: |The list elements.|
|Name | Description |
|-----|------|
|includeHiddenLists: |if set to `true` [include hidden lists].|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.Lists(System.String,System.Int32)

 Creates CAML lists by with the specified arguments. 

|Name | Description |
|-----|------|
|listElements: |The list elements.|
|Name | Description |
|-----|------|
|maxListLimit: |The maximum list limit.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.Lists(System.String,System.String,System.Boolean)

 Creates CAML lists by with the specified arguments. 

|Name | Description |
|-----|------|
|listElements: |The list elements.|
|Name | Description |
|-----|------|
|serverTemplate: |The server template.|
|Name | Description |
|-----|------|
|includeHiddenLists: |if set to `true` [include hidden lists].|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.Lists(GSoft.Dynamite.Caml.CamlEnums.BaseType,System.String)

 Creates CAML lists by with the specified arguments. 

|Name | Description |
|-----|------|
|baseType: |Type of the base.|
|Name | Description |
|-----|------|
|listElements: |The list elements.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.Lists(GSoft.Dynamite.Caml.CamlEnums.BaseType,System.String,System.String)

 Creates CAML lists by with the specified arguments. 

|Name | Description |
|-----|------|
|baseType: |Type of the base.|
|Name | Description |
|-----|------|
|listElements: |The list elements.|
|Name | Description |
|-----|------|
|serverTemplate: |The server template.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.Lists(GSoft.Dynamite.Caml.CamlEnums.BaseType,System.String,System.String,System.Boolean)

 Creates CAML lists by with the specified arguments. 

|Name | Description |
|-----|------|
|baseType: |Type of the base.|
|Name | Description |
|-----|------|
|listElements: |The list elements.|
|Name | Description |
|-----|------|
|serverTemplate: |The server template.|
|Name | Description |
|-----|------|
|includeHiddenLists: |if set to `true` [include hidden lists].|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.Lists(GSoft.Dynamite.Caml.CamlEnums.BaseType,System.String,System.String,System.Boolean,System.Int32)

 Creates CAML lists by with the specified arguments. 

|Name | Description |
|-----|------|
|baseType: |Type of the base.|
|Name | Description |
|-----|------|
|listElements: |The list elements.|
|Name | Description |
|-----|------|
|serverTemplate: |The server template.|
|Name | Description |
|-----|------|
|includeHiddenLists: |if set to `true` [include hidden lists].|
|Name | Description |
|-----|------|
|maxListLimit: |The maximum list limit.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.WithIndex(System.Guid,System.String)

 Creates CAML with index than with the specified field ID and value. 

|Name | Description |
|-----|------|
|fieldId: |The field identifier.|
|Name | Description |
|-----|------|
|fieldValue: |The field value.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.LesserThan(System.String,System.String)

 Creates CAML lesser than by with the specified left and right conditions. 

|Name | Description |
|-----|------|
|leftCondition: |The left condition.|
|Name | Description |
|-----|------|
|rightCondition: |The right condition.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.Membership(GSoft.Dynamite.Caml.CamlEnums.MembershipType)

 Creates CAML membership by with the specified membership type and value. 

|Name | Description |
|-----|------|
|type: |The membership type.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.Membership(GSoft.Dynamite.Caml.CamlEnums.MembershipType,System.String)

 Creates CAML membership by with the specified membership type and value. 

|Name | Description |
|-----|------|
|type: |The membership type.|
|Name | Description |
|-----|------|
|value: |The value.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.NotEqual(System.String,System.String)

 Creates CAML not equal by with the specified left and right conditions. 

|Name | Description |
|-----|------|
|leftCondition: |The left condition.|
|Name | Description |
|-----|------|
|rightCondition: |The right condition.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.Now

 Return the now CAML value. 

Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.Or(System.String,System.String)

 Creates CAML or by with the specified left and right conditions. 

|Name | Description |
|-----|------|
|leftCondition: |The left condition.|
|Name | Description |
|-----|------|
|rightCondition: |The right condition.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.OrderBy(System.String)

 Creates CAML order by with the specified field references. 

|Name | Description |
|-----|------|
|fieldRefElements: |The field reference elements.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.OrderBy(System.Object[])

 Creates CAML order by with the specified arguments. 

|Name | Description |
|-----|------|
|arguments: |The query arguments.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.Value(System.String)

 Creates CAML value with the specified value. 

|Name | Description |
|-----|------|
|fieldValue: |The field value.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.Value(System.Int32)

 Creates CAML value with the specified value. 

|Name | Description |
|-----|------|
|fieldValue: |The field value.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.Value(System.DateTime)

 Creates CAML value with the specified value. 

|Name | Description |
|-----|------|
|fieldValue: |The field value.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.Value(System.Boolean)

 Creates CAML value with the specified value. 

|Name | Description |
|-----|------|
|fieldValue: |The field value.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.Value(System.String,System.String)

 Creates CAML value with the specified type and value. 

|Name | Description |
|-----|------|
|valueType: |Type of the value.|
|Name | Description |
|-----|------|
|fieldValue: |The field value.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.ViewFields(System.Object[])

 Creates CAML view fields with the specified fields. 

|Name | Description |
|-----|------|
|fields: |The fields.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.ViewFieldsForEntityType(System.Type)

 Creates CAML view fields with the specified entity type. 

|Name | Description |
|-----|------|
|entityType: |Type of the entity.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.Webs(GSoft.Dynamite.Caml.CamlEnums.QueryScope)

 Creates CAML webs with the specified scope. 

|Name | Description |
|-----|------|
|scope: |The scope.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.ProjectProperty(System.String)

 Creates CAML project property with the specified property name. 

|Name | Description |
|-----|------|
|propertyName: |Name of the property.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.ProjectProperty(System.String,System.String)

 Creates CAML project property with the specified property name and default value. 

|Name | Description |
|-----|------|
|propertyName: |Name of the property.|
|Name | Description |
|-----|------|
|defaultValue: |The default value.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.ProjectProperty(System.String,System.String,GSoft.Dynamite.Caml.CamlEnums.AutoHyperlinkType,System.Boolean,System.Boolean,System.Boolean,System.Boolean,GSoft.Dynamite.Caml.CamlEnums.UrlEncodingType)

 Creates CAML project property with the specified condition. 

|Name | Description |
|-----|------|
|propertyName: |Name of the property.|
|Name | Description |
|-----|------|
|defaultValue: |The default value.|
|Name | Description |
|-----|------|
|autoHyperlinkType: |Type of the automatic hyperlink.|
|Name | Description |
|-----|------|
|autoNewLine: |if set to `true` [automatic new line].|
|Name | Description |
|-----|------|
|expandXml: |if set to `true` [expand XML].|
|Name | Description |
|-----|------|
|htmlEncode: |if set to `true` [HTML encode].|
|Name | Description |
|-----|------|
|stripWhiteSpace: |if set to `true` [strip white space].|
|Name | Description |
|-----|------|
|urlEncodingType: |Type of the URL encoding.|
Returns:  A string representation of the CAML query. 



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.Where(System.String)

 Creates CAML where with the specified condition. 

|Name | Description |
|-----|------|
|condition: |The condition.|
Returns: A string representation of the CAML query.



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.Xml(System.String)

 Creates CAML XML with the specified condition. 

|Name | Description |
|-----|------|
|condition: |The condition.|
Returns: A string representation of the CAML query.



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.TermFilter(Microsoft.SharePoint.SPList,System.String,Microsoft.SharePoint.Taxonomy.Term,System.Boolean)

 Generates a CAML filter for a Taxonomy Term 

|Name | Description |
|-----|------|
|list: |The list over which the query will be done|
|Name | Description |
|-----|------|
|taxonomyFieldInternalName: |The name of the site column associated with the term set|
|Name | Description |
|-----|------|
|term: |Term to match for|
|Name | Description |
|-----|------|
|includeDescendants: |Whether the Term's child terms should be query hits as well|
Returns: A string representation of the CAML query.



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.TermFilter(Microsoft.SharePoint.SPList,System.String,System.Collections.Generic.IList{Microsoft.SharePoint.Taxonomy.Term},System.Boolean)

 Generates a CAML filter for a Taxonomy Term 

|Name | Description |
|-----|------|
|list: |The list over which the query will be done|
|Name | Description |
|-----|------|
|taxonomyFieldInternalName: |The name of the site column associated with the term set|
|Name | Description |
|-----|------|
|terms: |List of terms for why we want to match in an OR fashion|
|Name | Description |
|-----|------|
|includeDescendants: |Whether the Term's child terms should be query hits as well|
Returns: A string representation of the CAML query.



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.TermFilter(Microsoft.SharePoint.SPList,System.String,System.String,System.String,System.Boolean)

 Generates a CAML filter for a Taxonomy Term from the site-collection-reserved term store group 

|Name | Description |
|-----|------|
|list: |The list over which the query will be done|
|Name | Description |
|-----|------|
|taxonomyFieldInternalName: |The name of the site column associated with the term set|
|Name | Description |
|-----|------|
|termSetName: |Name of the term set|
|Name | Description |
|-----|------|
|termLabel: |Label by which to find the term (dupes not supported)|
|Name | Description |
|-----|------|
|includeDescendants: |Whether the Term's child terms should be query hits as well|
Returns: A string representation of the CAML query.



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.TermFilter(Microsoft.SharePoint.SPList,System.String,System.String,System.String,System.String,System.Boolean)

 Generates a CAML filter for a Taxonomy Term in a global farm term store group 

|Name | Description |
|-----|------|
|list: |The list over which the query will be done|
|Name | Description |
|-----|------|
|taxonomyFieldInternalName: |The name of the site column associated with the term set|
|Name | Description |
|-----|------|
|termStoreGroupName: |Name of the global farm term store group|
|Name | Description |
|-----|------|
|termSetName: |Name of the term set|
|Name | Description |
|-----|------|
|termLabel: |Label by which to find the term (dupes not supported)|
|Name | Description |
|-----|------|
|includeDescendants: |Whether the Term's child terms should be query hits as well|
Returns: A string representation of the CAML query.



---
##### M:GSoft.Dynamite.Caml.CamlBuilder.TermFilter(Microsoft.SharePoint.SPList,System.String,System.Guid,System.Boolean)

 Generates a CAML filter for a Taxonomy Term in a global farm term store group 

|Name | Description |
|-----|------|
|list: |The list over which the query will be done|
|Name | Description |
|-----|------|
|taxonomyFieldInternalName: |The name of the site column associated with the term set|
|Name | Description |
|-----|------|
|termId: |ID by which to find the term (dupes not supported)|
|Name | Description |
|-----|------|
|includeDescendants: |Whether the Term's child terms should be query hits as well|
Returns: A string representation of the CAML query.



---
# T:GSoft.Dynamite.Caml.CamlConstants

 Constant values used in CAML queries. 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.And

 The and CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.AutoHyperLink

 The automatic hyper link CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.AutoHyperLinkNoEncoding

 The automatic hyper link no encoding CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.AutoNewLine

 The automatic new line CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.BeginsWith

 The begins with CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.Boolean

 The boolean CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.Collapse

 The collapse CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.Contains

 The contains CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.CurrentUserGroups

 The current user groups CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.DateRangesOverlap

 The date ranges overlap CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.DateTime

 The date time CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.Default

 The default CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.Equal

 The equal CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.FieldRef

 The field reference CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.GreaterThanOrEqual

 The greater than or equal CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.GroupBy

 The group by CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.GreaterThan

 The greater than CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.HTMLEncode

 The HTML encode CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.Integer

 The integer CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.IsNotNull

 The is not null CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.IsNull

 The is null CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.LesserThanOrEqual

 The lesser than or equal CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.List

 The list CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.Lists

 The lists CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.LesserThan

 The lesser than CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.Membership

 The membership CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.Name

 The name CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.NotEqual

 The not equal CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.Or

 The or CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.OrderBy

 The order by CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.ProjectProperty

 The project property CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.Query

 The query CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.Scope

 The scope CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.Select

 The select CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.SPGroup

 The SharePoint group CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.SPWebAllUsers

 The SharePoint web all users CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.SPWebGroups

 The SharePoint web groups CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.SPWebUsers

 The SharePoint web users CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.StripWhitespace

 The strip whitespace CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.Text

 The text CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.Type

 The type CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.UrlEncode

 The URL encode CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.UrlEncodeAsUrl

 The URL encode as URL CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.Value

 The value CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.ViewFields

 The view fields CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.Webs

 The webs CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.Where

 The where CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.WithIndex

 The with index CAML constant 



---
##### F:GSoft.Dynamite.Caml.CamlConstants.Xml

 The XML CAML constant 



---
# T:GSoft.Dynamite.Caml.CamlEnums

 Enumerables used in CAML queries. 



---
# T:GSoft.Dynamite.Caml.CamlEnums.SortType

 Sort type. 



---
##### F:GSoft.Dynamite.Caml.CamlEnums.SortType.Ascending

 The ascending sort type 



---
##### F:GSoft.Dynamite.Caml.CamlEnums.SortType.Descending

 The descending sort type 



---
# T:GSoft.Dynamite.Caml.CamlEnums.MembershipType

 Membership type. 



---
##### F:GSoft.Dynamite.Caml.CamlEnums.MembershipType.SPWebAllUsers

 The SharePoint web all users membership type 



---
##### F:GSoft.Dynamite.Caml.CamlEnums.MembershipType.SPGroup

 The SharePoint group membership type 



---
##### F:GSoft.Dynamite.Caml.CamlEnums.MembershipType.SPWebGroups

 The SharePoint web groups membership type 



---
##### F:GSoft.Dynamite.Caml.CamlEnums.MembershipType.CurrentUserGroups

 The SharePoint current user groups membership type 



---
##### F:GSoft.Dynamite.Caml.CamlEnums.MembershipType.SPWebUsers

 The SharePoint web users membership type 



---
# T:GSoft.Dynamite.Caml.CamlEnums.BaseType

 Base type. 



---
##### F:GSoft.Dynamite.Caml.CamlEnums.BaseType.GenericList

 The generic list base type 



---
##### F:GSoft.Dynamite.Caml.CamlEnums.BaseType.DocumentLibrary

 The document library base type 



---
##### F:GSoft.Dynamite.Caml.CamlEnums.BaseType.DiscussionForum

 The discussion forum base type 



---
##### F:GSoft.Dynamite.Caml.CamlEnums.BaseType.VoteOrSurvey

 The vote or survey base type 



---
##### F:GSoft.Dynamite.Caml.CamlEnums.BaseType.IssuesList

 The issues list base type 



---
# T:GSoft.Dynamite.Caml.CamlEnums.QueryScope

 Query scope. 



---
##### F:GSoft.Dynamite.Caml.CamlEnums.QueryScope.WebOnly

 The web only query scope 



---
##### F:GSoft.Dynamite.Caml.CamlEnums.QueryScope.Recursive

 The recursive query scope 



---
##### F:GSoft.Dynamite.Caml.CamlEnums.QueryScope.SiteCollection

 The site collection query scope 



---
# T:GSoft.Dynamite.Caml.CamlEnums.AutoHyperlinkType

 Auto hyperlink type. 



---
##### F:GSoft.Dynamite.Caml.CamlEnums.AutoHyperlinkType.None

 The none auto hyperlink type 



---
##### F:GSoft.Dynamite.Caml.CamlEnums.AutoHyperlinkType.Plain

 The plain auto hyperlink type 



---
##### F:GSoft.Dynamite.Caml.CamlEnums.AutoHyperlinkType.HTMLEncoded

 The HTML encoded auto hyperlink type 



---
# T:GSoft.Dynamite.Caml.CamlEnums.UrlEncodingType

 URL encoding type. 



---
##### F:GSoft.Dynamite.Caml.CamlEnums.UrlEncodingType.None

 The none URL encoding type 



---
##### F:GSoft.Dynamite.Caml.CamlEnums.UrlEncodingType.Standard

 The standard URL encoding type 



---
##### F:GSoft.Dynamite.Caml.CamlEnums.UrlEncodingType.EncodeAsUrl

 The encode as URL URL encoding type 



---
# T:GSoft.Dynamite.Caml.CamlUtils

 CAML utility methods. 



---
##### M:GSoft.Dynamite.Caml.CamlUtils.TrimIfNotNullOrEmpty(System.String)

 Trimming utility for rich text content returned from SPQueries 

|Name | Description |
|-----|------|
|toTrim: |The content to trim|
Returns: The trimmed string



---
# T:GSoft.Dynamite.Monitoring.AggregateTimeTracker

 Aggregate time tracking utility 



---
# T:GSoft.Dynamite.Monitoring.IAggregateTimeTracker

 Aggregate time tracking utility 



---
##### M:GSoft.Dynamite.Monitoring.IAggregateTimeTracker.GetAggregateTimeSpentForKey(System.String)

 Fetches the total time spent in code segments that were timed using the specified key 

|Name | Description |
|-----|------|
|key: |The key that was used to track time|
Returns: The sum time span



---
##### M:GSoft.Dynamite.Monitoring.IAggregateTimeTracker.AddTimeSpanToAggregateTimeSpentForKey(System.String,System.TimeSpan)

 Adds time to the total for the specified key 

|Name | Description |
|-----|------|
|key: |The key of the timings aggregate|
|Name | Description |
|-----|------|
|timeSpan: |The time spent that must be added|


---
##### M:GSoft.Dynamite.Monitoring.IAggregateTimeTracker.BeginTimeTrackerScope(System.String)

 Starts a time tracking scope 

|Name | Description |
|-----|------|
|key: |The aggregate timings key|
Returns: The disposable timing scope



---
##### M:GSoft.Dynamite.Monitoring.AggregateTimeTracker.#ctor(GSoft.Dynamite.Logging.ILogger)

 Summing Time Tracker 

|Name | Description |
|-----|------|
|log: |The logging utility|


---
##### M:GSoft.Dynamite.Monitoring.AggregateTimeTracker.GetAggregateTimeSpentForKey(System.String)

 Fetches the total time spent in code segments that were timed using the specified key 

|Name | Description |
|-----|------|
|key: |The key that was used to track time|
Returns: The sum time span



---
##### M:GSoft.Dynamite.Monitoring.AggregateTimeTracker.AddTimeSpanToAggregateTimeSpentForKey(System.String,System.TimeSpan)

 Adds time to the total for the specified key 

|Name | Description |
|-----|------|
|key: |The key of the timings aggregate|
|Name | Description |
|-----|------|
|timeSpan: |The time spent that must be added|


---
##### M:GSoft.Dynamite.Monitoring.AggregateTimeTracker.BeginTimeTrackerScope(System.String)

 Starts a time tracking scope 

|Name | Description |
|-----|------|
|key: |The aggregate timings key|
Returns: The disposable timing scope



---
# T:GSoft.Dynamite.Monitoring.TimeTrackerScope

 Time tracking scope 



---
##### M:GSoft.Dynamite.Monitoring.TimeTrackerScope.#ctor(System.String,GSoft.Dynamite.Monitoring.IAggregateTimeTracker)

 Starts a time profiling scope for the specified key. 

|Name | Description |
|-----|------|
|aggregateKey: |The key of the time aggregate we should be adding to while profiling|
|Name | Description |
|-----|------|
|parentAggregator: |The parent time aggregator|


---
##### M:GSoft.Dynamite.Monitoring.TimeTrackerScope.Dispose

 Stops time tracking for the scope 



---
##### M:GSoft.Dynamite.Monitoring.TimeTrackerScope.Dispose(System.Boolean)

 Stops time tracking for the scope 

|Name | Description |
|-----|------|
|cleanupBothManagedAndNative: |Time tracker is stopped, regardless of this parameter's value.|


---
# T:GSoft.Dynamite.Security.FolderRoles

 Defines the roles that must be set to a specific folder 



---
# T:GSoft.Dynamite.Security.ObjectRoles

 The object roles. 



---
# T:GSoft.Dynamite.Security.IObjectRoles

 The ObjectRoles interface. 



---
##### P:GSoft.Dynamite.Security.IObjectRoles.SecurableObjectLocation

 Gets or sets the securable object location. 



---
##### P:GSoft.Dynamite.Security.IObjectRoles.GroupRolePairs

 Gets the group role pairs. 



---
##### P:GSoft.Dynamite.Security.IObjectRoles.ShouldCopyParentRolesWhenBreakingInheritance

 The the group role pairs get applied to the target, permissions inheritance will be broken. At that point, you have the choice to copy the parent's roles (so that permissions will simply be added) or to completely wipe the permissions on the target (breaking inheritance without parent role copies) 



---
##### P:GSoft.Dynamite.Security.IObjectRoles.Target

 Gets the target. 



---
##### M:GSoft.Dynamite.Security.ObjectRoles.#ctor(System.Boolean)

 Abstract base constructor 

|Name | Description |
|-----|------|
|shouldCopyParentRolesWhenBreakingInheritance: |Whether roles should be copied when inheritance is broken|


---
##### P:GSoft.Dynamite.Security.ObjectRoles.SecurableObjectLocation

 Gets or sets the securable object url. 



---
##### P:GSoft.Dynamite.Security.ObjectRoles.GroupRolePairs

 The list of pair group and role. 



---
##### P:GSoft.Dynamite.Security.ObjectRoles.ShouldCopyParentRolesWhenBreakingInheritance

 The the group role pairs get applied to the target, permissions inheritance will be broken. At that point, you have the choice to copy the parent's roles (so that permissions will simply be added) or to completely wipe the permissions on the target (breaking inheritance without parent role copies) 



---
##### P:GSoft.Dynamite.Security.ObjectRoles.Target

 Gets the target. 



---
##### P:GSoft.Dynamite.Security.ObjectRoles.Web

 Gets or sets the web. 



---
##### M:GSoft.Dynamite.Security.FolderRoles.#ctor(Microsoft.SharePoint.SPWeb,System.String,System.Collections.Generic.IEnumerable{GSoft.Dynamite.Security.GroupRolePair},System.Boolean)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Security.FolderRoles]] class. 

|Name | Description |
|-----|------|
|web: | The web. |
|Name | Description |
|-----|------|
|folder: | The folder. |
|Name | Description |
|-----|------|
|groupRolePairs: | The group Role Pair. |
|Name | Description |
|-----|------|
|shouldCopyParentRolesWhenBreakingInheritance: |Whether roles should be copied when inheritance is broken|


---
##### P:GSoft.Dynamite.Security.FolderRoles.Target

 Gets the target. 



---
# T:GSoft.Dynamite.Security.GroupRolePair

 Represents a security group and its role definition 



---
##### M:GSoft.Dynamite.Security.GroupRolePair.#ctor(Microsoft.SharePoint.SPWeb,System.String,System.String)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Security.GroupRolePair]] class. 

|Name | Description |
|-----|------|
|web: | The web. |
|Name | Description |
|-----|------|
|groupName: | The group name. |
|Name | Description |
|-----|------|
|roleDefinition: | The role definition. |


---
##### M:GSoft.Dynamite.Security.GroupRolePair.#ctor(Microsoft.SharePoint.SPWeb,System.String)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Security.GroupRolePair]] class with the group name only. 

|Name | Description |
|-----|------|
|web: | The web. |
|Name | Description |
|-----|------|
|groupName: | The group name. |


---
##### P:GSoft.Dynamite.Security.GroupRolePair.Principal

 Gets the principal. 



---
##### P:GSoft.Dynamite.Security.GroupRolePair.RoleDefinition

 Gets the role definition. 



---
# T:GSoft.Dynamite.Security.ISecurityConfigurator

 Simple entry point for security configuration on your site collection 



---
##### M:GSoft.Dynamite.Security.ISecurityConfigurator.ConfigureSiteSecurity(Microsoft.SharePoint.SPSite)

 Apply special permissions throughout site hierarchy 

|Name | Description |
|-----|------|
|site: |Site collection|


---
# T:GSoft.Dynamite.Security.ISecurityHelper

 Helper for managing Role-based security. 



---
##### M:GSoft.Dynamite.Security.ISecurityHelper.AddRole(Microsoft.SharePoint.SPListItem,Microsoft.SharePoint.SPPrincipal,Microsoft.SharePoint.SPRoleType)

 Adds the role. 

|Name | Description |
|-----|------|
|listItem: |The list item.|
|Name | Description |
|-----|------|
|principal: |The principal.|
|Name | Description |
|-----|------|
|roleType: |Type of the role.|


---
##### M:GSoft.Dynamite.Security.ISecurityHelper.AddRole(Microsoft.SharePoint.SPList,Microsoft.SharePoint.SPPrincipal,Microsoft.SharePoint.SPRoleType)

 Adds the role. 

|Name | Description |
|-----|------|
|list: |The list to add the role to.|
|Name | Description |
|-----|------|
|principal: |The principal.|
|Name | Description |
|-----|------|
|roleType: |Type of the role.|


---
##### M:GSoft.Dynamite.Security.ISecurityHelper.AddRole(Microsoft.SharePoint.SPWeb,Microsoft.SharePoint.SPPrincipal,Microsoft.SharePoint.SPRoleType)

 Adds the role. 

|Name | Description |
|-----|------|
|web: |The web to add the role to.|
|Name | Description |
|-----|------|
|principal: |The principal.|
|Name | Description |
|-----|------|
|roleType: |Type of the role.|


---
##### M:GSoft.Dynamite.Security.ISecurityHelper.AddRole(Microsoft.SharePoint.SPListItem,Microsoft.SharePoint.SPPrincipal,System.String)

 Adds the role. 

|Name | Description |
|-----|------|
|listItem: |The list item.|
|Name | Description |
|-----|------|
|principal: |The principal.|
|Name | Description |
|-----|------|
|roleDefinitionName: |Name of the role.|


---
##### M:GSoft.Dynamite.Security.ISecurityHelper.AddRole(Microsoft.SharePoint.SPList,Microsoft.SharePoint.SPPrincipal,System.String)

 Adds the role. 

|Name | Description |
|-----|------|
|list: |The list to add the role to.|
|Name | Description |
|-----|------|
|principal: |The principal.|
|Name | Description |
|-----|------|
|roleDefinitionName: |Name of the role.|


---
##### M:GSoft.Dynamite.Security.ISecurityHelper.AddRole(Microsoft.SharePoint.SPWeb,Microsoft.SharePoint.SPPrincipal,System.String)

 Adds the role. 

|Name | Description |
|-----|------|
|web: |The web to add the role to.|
|Name | Description |
|-----|------|
|principal: |The principal.|
|Name | Description |
|-----|------|
|roleDefinitionName: |Name of the role.|


---
##### M:GSoft.Dynamite.Security.ISecurityHelper.RemoveRole(Microsoft.SharePoint.SPSecurableObject,Microsoft.SharePoint.SPPrincipal,Microsoft.SharePoint.SPRoleType)

 Removes the role. 

|Name | Description |
|-----|------|
|target: |The target.|
|Name | Description |
|-----|------|
|principal: |The principal.|
|Name | Description |
|-----|------|
|roleType: |Type of the role.|


---
##### M:GSoft.Dynamite.Security.ISecurityHelper.RemoveAllRoles(Microsoft.SharePoint.SPSecurableObject,Microsoft.SharePoint.SPPrincipal)

 Remove all roles the principal has on the target 

|Name | Description |
|-----|------|
|target: |The securable object|
|Name | Description |
|-----|------|
|principal: |The security principal|


---
##### M:GSoft.Dynamite.Security.ISecurityHelper.GetRoleDefinitionByRoleType(Microsoft.SharePoint.SPWeb,Microsoft.SharePoint.SPRoleType)

 Find a role definition by its role type 

|Name | Description |
|-----|------|
|web: |The web|
|Name | Description |
|-----|------|
|roleType: |The role type|
Returns: The role definition



---
##### M:GSoft.Dynamite.Security.ISecurityHelper.CopyRoleToItem(Microsoft.SharePoint.SPSecurableObject,Microsoft.SharePoint.SPListItem)

 Method to copy all roleAssignment from one item to the other. It completely override all permission in the target. 

|Name | Description |
|-----|------|
|source: |The reference ListItem or other securable object|
|Name | Description |
|-----|------|
|target: |The destination ListItem to modify exactly like the source|


---
##### M:GSoft.Dynamite.Security.ISecurityHelper.IsCurrentUserVisitor

 Checks if the user is member of the visitors group and also makes sure the user can't edit the current list item. 

Returns: True is member of visitor's group and can't edit current list item, false otherwise.



---
##### M:GSoft.Dynamite.Security.ISecurityHelper.CanCurrentUserContribute

 Checks if the user is member of the members group. 

Returns: True of part of site's associated member group, false otherwise.



---
##### M:GSoft.Dynamite.Security.ISecurityHelper.CanCurrentUserApprove

 Checks if the user is member of the approvers group 

Returns: True of part of site's associated owners group, false otherwise.



---
##### M:GSoft.Dynamite.Security.ISecurityHelper.DoesCurrentUserHaveFullControl

 Checks if the user is member of the members group. 

Returns: True is member of visitor's group and can't edit current list item, false otherwise.



---
# T:GSoft.Dynamite.Security.ISecurityMappings

 The Security mapping interface 



---
##### M:GSoft.Dynamite.Security.ISecurityMappings.PermissionsToApply(Microsoft.SharePoint.SPWeb)

 The get principal role pairs. 

|Name | Description |
|-----|------|
|web: |The current web|
Returns:  The collection of [[|T:GSoft.Dynamite.Security.IObjectRoles]]. 



---
# T:GSoft.Dynamite.Security.ItemRoles

 Defines the roles that must be set to a specific list 



---
##### M:GSoft.Dynamite.Security.ItemRoles.#ctor(Microsoft.SharePoint.SPWeb,GSoft.Dynamite.Repositories.IItemLocator,System.String,System.String,System.Collections.Generic.IEnumerable{GSoft.Dynamite.Security.GroupRolePair},System.Boolean)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Security.ListRoles]] class. 

|Name | Description |
|-----|------|
|web: | The web. |
|Name | Description |
|-----|------|
|itemLocator: | The item locator. |
|Name | Description |
|-----|------|
|listLocation: | The list url. |
|Name | Description |
|-----|------|
|itemName: | The item Name. |
|Name | Description |
|-----|------|
|groupRolePairs: | The group Role Pairs. |
|Name | Description |
|-----|------|
|shouldCopyParentRolesWhenBreakingInheritance: |Whether roles should be copied when inheritance is broken|


---
##### P:GSoft.Dynamite.Security.ItemRoles.Target

 Gets the target. 



---
# T:GSoft.Dynamite.Security.IUserHelper

 SharePoint User Helper 



---
##### M:GSoft.Dynamite.Security.IUserHelper.GetUserSharePointGroups(Microsoft.SharePoint.SPWeb,System.String)

 Get user SharePoint groups membership (bypass AD groups in SharePoint groups) 

|Name | Description |
|-----|------|
|web: |The web.|
|Name | Description |
|-----|------|
|userName: |The user name.|
Returns: List of groups.



---
# T:GSoft.Dynamite.Security.ListRoles

 Defines the roles that must be set to a specific list 



---
##### M:GSoft.Dynamite.Security.ListRoles.#ctor(Microsoft.SharePoint.SPWeb,GSoft.Dynamite.Lists.IListLocator,System.String,System.Collections.Generic.IEnumerable{GSoft.Dynamite.Security.GroupRolePair},System.Boolean)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Security.ListRoles]] class. 

|Name | Description |
|-----|------|
|web: | The web. |
|Name | Description |
|-----|------|
|listLocator: | The list Locator. |
|Name | Description |
|-----|------|
|list: | The list. |
|Name | Description |
|-----|------|
|groupRolePairs: | The group Role Pairs. |
|Name | Description |
|-----|------|
|shouldCopyParentRolesWhenBreakingInheritance: |Whether roles should be copied when inheritance is broken|


---
##### P:GSoft.Dynamite.Security.ListRoles.Target

 Gets the target. 



---
# T:GSoft.Dynamite.Security.ReadSecurity

 The read security. 



---
##### F:GSoft.Dynamite.Security.ReadSecurity.AllItems

 The user can read all items in the list 



---
##### F:GSoft.Dynamite.Security.ReadSecurity.OnlyTheirOwn

 The user can only read its own items in the list 



---
# T:GSoft.Dynamite.Security.SecurityConstants

The security constants.



---
##### F:GSoft.Dynamite.Security.SecurityConstants.Approve

 The approve permission. 



---
##### F:GSoft.Dynamite.Security.SecurityConstants.Contribute

 The contribute permission. 



---
##### F:GSoft.Dynamite.Security.SecurityConstants.Read

 The read permission. 



---
##### F:GSoft.Dynamite.Security.SecurityConstants.Full

 The full. 



---
# T:GSoft.Dynamite.Security.WriteSecurity

 The write security. 



---
##### F:GSoft.Dynamite.Security.WriteSecurity.AllItems

 The user can edit all items in the list 



---
##### F:GSoft.Dynamite.Security.WriteSecurity.OnlyTheirOwn

 The user can only edit its own items in the list 



---
##### F:GSoft.Dynamite.Security.WriteSecurity.None

 The user cannot edit any item in the list 



---
# T:GSoft.Dynamite.Serializers.IXmlHelper

 Helper to work with Xml 



---
##### M:GSoft.Dynamite.Serializers.IXmlHelper.CreateXmlElementInnerTextFromString(System.String)

 Method to create a XmlElement from a string. We put the string in the InnerText because the SharePoint API only reads that property 

|Name | Description |
|-----|------|
|xml: |The xml content|
Returns: An XmlElement if the xml was parsed.



---
# T:GSoft.Dynamite.ServiceLocator.AppDomainContainers

 Maintains AppDomain-wide root containers that automatically scan the GAC for `Autofac` dependency injection modules that derive from the Module `Autofac` base class. 



> Only the GAC_MSIL folder of the .NET 3.5 GAC (c:\windows\assembly) is scanned. 



---
##### F:GSoft.Dynamite.ServiceLocator.AppDomainContainers.AppDomainContainersCollection

 Dictionary of singleton instances that allows us to refer to the application root containers 



---
##### M:GSoft.Dynamite.ServiceLocator.AppDomainContainers.CurrentContainer(System.String,System.Func{System.String,System.Boolean})

 The current container. 

|Name | Description |
|-----|------|
|appRootNamespace: | The app root namespace. |
|Name | Description |
|-----|------|
|assemblyFileNameMatcher: | The assembly file name matcher. |
Returns:  The [[|T:Autofac.IContainer]]. 



---
# T:GSoft.Dynamite.Binding.BindingType

 The type of binding used in a bound Property. 



---
##### F:GSoft.Dynamite.Binding.BindingType.Bidirectional

 The binding is bidirectional, both when reading and writing. 



---
##### F:GSoft.Dynamite.Binding.BindingType.ReadOnly

 The binding will only read from the source. 



---
##### F:GSoft.Dynamite.Binding.BindingType.WriteOnly

 The binding will only write the value to the destination. 



---
# T:GSoft.Dynamite.Binding.RequiredType

 The Requirement status of a field 



---
##### F:GSoft.Dynamite.Binding.RequiredType.Inherit

 Inherit its value from the Field Definition 



---
##### F:GSoft.Dynamite.Binding.RequiredType.Required

 The FieldLink in the Content type is required 



---
##### F:GSoft.Dynamite.Binding.RequiredType.NotRequired

 The FieldLink in the Content Type is not required 



---
# T:GSoft.Dynamite.Binding.PropertyAttribute

 A property attribute that defines binding behavior. 



---
##### M:GSoft.Dynamite.Binding.PropertyAttribute.#ctor

 Initializes a new instance of the [[|T:GSoft.Dynamite.Binding.PropertyAttribute]] class. 



---
##### M:GSoft.Dynamite.Binding.PropertyAttribute.#ctor(System.String)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Binding.PropertyAttribute]] class. 

|Name | Description |
|-----|------|
|propertyName: |Name of the property.|


---
##### M:GSoft.Dynamite.Binding.PropertyAttribute.#ctor(System.String,System.Boolean)

Initializes a new instance of the [[|T:GSoft.Dynamite.Binding.PropertyAttribute]] class.

|Name | Description |
|-----|------|
|propertyName: |Name of the property.|
|Name | Description |
|-----|------|
|isLookupId: |The is Lookup.|


---
##### P:GSoft.Dynamite.Binding.PropertyAttribute.PropertyName

 Gets the name of the property. 



---
##### P:GSoft.Dynamite.Binding.PropertyAttribute.BindingType

 Gets or sets the type of the binding. By default, a binding is Bidirectional. 



---
##### P:GSoft.Dynamite.Binding.PropertyAttribute.IsLookupId

Gets a value indicating whether is lookup.



---
# T:GSoft.Dynamite.Fields.Constants.BuiltInFields

 Site columns constants for built-in (OOTB) content types 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.TitleName

 Title field internal name 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.TitleLinkName

 Linked to item with edit menu 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.TitleLinkNoMenuName

 Linked to item with no edit menu 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.FileRefName

 FileRef (i.e. File Url) field internal name 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.FileLeafRefName

 FileLeafRef (i.e. DocumentName) field internal name 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.UrlName

 The URL field internal name 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.ContentTypeName

 ContentType field internal name 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.ContentTypeIdName

 ContentTypeId field internal name 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.TaxCatchAllName

 TaxCatchAll field name. 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.TaxCatchAllLabelName

 TaxCatchAllLabel field name. 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.AssignedToName

 The assigned to field name 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.PercentCompleteName

 The percent complete field name 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.PredecessorsName

 The predecessors field name 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.PriorityName

 The priority field name 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.TaskStatusName

 The task status field name 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.HomePhoneName

 The home phone field name 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.WorkFaxName

 The work fax field name 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.WorkAddressName

 The work address field name 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.WorkCountryName

 The work country field name 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.WorkCityName

 The work city field name 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.WorkStateName

 The work state field name 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.WorkZipName

 The work zip field name 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.WebpageName

 The web page field name 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.CommentsName

 The comments field name 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.DepartmentName

 The department field name 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.RoleName

 The role field name 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.RelatedItemsName

 The related items field name 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.DisplayOrderName

 The display order field name 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.MasterPageUrlName

 The master page URL field name 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.ThemeUrlName

 The theme URL field name 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.ImageUrlName

 The image URL field name 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.FontSchemeUrlName

 The font scheme URL field name 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.EnterpriseKeywordsName

 The enterprise keywords field name 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.CellphoneName

 The cell phone field name 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.FullNameName

 The full name field name 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.EmailName

 The email field name 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.FirstNameName

 The first name field name 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.WorkPhoneName

 The work phone field name 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.JobTitleName

 The job title field name 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.CompanyName

 The company field name 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.PublishedLinksUrlName

 PublishingLinks list : the url of the publishing link 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.AuthorName

 Author : The creator of the item 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.CreatedName

 Created : The date of creation of the item 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.EditorName

 Editor : The latest modifier of the item 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.ModifiedName

 Modified : The date of the last modification 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.BodyName

 Body: Note field containing rich text. 



---
##### F:GSoft.Dynamite.Fields.Constants.BuiltInFields.ExpiresName

 Expires: Date and time field for content expiration. 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.Title

 Title field info (OOTB type = Text) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.TitleLink

 Title linked to item with edit menu (OOTB type = Computed) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.TitleLinkNoMenu

 Title linked to item with no edit menu (OOTB type = Computed) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.FileRef

 FileRef (i.e. File Url Path) field info (OOTB type = Lookup) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.FileLeafRef

 FileLeafRef (i.e. Document Name) field info (OOTB type = File) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.ContentType

 ContentType field info (OOTB type = Computed) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.ContentTypeId

 ContentTypeId field info (OOTB type = ContentTypeId) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.Url

 URL field info (OOTB type = URL) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.TaxCatchAll

 TaxCatchAll field info (OOTB type = LookupMulti) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.TaxCatchAllLabel

 TaxCatchAllLabel field info (OOTB type = LookupMulti) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.AssignedTo

 The assigned to field info (OOTB type = User) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.PercentComplete

 The percent complete field info (OOTB type = Number, Min = 0, Max = 1, Percentage = TRUE) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.Predecessors

 The predecessors field info (OOTB type = LookupMulti) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.Priority

 The priority field info (OOTB type = Choice) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.TaskStatus

 The task status field info (OOTB type = Choice) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.HomePhone

 The home phone field info (OOTB type = Text) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.WorkFax

 The work fax field info (OOTB type = Text) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.WorkAddress

 The work address field info (OOTB type = Note) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.WorkCountry

 The work country field info (OOTB type = Text) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.WorkCity

 The work city field info (OOTB type = Text) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.WorkState

 The work state field info (OOTB type = Text) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.WorkZip

 The work zip field info (OOTB type = Text) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.Webpage

 The web page field info (OOTB type = URL) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.Comments

 The comments field info (OOTB type = Note) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.Department

 The department field info (OOTB type = Text) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.Role

 The role field info (OOTB type = Text) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.RelatedItems

 The related items field info (OOTB type = RelatedItems) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.DisplayOrder

 The display order field info - used in composed looks (OOTB type = Number) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.MasterPageUrl

 The master page URL field info (OOTB type = URL) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.ThemeUrl

 The theme URL field info (OOTB type = URL) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.ImageUrl

 The image URL field info (OOTB type = URL) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.FontSchemeUrl

 The font scheme URL field info (OOTB type = URL) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.EnterpriseKeywords

 The enterprise keywords field info (OOTB type = TaxonomyMulti) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.Cellphone

 The cell phone (OOTB type = Text) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.FullName

 The full name (OOTB type = Text) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.Email

 The email (OOTB type = Text) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.FirstName

 The first name (OOTB type = Text) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.WorkPhone

 The work phone (OOTB type = Text) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.JobTitle

 The job title (OOTB type = Text) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.Company

 The company (OOTB type = Text) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.CreatedBy

 The Author (OOTB type = User) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.Created

 The Created date (OOTB type = DateTime) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.ModifiedBy

 The Editor (OOTB type = User) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.Modified

 The Modified date (OOTB type = DateTime) 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.Body

 The body note field. 



---
##### P:GSoft.Dynamite.Fields.Constants.BuiltInFields.Expires

 The content expiration date time field. 



---
# T:GSoft.Dynamite.Cache.CacheHelper

 General-purpose cache that applies to visitors only 



---
# T:GSoft.Dynamite.Cache.ICacheHelper

 General-purpose cache that applies to visitors only 



---
##### M:GSoft.Dynamite.Cache.ICacheHelper.Get``1(System.Func{``0},GSoft.Dynamite.Cache.ICacheKey,System.Int32)

 Generic method to place values into cache. The cache key should discriminate between language and encode the user's security groups (so that members of the same group(s) feed off a common cache). Current request's LCID used to distinguish cache between both languages. If the method invocation returns NULL, then a NULL result will be cached and returned until cache expiration. 

# T

Generic type of the return value

---
|Name | Description |
|-----|------|
|methodToInvoke: |Function to get values|
|Name | Description |
|-----|------|
|key: |Cache key|
|Name | Description |
|-----|------|
|expirationInSeconds: |Expiration of the cache in seconds|
Returns: Return value of the function



---
##### M:GSoft.Dynamite.Cache.ICacheHelper.Get``1(System.Func{``0},GSoft.Dynamite.Cache.ICacheKey,System.Int32,System.Int32)

 Generic method to place values into cache. The cache key should discriminate between language and encode the user's security groups (so that members of the same group(s) feed off a common cache). If the method invocation returns NULL, then a NULL result will be cached and returned until cache expiration. 

# T

Generic type of the return value

---
|Name | Description |
|-----|------|
|methodToInvoke: |Function to get values|
|Name | Description |
|-----|------|
|key: |Cache key|
|Name | Description |
|-----|------|
|expirationInSeconds: |Expiration of the cache in seconds|
|Name | Description |
|-----|------|
|currentUserLCID: |Language code for the current request|
Returns: Return value of the function



---
##### M:GSoft.Dynamite.Cache.ICacheHelper.Get``1(System.Func{``0},GSoft.Dynamite.Cache.ICacheKey,System.Int32,System.Int32,System.Boolean)

 Generic method to place values into cache. The cache key should discriminate between language and encode the user's security groups (so that members of the same group(s) feed off a common cache). 

# T

Generic type of the return value

---
|Name | Description |
|-----|------|
|methodToInvoke: |Function to get values|
|Name | Description |
|-----|------|
|key: |Cache key|
|Name | Description |
|-----|------|
|expirationInSeconds: |Expiration of the cache in seconds|
|Name | Description |
|-----|------|
|currentUserLCID: |Language code for the current request|
|Name | Description |
|-----|------|
|isNullValueAllowedInCache: |Whether null values should be cached or not|
Returns: Return value of the function



---
##### M:GSoft.Dynamite.Cache.ICacheHelper.ClearCache

 Clear all cached information 

Returns: The number of keys cleared from cache



---
##### M:GSoft.Dynamite.Cache.ICacheHelper.ClearCache(GSoft.Dynamite.Cache.ICacheKey)

 Clear the cached information for a specific key (in the CurrentUICulture). 

|Name | Description |
|-----|------|
|key: |The key.|


---
##### M:GSoft.Dynamite.Cache.ICacheHelper.ClearCache(GSoft.Dynamite.Cache.ICacheKey,System.Int32)

 Clear the cached information for a specific key. 

|Name | Description |
|-----|------|
|key: |The key.|
|Name | Description |
|-----|------|
|lcid: |The language of the cache to clear.|


---
##### M:GSoft.Dynamite.Cache.ICacheHelper.ClearCache(System.String)

 Clear the cached information for a specific key. 

|Name | Description |
|-----|------|
|key: |The key.|


---
##### M:GSoft.Dynamite.Cache.CacheHelper.#ctor(GSoft.Dynamite.Logging.ILogger)

 Creates a cache helper 

|Name | Description |
|-----|------|
|logger: |The logger|


---
##### M:GSoft.Dynamite.Cache.CacheHelper.Get``1(System.Func{``0},GSoft.Dynamite.Cache.ICacheKey,System.Int32)

 Generic method to place values into cache. The cache key should discriminate between language and encode the user's security groups (so that members of the same group(s) feed off a common cache). Current request's LCID used to distinguish cache between both languages. If the method invocation returns NULL, then a NULL result will be cached and returned until cache expiration. 

# T

Generic type of the return value

---
|Name | Description |
|-----|------|
|methodToInvoke: |Function to get values|
|Name | Description |
|-----|------|
|key: |Cache key|
|Name | Description |
|-----|------|
|expirationInSeconds: |Expiration of the cache in seconds|
Returns: Return value of the function



---
##### M:GSoft.Dynamite.Cache.CacheHelper.Get``1(System.Func{``0},GSoft.Dynamite.Cache.ICacheKey,System.Int32,System.Int32)

 Generic method to place values into cache. The cache key should discriminate between language and encode the user's security groups (so that members of the same group(s) feed off a common cache). If the method invocation returns NULL, then a NULL result will be cached and returned until cache expiration. 

# T

Generic type of the return value

---
|Name | Description |
|-----|------|
|methodToInvoke: |Function to get values|
|Name | Description |
|-----|------|
|key: |Cache key|
|Name | Description |
|-----|------|
|expirationInSeconds: |Expiration of the cache in seconds|
|Name | Description |
|-----|------|
|currentUserLCID: |Language code for the current request|
Returns: Return value of the function



---
##### M:GSoft.Dynamite.Cache.CacheHelper.Get``1(System.Func{``0},GSoft.Dynamite.Cache.ICacheKey,System.Int32,System.Int32,System.Boolean)

 Generic method to place values into cache. The cache key should discriminate between language and encode the user's security groups (so that members of the same group(s) feed off a common cache). 

# T

Generic type of the return value

---
|Name | Description |
|-----|------|
|methodToInvoke: |Function to get values|
|Name | Description |
|-----|------|
|key: |Cache key|
|Name | Description |
|-----|------|
|expirationInSeconds: |Expiration of the cache in seconds|
|Name | Description |
|-----|------|
|currentUserLCID: |Language code for the current request|
|Name | Description |
|-----|------|
|isNullValueAllowedInCache: |Whether null values should be cached or not|
Returns: Return value of the function



---
##### M:GSoft.Dynamite.Cache.CacheHelper.ClearCache

 Clear all cached information 

Returns: The number of keys cleared from cache



---
##### M:GSoft.Dynamite.Cache.CacheHelper.ClearCache(GSoft.Dynamite.Cache.ICacheKey)

 Clear the cached information for a specific key in the CurrentUICulture 

|Name | Description |
|-----|------|
|key: |The key.|


---
##### M:GSoft.Dynamite.Cache.CacheHelper.ClearCache(GSoft.Dynamite.Cache.ICacheKey,System.Int32)

 Clear the cached information for a specific key. 

|Name | Description |
|-----|------|
|key: |The key.|
|Name | Description |
|-----|------|
|lcid: |The language of the cache to clear.|


---
##### M:GSoft.Dynamite.Cache.CacheHelper.ClearCache(System.String)

 Clear the cached information for a specific key. 

|Name | Description |
|-----|------|
|key: |The key.|


---
# T:GSoft.Dynamite.Cache.CacheItemWrapper`1

 The cache item wrapper. 

# T

The object to cache.

---


---
##### M:GSoft.Dynamite.Cache.CacheItemWrapper`1.#ctor(`0)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Cache.CacheItemWrapper`1]] class. 

|Name | Description |
|-----|------|
|item: | The item. |


---
##### P:GSoft.Dynamite.Cache.CacheItemWrapper`1.Item

 Gets or sets the item. 



---
# T:GSoft.Dynamite.Cache.ICacheKey

 Defines contract for bilingual (french/english) content caching keys 



---
##### P:GSoft.Dynamite.Cache.ICacheKey.InEnglish

 Get english key 



---
##### P:GSoft.Dynamite.Cache.ICacheKey.InFrench

 Get french key 



---
# T:GSoft.Dynamite.Cache.ParameterizedCacheKey

 Parameterized cache key 



---
##### M:GSoft.Dynamite.Cache.ParameterizedCacheKey.#ctor(System.String)

 Creates a new parameter-based cache key to cache the same items regardless of the current language. Will discriminate against the current users SharePoint Groups by adding them to the key as a prefix. 

|Name | Description |
|-----|------|
|keyForBothLanguages: |The key prefix to share between both English and French content items|


---
##### M:GSoft.Dynamite.Cache.ParameterizedCacheKey.#ctor(System.String,System.Boolean)

 Creates a new parameter-based cache key to cache different items depending on the current language 

|Name | Description |
|-----|------|
|keyForBothLanguages: |The key prefix to share between both English and French content items|
|Name | Description |
|-----|------|
|discriminateBetweenGroups: |if set to `true` add a prefix in the key with the groups the current user belongs to.|


---
##### M:GSoft.Dynamite.Cache.ParameterizedCacheKey.#ctor(System.String,System.String)

 Creates a new parameter-based cache key to cache different items depending on the current language. Will discriminate against the current users SharePoint Groups by adding them to the key as a prefix. 

|Name | Description |
|-----|------|
|englishKeyPrefix: |English key prefix to put in front of the parameter|
|Name | Description |
|-----|------|
|frenchKeyPrefix: |French key prefix to put in front of the parameter|


---
##### M:GSoft.Dynamite.Cache.ParameterizedCacheKey.#ctor(System.String,System.String,System.Boolean)

 Creates a new parameter-based cache key to cache different items depending on the current language 

|Name | Description |
|-----|------|
|englishKeyPrefix: |English key prefix to put in front of the parameter|
|Name | Description |
|-----|------|
|frenchKeyPrefix: |French key prefix to put in front of the parameter|
|Name | Description |
|-----|------|
|discriminateBetweenGroups: |if set to `true` add a prefix in the key with the groups the current user belongs to.|


---
##### M:GSoft.Dynamite.Cache.ParameterizedCacheKey.WithParameter(System.String)

 Creates the parameter-specific cache key 

|Name | Description |
|-----|------|
|parameter: |The cache key suffix for parameterization|
Returns: A parameterized cache key



---
# T:GSoft.Dynamite.Cache.SimpleCacheKey

 Simple cache key 



---
##### F:GSoft.Dynamite.Cache.SimpleCacheKey.Prefix

 The prefix of the keep to identify the Dynamite cache keys in the HttpCache. 



---
##### M:GSoft.Dynamite.Cache.SimpleCacheKey.#ctor(System.String)

 Creates a new simple cache key to cache the same items regardless of the current language. Will discriminate against the current users SharePoint Groups by adding them to the key as a prefix. 

|Name | Description |
|-----|------|
|keyForBothLanguages: |The key to share between both English and French content items|


---
##### M:GSoft.Dynamite.Cache.SimpleCacheKey.#ctor(System.String,System.Boolean)

 Creates a new simple cache key to cache the same items regardless of the current language 

|Name | Description |
|-----|------|
|keyForBothLanguages: |The key to share between both English and French content items|
|Name | Description |
|-----|------|
|discriminateBetweenGroups: |if set to `true` add a prefix in the key with the groups the current user belongs to.|


---
##### M:GSoft.Dynamite.Cache.SimpleCacheKey.#ctor(System.String,System.String)

 Creates a new simple cache key to cache different items depending on the current language. Will discriminate against the current users SharePoint Groups by adding them to the key as a prefix. 

|Name | Description |
|-----|------|
|englishKey: |English key|
|Name | Description |
|-----|------|
|frenchKey: |French key|


---
##### M:GSoft.Dynamite.Cache.SimpleCacheKey.#ctor(System.String,System.String,System.Boolean)

 Creates a new simple cache key to cache different items depending on the current language 

|Name | Description |
|-----|------|
|englishKey: |English key|
|Name | Description |
|-----|------|
|frenchKey: |French key|
|Name | Description |
|-----|------|
|discriminateBetweenGroups: |if set to `true` add a prefix in the key with the groups the current user belongs to.|


---
##### P:GSoft.Dynamite.Cache.SimpleCacheKey.InEnglish

 Get english key (only members of the same set of groups will share a key) 



---
##### P:GSoft.Dynamite.Cache.SimpleCacheKey.InFrench

 Get french key (only members of the same set of groups will share a key) 



---
# T:GSoft.Dynamite.Fields.Constants.CalendarFields

 Site columns constants for (OOTB) event content types 



---
##### F:GSoft.Dynamite.Fields.Constants.CalendarFields.StartDateName

 EventDate field internal name 



---
##### F:GSoft.Dynamite.Fields.Constants.CalendarFields.EndDateName

 EndDate field internal name 



---
##### F:GSoft.Dynamite.Fields.Constants.CalendarFields.LocationName

 Location field internal name 



---
##### F:GSoft.Dynamite.Fields.Constants.CalendarFields.CommentsName

 Description field internal name 



---
##### F:GSoft.Dynamite.Fields.Constants.CalendarFields.CategoryName

 Category field internal name 



---
##### F:GSoft.Dynamite.Fields.Constants.CalendarFields.AllDayEventName

 fAllDayEvent field internal name 



---
##### F:GSoft.Dynamite.Fields.Constants.CalendarFields.EventTypeName

 EventType field internal name 



---
##### F:GSoft.Dynamite.Fields.Constants.CalendarFields.UIDName

 UID field internal name 



---
##### F:GSoft.Dynamite.Fields.Constants.CalendarFields.EventCanceledName

 EventCanceled field internal name 



---
##### F:GSoft.Dynamite.Fields.Constants.CalendarFields.DurationName

 Duration field internal name 



---
##### F:GSoft.Dynamite.Fields.Constants.CalendarFields.HasRecurrenceName

 fRecurrence field internal name 



---
##### F:GSoft.Dynamite.Fields.Constants.CalendarFields.RecurrenceIDName

 RecurrenceID field internal name 



---
##### F:GSoft.Dynamite.Fields.Constants.CalendarFields.RecurrenceDataName

 RecurrenceData field internal name 



---
##### F:GSoft.Dynamite.Fields.Constants.CalendarFields.TimeZoneName

 TimeZone field internal name 



---
##### F:GSoft.Dynamite.Fields.Constants.CalendarFields.XMLTZoneName

 XMLTZone field internal name 



---
##### F:GSoft.Dynamite.Fields.Constants.CalendarFields.MasterSeriesItemIDName

 MasterSeriesItemID field internal name 



---
##### F:GSoft.Dynamite.Fields.Constants.CalendarFields.WorkspaceLinkName

 WorkspaceLink field internal name 



---
##### F:GSoft.Dynamite.Fields.Constants.CalendarFields.WorkspaceName

 Workspace field internal name 



---
##### P:GSoft.Dynamite.Fields.Constants.CalendarFields.StartDate

 EventDate field info (OOTB type = Date, Format = DateOnly) 



---
##### P:GSoft.Dynamite.Fields.Constants.CalendarFields.EndDate

 EndDate field info (OOTB type = DateTime, format = DateTime) 



---
##### P:GSoft.Dynamite.Fields.Constants.CalendarFields.Location

 Location field info (OOTB type = Text) 



---
##### P:GSoft.Dynamite.Fields.Constants.CalendarFields.Comments

 Comments field info (OOTB type = Note, RichText = TRUE, Display Name = "Description") 



---
##### P:GSoft.Dynamite.Fields.Constants.CalendarFields.Category

 Category field info (OOTB type = Choice) 



---
##### P:GSoft.Dynamite.Fields.Constants.CalendarFields.AllDayEvent

 fAllDayEvent field info (OOTB type = AllDayEvent) 



---
##### P:GSoft.Dynamite.Fields.Constants.CalendarFields.EventType

 EventType field info (OOTB type = Integer) 



---
##### P:GSoft.Dynamite.Fields.Constants.CalendarFields.UID

 UID field info (OOTB type = Guid) 



---
##### P:GSoft.Dynamite.Fields.Constants.CalendarFields.EventCanceled

 EventCanceled field info (OOTB type = Boolean) 



---
##### P:GSoft.Dynamite.Fields.Constants.CalendarFields.Duration

 Duration field info (OOTB type = Integer) 



---
##### P:GSoft.Dynamite.Fields.Constants.CalendarFields.HasRecurrence

 fRecurrence field info - indicates whether recurrence is configured on the item or not (OOTB type = Recurrence) 



---
##### P:GSoft.Dynamite.Fields.Constants.CalendarFields.RecurrenceID

 RecurrenceID field info (OOTB type = DateTime, Format = ISO8601Gregorian) 



---
##### P:GSoft.Dynamite.Fields.Constants.CalendarFields.RecurrenceData

 RecurrenceData field info (OOTB type = Note) 



---
##### P:GSoft.Dynamite.Fields.Constants.CalendarFields.TimeZone

 TimeZone field info (OOTB type = Integer) 



---
##### P:GSoft.Dynamite.Fields.Constants.CalendarFields.XMLTZone

 XMLTZone field info (OOTB type = Note) 



---
##### P:GSoft.Dynamite.Fields.Constants.CalendarFields.MasterSeriesItemID

 MasterSeriesItemID field info (OOTB type = Integer) 



---
##### P:GSoft.Dynamite.Fields.Constants.CalendarFields.WorkspaceLink

 WorkspaceLink field info (OOTB type = CrossProjectLink) 



---
##### P:GSoft.Dynamite.Fields.Constants.CalendarFields.Workspace

 Workspace field info (OOTB type = URL) 



---
# T:GSoft.Dynamite.Collections.CollectionExtensions

 The collection helper. 



---
##### M:GSoft.Dynamite.Collections.CollectionExtensions.AddRange``1(System.Collections.Generic.ICollection{``0},System.Collections.Generic.IEnumerable{``0})

 The add range extension. 

|Name | Description |
|-----|------|
|destination: | The destination collection. |
|Name | Description |
|-----|------|
|source: | The source enumerable. |
# T

 T is type of entity inside collection 

---


---
# T:GSoft.Dynamite.Collections.ConcurrentDictionary`2

 A simple implementation of a ConcurrentDictionary using a ReaderWriter lock. 

# TKey

The type for the key.

---
# TValue

The type for the value.

---


---
##### M:GSoft.Dynamite.Collections.ConcurrentDictionary`2.#ctor

 Initializes a new instance of the [[|T:GSoft.Dynamite.Collections.ConcurrentDictionary`2]] class. 



---
##### M:GSoft.Dynamite.Collections.ConcurrentDictionary`2.#ctor(System.Collections.Generic.IDictionary{`0,`1})

 Initializes a new instance of the [[|T:GSoft.Dynamite.Collections.ConcurrentDictionary`2]] class. 

|Name | Description |
|-----|------|
|dictionary: |The dictionary.|


---
##### M:GSoft.Dynamite.Collections.ConcurrentDictionary`2.#ctor(System.Collections.Generic.IDictionary{`0,`1},System.Collections.Generic.IEqualityComparer{`0})

 Initializes a new instance of the [[|T:GSoft.Dynamite.Collections.ConcurrentDictionary`2]] class. 

|Name | Description |
|-----|------|
|dictionary: |The dictionary.|
|Name | Description |
|-----|------|
|comparer: |The comparer.|


---
##### M:GSoft.Dynamite.Collections.ConcurrentDictionary`2.#ctor(System.Collections.Generic.IEqualityComparer{`0})

 Initializes a new instance of the [[|T:GSoft.Dynamite.Collections.ConcurrentDictionary`2]] class. 

|Name | Description |
|-----|------|
|comparer: |The comparer.|


---
##### M:GSoft.Dynamite.Collections.ConcurrentDictionary`2.#ctor(System.Int32)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Collections.ConcurrentDictionary`2]] class. 

|Name | Description |
|-----|------|
|capacity: |The capacity.|


---
##### M:GSoft.Dynamite.Collections.ConcurrentDictionary`2.#ctor(System.Int32,System.Collections.Generic.IEqualityComparer{`0})

 Initializes a new instance of the [[|T:GSoft.Dynamite.Collections.ConcurrentDictionary`2]] class. 

|Name | Description |
|-----|------|
|capacity: |The capacity.|
|Name | Description |
|-----|------|
|comparer: |The comparer.|


---
##### M:GSoft.Dynamite.Collections.ConcurrentDictionary`2.Add(`0,`1)

 Adds an element with the provided key and value to the [[|T:System.Collections.Generic.IDictionary`2]]. 

|Name | Description |
|-----|------|
|key: |The object to use as the key of the element to add.|
|Name | Description |
|-----|------|
|value: |The object to use as the value of the element to add.|
[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: # key



---
 is null. 

[[T:System.ArgumentException|T:System.ArgumentException]]:  An element with the same key already exists in the [[|T:System.Collections.Generic.IDictionary`2]]. 

[[T:System.NotSupportedException|T:System.NotSupportedException]]:  The [[|T:System.Collections.Generic.IDictionary`2]] is read-only. 



---
##### M:GSoft.Dynamite.Collections.ConcurrentDictionary`2.Add(System.Collections.Generic.KeyValuePair{`0,`1})

 Adds an item to the [[|T:System.Collections.Generic.ICollection`1]]. 

|Name | Description |
|-----|------|
|item: |The object to add to the [[|T:System.Collections.Generic.ICollection`1]].|
[[T:System.NotSupportedException|T:System.NotSupportedException]]:  The [[|T:System.Collections.Generic.ICollection`1]] is read-only. 



---
##### M:GSoft.Dynamite.Collections.ConcurrentDictionary`2.ContainsKey(`0)

 Determines whether the [[|T:System.Collections.Generic.IDictionary`2]] contains an element with the specified key. 

|Name | Description |
|-----|------|
|key: |The key to locate in the [[|T:System.Collections.Generic.IDictionary`2]].|
Returns:  true if the [[|T:System.Collections.Generic.IDictionary`2]] contains an element with the key; otherwise, false. 

[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: # key



---
 is null. 



---
##### M:GSoft.Dynamite.Collections.ConcurrentDictionary`2.Remove(`0)

 Removes the element with the specified key from the [[|T:System.Collections.Generic.IDictionary`2]]. 

|Name | Description |
|-----|------|
|key: |The key of the element to remove.|
Returns:  true if the element is successfully removed; otherwise, false. This method also returns false if # key



---
 was not found in the original [[|T:System.Collections.Generic.IDictionary`2]]. 

[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: # key



---
 is null. 

[[T:System.NotSupportedException|T:System.NotSupportedException]]:  The [[|T:System.Collections.Generic.IDictionary`2]] is read-only. 



---
##### M:GSoft.Dynamite.Collections.ConcurrentDictionary`2.TryGetValue(`0,`1@)

 Gets the value associated with the specified key. 

|Name | Description |
|-----|------|
|key: |The key whose value to get.|
|Name | Description |
|-----|------|
|value: |When this method returns, the value associated with the specified key, if the key is found; otherwise, the default value for the type of the # value



---
 parameter. This parameter is passed uninitialized.|
Returns:  true if the object that implements [[|T:System.Collections.Generic.IDictionary`2]] contains an element with the specified key; otherwise, false. 

[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: # key



---
 is null. 



---
##### M:GSoft.Dynamite.Collections.ConcurrentDictionary`2.Clear

 Removes all items from the [[|T:System.Collections.Generic.ICollection`1]]. 

[[T:System.NotSupportedException|T:System.NotSupportedException]]:  The [[|T:System.Collections.Generic.ICollection`1]] is read-only. 



---
##### M:GSoft.Dynamite.Collections.ConcurrentDictionary`2.Contains(System.Collections.Generic.KeyValuePair{`0,`1})

 Determines whether the [[|T:System.Collections.Generic.ICollection`1]] contains a specific value. 

|Name | Description |
|-----|------|
|item: |The object to locate in the [[|T:System.Collections.Generic.ICollection`1]].|
Returns:  true if # item



---
 is found in the [[|T:System.Collections.Generic.ICollection`1]]; otherwise, false. 



---
##### M:GSoft.Dynamite.Collections.ConcurrentDictionary`2.CopyTo(System.Collections.Generic.KeyValuePair{`0,`1}[],System.Int32)

 Copies to. 

|Name | Description |
|-----|------|
|array: |The array.|
|Name | Description |
|-----|------|
|arrayIndex: |Index of the array.|


---
##### M:GSoft.Dynamite.Collections.ConcurrentDictionary`2.Remove(System.Collections.Generic.KeyValuePair{`0,`1})

 Removes the first occurrence of a specific object from the [[|T:System.Collections.Generic.ICollection`1]]. 

|Name | Description |
|-----|------|
|item: |The object to remove from the [[|T:System.Collections.Generic.ICollection`1]].|
Returns:  true if # item



---
 was successfully removed from the [[|T:System.Collections.Generic.ICollection`1]]; otherwise, false. This method also returns false if # item



---
 is not found in the original [[|T:System.Collections.Generic.ICollection`1]]. 

[[T:System.NotSupportedException|T:System.NotSupportedException]]:  The [[|T:System.Collections.Generic.ICollection`1]] is read-only. 



---
##### M:GSoft.Dynamite.Collections.ConcurrentDictionary`2.GetEnumerator

 Returns an enumerator that iterates through the collection. 

Returns:  A [[|T:System.Collections.Generic.IEnumerator`1]] that can be used to iterate through the collection. 



---
##### M:GSoft.Dynamite.Collections.ConcurrentDictionary`2.System#Collections#IEnumerable#GetEnumerator

 Returns an enumerator that iterates through a collection. 

Returns:  An [[|T:System.Collections.IEnumerator]] object that can be used to iterate through the collection. 



---
##### M:GSoft.Dynamite.Collections.ConcurrentDictionary`2.Dispose

 Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources. 



---
##### M:GSoft.Dynamite.Collections.ConcurrentDictionary`2.Dispose(System.Boolean)

 Releases unmanaged and - optionally - managed resources 

|Name | Description |
|-----|------|
|managed: |`true` to release both managed and unmanaged resources; `false` to release only unmanaged resources.|


---
##### P:GSoft.Dynamite.Collections.ConcurrentDictionary`2.Keys

 Gets an [[|T:System.Collections.Generic.ICollection`1]] containing the keys of the [[|T:System.Collections.Generic.IDictionary`2]]. 

Returns:  An [[|T:System.Collections.Generic.ICollection`1]] containing the keys of the object that implements [[|T:System.Collections.Generic.IDictionary`2]]. 



---
##### P:GSoft.Dynamite.Collections.ConcurrentDictionary`2.Values

 Gets an [[|T:System.Collections.Generic.ICollection`1]] containing the values in the [[|T:System.Collections.Generic.IDictionary`2]]. 

Returns:  An [[|T:System.Collections.Generic.ICollection`1]] containing the values in the object that implements [[|T:System.Collections.Generic.IDictionary`2]]. 



---
##### P:GSoft.Dynamite.Collections.ConcurrentDictionary`2.Count

 Gets the number of elements contained in the [[|T:System.Collections.Generic.ICollection`1]]. 

Returns:  The number of elements contained in the [[|T:System.Collections.Generic.ICollection`1]]. 



---
##### P:GSoft.Dynamite.Collections.ConcurrentDictionary`2.IsReadOnly

 Gets a value indicating whether the [[|T:System.Collections.Generic.ICollection`1]] is read-only. 

Returns: true if the [[|T:System.Collections.Generic.ICollection`1]] is read-only; otherwise, false. 



---
##### P:GSoft.Dynamite.Collections.ConcurrentDictionary`2.Item(`0)

 Gets or sets the element with the specified key. 

|Name | Description |
|-----|------|
|key: |The key of the element to get or set.|
Returns:  The element with the specified key. 

[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: # key



---
 is null. 

[[T:System.Collections.Generic.KeyNotFoundException|T:System.Collections.Generic.KeyNotFoundException]]:  The property is retrieved and # key



---
 is not found. 

[[T:System.NotSupportedException|T:System.NotSupportedException]]:  The property is set and the [[|T:System.Collections.Generic.IDictionary`2]] is read-only. 



---
# T:GSoft.Dynamite.Collections.ConcurrentList`1

 A list that supports synchronized reading and writing. 

# T

The type of object contained in the list.

---


---
##### M:GSoft.Dynamite.Collections.ConcurrentList`1.IndexOf(`0)

 Determines the index of a specific item in the [[|T:System.Collections.Generic.IList`1]]. 

|Name | Description |
|-----|------|
|item: |The object to locate in the [[|T:System.Collections.Generic.IList`1]].|
Returns:  The index of # item



---
 if found in the list; otherwise, -1. 



---
##### M:GSoft.Dynamite.Collections.ConcurrentList`1.Insert(System.Int32,`0)

 Inserts an item to the [[|T:System.Collections.Generic.IList`1]] at the specified index. 

|Name | Description |
|-----|------|
|index: |The zero-based index at which # item



---
 should be inserted.|
|Name | Description |
|-----|------|
|item: |The object to insert into the [[|T:System.Collections.Generic.IList`1]].|
[[T:System.ArgumentOutOfRangeException|T:System.ArgumentOutOfRangeException]]: # index



---
 is not a valid index in the [[|T:System.Collections.Generic.IList`1]].

[[T:System.NotSupportedException|T:System.NotSupportedException]]:  The [[|T:System.Collections.Generic.IList`1]] is read-only. 



---
##### M:GSoft.Dynamite.Collections.ConcurrentList`1.RemoveAt(System.Int32)

 Removes the [[|T:System.Collections.Generic.IList`1]] item at the specified index. 

|Name | Description |
|-----|------|
|index: |The zero-based index of the item to remove.|
[[T:System.ArgumentOutOfRangeException|T:System.ArgumentOutOfRangeException]]: # index



---
 is not a valid index in the [[|T:System.Collections.Generic.IList`1]]. 

[[T:System.NotSupportedException|T:System.NotSupportedException]]:  The [[|T:System.Collections.Generic.IList`1]] is read-only. 



---
##### M:GSoft.Dynamite.Collections.ConcurrentList`1.Add(`0)

 Adds an item to the [[|T:System.Collections.Generic.ICollection`1]]. 

|Name | Description |
|-----|------|
|item: |The object to add to the [[|T:System.Collections.Generic.ICollection`1]].|
[[T:System.NotSupportedException|T:System.NotSupportedException]]:  The [[|T:System.Collections.Generic.ICollection`1]] is read-only. 



---
##### M:GSoft.Dynamite.Collections.ConcurrentList`1.Clear

 Removes all items from the [[|T:System.Collections.Generic.ICollection`1]]. 

[[T:System.NotSupportedException|T:System.NotSupportedException]]:  The [[|T:System.Collections.Generic.ICollection`1]] is read-only. 



---
##### M:GSoft.Dynamite.Collections.ConcurrentList`1.Contains(`0)

 Determines whether the [[|T:System.Collections.Generic.ICollection`1]] contains a specific value. 

|Name | Description |
|-----|------|
|item: |The object to locate in the [[|T:System.Collections.Generic.ICollection`1]].|
Returns:  true if # item



---
 is found in the [[|T:System.Collections.Generic.ICollection`1]]; otherwise, false. 



---
##### M:GSoft.Dynamite.Collections.ConcurrentList`1.CopyTo(`0[],System.Int32)

 Copies to. 

|Name | Description |
|-----|------|
|array: |The array.|
|Name | Description |
|-----|------|
|arrayIndex: |Index of the array.|


---
##### M:GSoft.Dynamite.Collections.ConcurrentList`1.Remove(`0)

 Removes the first occurrence of a specific object from the [[|T:System.Collections.Generic.ICollection`1]]. 

|Name | Description |
|-----|------|
|item: |The object to remove from the [[|T:System.Collections.Generic.ICollection`1]].|
Returns:  true if # item



---
 was successfully removed from the [[|T:System.Collections.Generic.ICollection`1]]; otherwise, false. This method also returns false if # item



---
 is not found in the original [[|T:System.Collections.Generic.ICollection`1]]. 

[[T:System.NotSupportedException|T:System.NotSupportedException]]:  The [[|T:System.Collections.Generic.ICollection`1]] is read-only. 



---
##### M:GSoft.Dynamite.Collections.ConcurrentList`1.GetEnumerator

 Returns an enumerator that iterates through the collection. 

Returns:  A [[|T:System.Collections.Generic.IEnumerator`1]] that can be used to iterate through the collection. 



---
##### M:GSoft.Dynamite.Collections.ConcurrentList`1.System#Collections#IList#Add(System.Object)

 Adds an item to the [[|T:System.Collections.IList]]. 

|Name | Description |
|-----|------|
|value: |The object to add to the [[|T:System.Collections.IList]].|
Returns:  The position into which the new element was inserted, or -1 to indicate that the item was not inserted into the collection, 

[[T:System.NotSupportedException|T:System.NotSupportedException]]: The [[|T:System.Collections.IList]] is read-only.-or- The [[|T:System.Collections.IList]] has a fixed size. 



---
##### M:GSoft.Dynamite.Collections.ConcurrentList`1.System#Collections#IList#Contains(System.Object)

 Determines whether the [[|T:System.Collections.IList]] contains a specific value. 

|Name | Description |
|-----|------|
|value: |The object to locate in the [[|T:System.Collections.IList]].|
Returns:  true if the [[|T:System.Object]] is found in the [[|T:System.Collections.IList]]; otherwise, false. 



---
##### M:GSoft.Dynamite.Collections.ConcurrentList`1.System#Collections#IList#IndexOf(System.Object)

 Determines the index of a specific item in the [[|T:System.Collections.IList]]. 

|Name | Description |
|-----|------|
|value: |The object to locate in the [[|T:System.Collections.IList]].|
Returns:  The index of # value



---
 if found in the list; otherwise, -1. 



---
##### M:GSoft.Dynamite.Collections.ConcurrentList`1.System#Collections#IList#Insert(System.Int32,System.Object)

 Inserts an item to the [[|T:System.Collections.IList]] at the specified index. 

|Name | Description |
|-----|------|
|index: |The zero-based index at which # value



---
 should be inserted.|
|Name | Description |
|-----|------|
|value: |The object to insert into the [[|T:System.Collections.IList]].|
[[T:System.ArgumentOutOfRangeException|T:System.ArgumentOutOfRangeException]]: # index



---
 is not a valid index in the [[|T:System.Collections.IList]]. 

[[T:System.NotSupportedException|T:System.NotSupportedException]]: The [[|T:System.Collections.IList]] is read-only.-or- The [[|T:System.Collections.IList]] has a fixed size. 

[[T:System.NullReferenceException|T:System.NullReferenceException]]: # value



---
 is null reference in the [[|T:System.Collections.IList]].



---
##### M:GSoft.Dynamite.Collections.ConcurrentList`1.System#Collections#IList#Remove(System.Object)

 Removes the first occurrence of a specific object from the [[|T:System.Collections.IList]]. 

|Name | Description |
|-----|------|
|value: |The object to remove from the [[|T:System.Collections.IList]].|
[[T:System.NotSupportedException|T:System.NotSupportedException]]: The [[|T:System.Collections.IList]] is read-only.-or- The [[|T:System.Collections.IList]] has a fixed size. 



---
##### M:GSoft.Dynamite.Collections.ConcurrentList`1.System#Collections#ICollection#CopyTo(System.Array,System.Int32)

 Copies the elements of the [[|T:System.Collections.ICollection]] to an [[|T:System.Array]], starting at a particular [[|T:System.Array]] index. 

|Name | Description |
|-----|------|
|array: |The one-dimensional [[|T:System.Array]] that is the destination of the elements copied from [[|T:System.Collections.ICollection]]. The [[|T:System.Array]] must have zero-based indexing.|
|Name | Description |
|-----|------|
|index: |The zero-based index in # array



---
 at which copying begins.|
[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: # array



---
 is null. 

[[T:System.ArgumentOutOfRangeException|T:System.ArgumentOutOfRangeException]]: # index



---
 is less than zero. 

[[T:System.ArgumentException|T:System.ArgumentException]]: # array



---
 is multidimensional.-or- The number of elements in the source [[|T:System.Collections.ICollection]] is greater than the available space from # index



---
 to the end of the destination # array



---
. 

[[T:System.ArgumentException|T:System.ArgumentException]]: The type of the source [[|T:System.Collections.ICollection]] cannot be cast automatically to the type of the destination # array



---
. 



---
##### M:GSoft.Dynamite.Collections.ConcurrentList`1.System#Collections#IEnumerable#GetEnumerator

 Returns an enumerator that iterates through a collection. 

Returns:  An [[|T:System.Collections.IEnumerator]] object that can be used to iterate through the collection. 



---
##### P:GSoft.Dynamite.Collections.ConcurrentList`1.Count

 Gets the number of elements contained in the [[|T:System.Collections.Generic.ICollection`1]]. 

Returns:  The number of elements contained in the [[|T:System.Collections.Generic.ICollection`1]]. 



---
##### P:GSoft.Dynamite.Collections.ConcurrentList`1.IsReadOnly

 Gets a value indicating whether the [[|T:System.Collections.Generic.ICollection`1]] is read-only. 

Returns: true if the [[|T:System.Collections.Generic.ICollection`1]] is read-only; otherwise, false. 



---
##### P:GSoft.Dynamite.Collections.ConcurrentList`1.System#Collections#IList#IsFixedSize

 Gets a value indicating whether the [[|T:System.Collections.IList]] has a fixed size. 

Returns: true if the [[|T:System.Collections.IList]] has a fixed size; otherwise, false.



---
##### P:GSoft.Dynamite.Collections.ConcurrentList`1.System#Collections#ICollection#IsSynchronized

 Gets a value indicating whether access to the [[|T:System.Collections.ICollection]] is synchronized (thread safe). 

Returns: true if access to the [[|T:System.Collections.ICollection]] is synchronized (thread safe); otherwise, false.



---
##### P:GSoft.Dynamite.Collections.ConcurrentList`1.System#Collections#ICollection#SyncRoot

 Gets an object that can be used to synchronize access to the [[|T:System.Collections.ICollection]]. 

Returns: An object that can be used to synchronize access to the [[|T:System.Collections.ICollection]].



---
##### P:GSoft.Dynamite.Collections.ConcurrentList`1.Lock

 Gets the lock used for synchronization. 



---
##### P:GSoft.Dynamite.Collections.ConcurrentList`1.System#Collections#IList#Item(System.Int32)

 Gets or sets the element at the specified index. 

|Name | Description |
|-----|------|
|index: |The index to add the item at.|
Returns:  The element at the specified index. 

[[T:System.ArgumentOutOfRangeException|T:System.ArgumentOutOfRangeException]]: # index



---
 is not a valid index in the [[|T:System.Collections.Generic.IList`1]].

[[T:System.NotSupportedException|T:System.NotSupportedException]]:  The property is set and the [[|T:System.Collections.Generic.IList`1]] is read-only. 



---
##### P:GSoft.Dynamite.Collections.ConcurrentList`1.Item(System.Int32)

 Gets or sets the element at the specified index. 

|Name | Description |
|-----|------|
|index: |The index to add the item at.|
Returns:  The element at the specified index. 

[[T:System.ArgumentOutOfRangeException|T:System.ArgumentOutOfRangeException]]: # index



---
 is not a valid index in the [[|T:System.Collections.Generic.IList`1]].

[[T:System.NotSupportedException|T:System.NotSupportedException]]: The property is set and the [[|T:System.Collections.Generic.IList`1]] is read-only.



---
# T:GSoft.Dynamite.Collections.ConcurrentList`1.ReadLockedEnumerator`1

 An enumerator that releases a read lock when Disposing. 

# TItem

The type of the item.

---


---
##### M:GSoft.Dynamite.Collections.ConcurrentList`1.ReadLockedEnumerator`1.#ctor(System.Threading.ReaderWriterLockSlim,System.Collections.Generic.IEnumerator{`1})

 Initializes a new instance of the [[|T:GSoft.Dynamite.Collections.ConcurrentList`1.ReadLockedEnumerator`1]] class. 

|Name | Description |
|-----|------|
|syncRoot: |The sync root.|
|Name | Description |
|-----|------|
|underlyingEnumerator: |The underlying enumerator.|


---
##### M:GSoft.Dynamite.Collections.ConcurrentList`1.ReadLockedEnumerator`1.Dispose

 Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources. 



---
##### M:GSoft.Dynamite.Collections.ConcurrentList`1.ReadLockedEnumerator`1.MoveNext

 Advances the enumerator to the next element of the collection. 

Returns:  true if the enumerator was successfully advanced to the next element; false if the enumerator has passed the end of the collection. 

[[T:System.InvalidOperationException|T:System.InvalidOperationException]]: The collection was modified after the enumerator was created. 



---
##### M:GSoft.Dynamite.Collections.ConcurrentList`1.ReadLockedEnumerator`1.Reset

 Sets the enumerator to its initial position, which is before the first element in the collection. 

[[T:System.InvalidOperationException|T:System.InvalidOperationException]]: The collection was modified after the enumerator was created. 



---
##### P:GSoft.Dynamite.Collections.ConcurrentList`1.ReadLockedEnumerator`1.Current

 Gets the element in the collection at the current position of the enumerator. 

Returns:  The element in the collection at the current position of the enumerator. 



---
##### P:GSoft.Dynamite.Collections.ConcurrentList`1.ReadLockedEnumerator`1.System#Collections#IEnumerator#Current

 Gets the element in the collection at the current position of the enumerator. 

Returns:  The element in the collection at the current position of the enumerator. 



---
# T:GSoft.Dynamite.Collections.OrderedCollection`1

 A list that maintains its elements in order. 

# T

The type of item contained in the list.

---


---
##### M:GSoft.Dynamite.Collections.OrderedCollection`1.#ctor

 Initializes a new instance of the [[|T:GSoft.Dynamite.Collections.OrderedCollection`1]] class. 



---
##### M:GSoft.Dynamite.Collections.OrderedCollection`1.#ctor(System.Func{`0,`0,System.Int32})

 Initializes a new instance of the [[|T:GSoft.Dynamite.Collections.OrderedCollection`1]] class. 

|Name | Description |
|-----|------|
|comparerfunction: |The comparer function.|


---
##### M:GSoft.Dynamite.Collections.OrderedCollection`1.#ctor(System.Collections.Generic.IComparer{`0})

 Initializes a new instance of the [[|T:GSoft.Dynamite.Collections.OrderedCollection`1]] class. 

|Name | Description |
|-----|------|
|comparer: |The comparer.|


---
##### M:GSoft.Dynamite.Collections.OrderedCollection`1.IndexOf(`0)

 Determines the index of a specific item in the [[|T:System.Collections.Generic.IList`1]]. 

|Name | Description |
|-----|------|
|item: |The object to locate in the [[|T:System.Collections.Generic.IList`1]].|
Returns:  The index of # item



---
 if found in the list; otherwise, -1. 



---
##### M:GSoft.Dynamite.Collections.OrderedCollection`1.Insert(System.Int32,`0)

 Inserts an item to the [[|T:System.Collections.Generic.IList`1]] at the specified index. 

|Name | Description |
|-----|------|
|index: |The zero-based index at which # item



---
 should be inserted.|
|Name | Description |
|-----|------|
|item: |The object to insert into the [[|T:System.Collections.Generic.IList`1]].|
[[T:System.ArgumentOutOfRangeException|T:System.ArgumentOutOfRangeException]]: # index



---
 is not a valid index in the [[|T:System.Collections.Generic.IList`1]].

[[T:System.NotSupportedException|T:System.NotSupportedException]]: The [[|T:System.Collections.Generic.IList`1]] is read-only.



---
##### M:GSoft.Dynamite.Collections.OrderedCollection`1.RemoveAt(System.Int32)

 Removes the [[|T:System.Collections.Generic.IList`1]] item at the specified index. 

|Name | Description |
|-----|------|
|index: |The zero-based index of the item to remove.|
[[T:System.ArgumentOutOfRangeException|T:System.ArgumentOutOfRangeException]]: # index



---
 is not a valid index in the [[|T:System.Collections.Generic.IList`1]].

[[T:System.NotSupportedException|T:System.NotSupportedException]]: The [[|T:System.Collections.Generic.IList`1]] is read-only.



---
##### M:GSoft.Dynamite.Collections.OrderedCollection`1.Add(`0)

 Adds an item to the [[|T:System.Collections.Generic.ICollection`1]]. 

|Name | Description |
|-----|------|
|item: |The object to add to the [[|T:System.Collections.Generic.ICollection`1]].|
[[T:System.NotSupportedException|T:System.NotSupportedException]]:  The [[|T:System.Collections.Generic.ICollection`1]] is read-only.



---
##### M:GSoft.Dynamite.Collections.OrderedCollection`1.Clear

 Removes all items from the [[|T:System.Collections.Generic.ICollection`1]]. 

[[T:System.NotSupportedException|T:System.NotSupportedException]]: The [[|T:System.Collections.Generic.ICollection`1]] is read-only.



---
##### M:GSoft.Dynamite.Collections.OrderedCollection`1.Contains(`0)

 Determines whether the [[|T:System.Collections.Generic.ICollection`1]] contains a specific value. 

|Name | Description |
|-----|------|
|item: |The object to locate in the [[|T:System.Collections.Generic.ICollection`1]].|
Returns:  true if # item



---
 is found in the [[|T:System.Collections.Generic.ICollection`1]]; otherwise, false. 



---
##### M:GSoft.Dynamite.Collections.OrderedCollection`1.CopyTo(`0[],System.Int32)

 Copies to. 

|Name | Description |
|-----|------|
|array: |The array.|
|Name | Description |
|-----|------|
|arrayIndex: |Index of the array.|


---
##### M:GSoft.Dynamite.Collections.OrderedCollection`1.Remove(`0)

 Removes the first occurrence of a specific object from the [[|T:System.Collections.Generic.ICollection`1]]. 

|Name | Description |
|-----|------|
|item: |The object to remove from the [[|T:System.Collections.Generic.ICollection`1]].|
Returns:  true if # item



---
 was successfully removed from the [[|T:System.Collections.Generic.ICollection`1]]; otherwise, false. This method also returns false if # item



---
 is not found in the original [[|T:System.Collections.Generic.ICollection`1]]. 

[[T:System.NotSupportedException|T:System.NotSupportedException]]:  The [[|T:System.Collections.Generic.ICollection`1]] is read-only.



---
##### M:GSoft.Dynamite.Collections.OrderedCollection`1.GetEnumerator

 Returns an enumerator that iterates through the collection. 

Returns:  A [[|T:System.Collections.Generic.IEnumerator`1]] that can be used to iterate through the collection. 



---
##### M:GSoft.Dynamite.Collections.OrderedCollection`1.System#Collections#IEnumerable#GetEnumerator

 Returns an enumerator that iterates through a collection. 

Returns:  An [[|T:System.Collections.IEnumerator]] object that can be used to iterate through the collection. 



---
##### P:GSoft.Dynamite.Collections.OrderedCollection`1.Count

 Gets the number of elements contained in the [[|T:System.Collections.Generic.ICollection`1]]. 

Returns: The number of elements contained in the [[|T:System.Collections.Generic.ICollection`1]].



---
##### P:GSoft.Dynamite.Collections.OrderedCollection`1.IsReadOnly

 Gets a value indicating whether the [[|T:System.Collections.Generic.ICollection`1]] is read-only. 

Returns: true if the [[|T:System.Collections.Generic.ICollection`1]] is read-only; otherwise, false.



---
##### P:GSoft.Dynamite.Collections.OrderedCollection`1.Item(System.Int32)

 Gets or sets the element at the specified index. 

|Name | Description |
|-----|------|
|index: |The index of the item.|
Returns:  The element at the specified index. 

[[T:System.ArgumentOutOfRangeException|T:System.ArgumentOutOfRangeException]]: # index



---
 is not a valid index in the [[|T:System.Collections.Generic.IList`1]].

[[T:System.NotSupportedException|T:System.NotSupportedException]]:  The property is set and the [[|T:System.Collections.Generic.IList`1]] is read-only. 



---
# T:GSoft.Dynamite.Collections.SnaspshotConcurrentList`1

 A concurrent collection that will return a snapshot of itself when enumerating instead of locking for writing. 

# T

The type of object contained in the list.

---


---
##### M:GSoft.Dynamite.Collections.SnaspshotConcurrentList`1.GetEnumerator

 Gets the enumerator. 

Returns: An enumerator.



---
# T:GSoft.Dynamite.Extensions.ElevationExtensions

 Extensions for SPSite and SPWeb that elevate privileges. Props to `http://solutionizing.net/2009/01/06/elegant-spsite-elevation/`



---
##### M:GSoft.Dynamite.Extensions.ElevationExtensions.GetSystemToken(Microsoft.SharePoint.SPSite)

 Extension method that lets you access the system user token 

|Name | Description |
|-----|------|
|site: |Self reference to site|
Returns: The system token



---
##### M:GSoft.Dynamite.Extensions.ElevationExtensions.RunAsSystem(Microsoft.SharePoint.SPSite,System.Action{Microsoft.SharePoint.SPSite})

 Extension method that lets you runs code as system account 

|Name | Description |
|-----|------|
|site: |Self reference to site|
|Name | Description |
|-----|------|
|action: |The delegate to execute|


---
##### M:GSoft.Dynamite.Extensions.ElevationExtensions.SelectAsSystem``1(Microsoft.SharePoint.SPSite,System.Func{Microsoft.SharePoint.SPSite,``0})

 Extension method that lets you runs code as system account with a return value 

# T

Return type

---
|Name | Description |
|-----|------|
|site: |Self reference to site|
|Name | Description |
|-----|------|
|selector: |The delegate to execute|
Returns: A value of type T



---
##### M:GSoft.Dynamite.Extensions.ElevationExtensions.RunAsSystem(Microsoft.SharePoint.SPSite,System.Guid,System.Action{Microsoft.SharePoint.SPWeb})

 Extension method that lets you runs code as system account on a specific web 

|Name | Description |
|-----|------|
|site: |Self reference to site|
|Name | Description |
|-----|------|
|webId: |The target web for elevation|
|Name | Description |
|-----|------|
|action: |The delegate to execute|


---
##### M:GSoft.Dynamite.Extensions.ElevationExtensions.RunAsSystem(Microsoft.SharePoint.SPWeb,System.Action{Microsoft.SharePoint.SPWeb})

 Extension method that lets you runs code as system account 

|Name | Description |
|-----|------|
|web: |Self reference to the web|
|Name | Description |
|-----|------|
|action: |The delegate to execute|


---
##### M:GSoft.Dynamite.Extensions.ElevationExtensions.SelectAsSystem``1(Microsoft.SharePoint.SPSite,System.Guid,System.Func{Microsoft.SharePoint.SPWeb,``0})

 Extension method that lets you runs code as system account on a specific web with a return value 

# T

Type of the return value

---
|Name | Description |
|-----|------|
|site: |Self reference to the site|
|Name | Description |
|-----|------|
|webId: |The target web for elevation|
|Name | Description |
|-----|------|
|selector: |The delegate to execute|
Returns: A value of type T



---
##### M:GSoft.Dynamite.Extensions.ElevationExtensions.SelectAsSystem``1(Microsoft.SharePoint.SPWeb,System.Func{Microsoft.SharePoint.SPWeb,``0})

 Extension method that lets you runs code as system account web with a return value 

# T

Type of the return value

---
|Name | Description |
|-----|------|
|web: |Self reference to the web|
|Name | Description |
|-----|------|
|selector: |The delegate to execute|
Returns: A value of type T



---
# T:GSoft.Dynamite.Extensions.EnumerableExtensions

 IEnumerable extension methods. 



---
##### M:GSoft.Dynamite.Extensions.EnumerableExtensions.DistinctBy``2(System.Collections.Generic.IEnumerable{``0},System.Func{``0,``1})

 Distinct results by property value. 

# TSource

The type of the source.

---
# TKey

The type of the key.

---
|Name | Description |
|-----|------|
|source: |The source.|
|Name | Description |
|-----|------|
|keySelector: |The key selector.|
Returns: Distinct results based on property value.



---
##### M:GSoft.Dynamite.Extensions.EnumerableExtensions.Flatten``1(System.Collections.Generic.IEnumerable{``0},System.Func{``0,System.Collections.Generic.IEnumerable{``0}})

 Flattens the a enumerable tree of objects. 

# T

The type of the object.

---
|Name | Description |
|-----|------|
|source: |The source.|
|Name | Description |
|-----|------|
|childrenFunc: |The children selector delegate function.|
Returns: A flattened tree.



---
# T:GSoft.Dynamite.Extensions.WebExtensions

 Extensions for the SPWeb type. 



---
##### M:GSoft.Dynamite.Extensions.WebExtensions.GetPagesLibrary(Microsoft.SharePoint.SPWeb)

 Gets the pages library. 

|Name | Description |
|-----|------|
|web: |The web to get the Pages library from.|
[[T:System.ArgumentException|T:System.ArgumentException]]: No Pages library was found for this web.

Returns: The Pages library.



---
##### M:GSoft.Dynamite.Extensions.WebExtensions.ApplyComposedLook(Microsoft.SharePoint.SPWeb,GSoft.Dynamite.Branding.Entities.ComposedLook)

 Applies a composed look to a web. 

|Name | Description |
|-----|------|
|web: |The web.|
|Name | Description |
|-----|------|
|composedLook: |The name of the composed look.|


---
##### M:GSoft.Dynamite.Extensions.WebExtensions.GetCustomListTemplate(Microsoft.SharePoint.SPWeb,System.String)

 Gets the custom list template with the specified name. 

|Name | Description |
|-----|------|
|web: |The SharePoint web.|
|Name | Description |
|-----|------|
|name: |The list template name.|
Returns: An SPListTemplate or null if nothing is found.



---
# T:GSoft.Dynamite.Globalization.IResourceLocatorConfig

 No-implementation interface that is meant to be implemented by an app as a prerequisite for the [[|T:GSoft.Dynamite.Globalization.ResourceLocator]] to work. 



---
##### P:GSoft.Dynamite.Globalization.IResourceLocatorConfig.ResourceFileKeys

 Should return the keys representing all the resource files the [[|T:GSoft.Dynamite.Globalization.ResourceLocator]] should look through to find resource labels. For example, to reach SomeCompany.AppModule.en-US.`resx` and SomeCompany.OtherModule.en-US.`resx` and their `fr-FR`.`resx` variants, return ["SomeCompany.AppModule", "SomeCompany.OtherModule"]. 

Returns: The names of the resource files



---
# T:GSoft.Dynamite.Language

 A class representing a language. 



---
##### F:GSoft.Dynamite.Language.French

 The French language. 



---
##### F:GSoft.Dynamite.Language.English

 The English language. 



---
##### F:GSoft.Dynamite.Language.Inuktitut

 The Inuktitut language. 



---
##### M:GSoft.Dynamite.Language.#ctor(System.Globalization.CultureInfo)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Language]] class. 

|Name | Description |
|-----|------|
|culture: |The culture.|


---
##### P:GSoft.Dynamite.Language.Culture

 The Culture. 



---
# T:GSoft.Dynamite.Lists.WriteSecurityOptions

 Enumeration Security Options 



---
##### F:GSoft.Dynamite.Lists.WriteSecurityOptions.None

 Undefined security permissions 



---
##### F:GSoft.Dynamite.Lists.WriteSecurityOptions.AllUser

 All users can modify all items. 



---
##### F:GSoft.Dynamite.Lists.WriteSecurityOptions.OwnerOnly

 Users can modify only items that they create. 



---
##### F:GSoft.Dynamite.Lists.WriteSecurityOptions.Nobody

 Users cannot modify any list item. 



---
# T:GSoft.Dynamite.Logging.ILogger

 Defines the standard logging interface. 



---
##### M:GSoft.Dynamite.Logging.ILogger.Debug(System.Object)

 Output the message at the Debug level. 

|Name | Description |
|-----|------|
|message: |The message to output.|


---
##### M:GSoft.Dynamite.Logging.ILogger.Debug(System.String,System.Object[])

 Output the formatted message at the Debug level. 

|Name | Description |
|-----|------|
|format: |The format to use.|
|Name | Description |
|-----|------|
|args: |The arguments to pass to the formatter.|


---
##### M:GSoft.Dynamite.Logging.ILogger.Info(System.Object)

 Output the message at the Info level. 

|Name | Description |
|-----|------|
|message: |The message to output.|


---
##### M:GSoft.Dynamite.Logging.ILogger.Info(System.String,System.Object[])

 Output the formatted message at the Info level. 

|Name | Description |
|-----|------|
|format: |The format to use.|
|Name | Description |
|-----|------|
|args: |The arguments to pass to the formatter.|


---
##### M:GSoft.Dynamite.Logging.ILogger.Warn(System.Object)

 Output the message at the Warn level. 

|Name | Description |
|-----|------|
|message: |The message to output.|


---
##### M:GSoft.Dynamite.Logging.ILogger.Warn(System.String,System.Object[])

 Output the formatted message at the Warn level. 

|Name | Description |
|-----|------|
|format: |The format to use.|
|Name | Description |
|-----|------|
|args: |The arguments to pass to the formatter.|


---
##### M:GSoft.Dynamite.Logging.ILogger.Error(System.Object)

 Output the message at the Error level. 

|Name | Description |
|-----|------|
|message: |The message to output.|


---
##### M:GSoft.Dynamite.Logging.ILogger.Error(System.String,System.Object[])

 Output the formatted message at the Error level. 

|Name | Description |
|-----|------|
|format: |The format to use.|
|Name | Description |
|-----|------|
|args: |The arguments to pass to the formatter.|


---
##### M:GSoft.Dynamite.Logging.ILogger.Fatal(System.Object)

 Output the message at the Fatal level. 

|Name | Description |
|-----|------|
|message: |The message to output.|


---
##### M:GSoft.Dynamite.Logging.ILogger.Fatal(System.String,System.Object[])

 Output the formatted message at the Fatal level. 

|Name | Description |
|-----|------|
|format: |The format to use.|
|Name | Description |
|-----|------|
|args: |The arguments to pass to the formatter.|


---
##### M:GSoft.Dynamite.Logging.ILogger.Exception(System.Exception)

 Output information on an exception 

|Name | Description |
|-----|------|
|exceptionToLog: |The exception to log|


---
##### P:GSoft.Dynamite.Logging.ILogger.IsDebugEnabled

 Returns TRUE if debug-level logging is enabled. 



---
# T:GSoft.Dynamite.Logging.ILoggerFactory

 The standard interface for creating ILogger objects. 



---
##### M:GSoft.Dynamite.Logging.ILoggerFactory.Create(System.Type)

 Create the ILogger for a particular type. 

|Name | Description |
|-----|------|
|type: |The type to create the logger for.|
Returns: The ILogger instance.



---
##### M:GSoft.Dynamite.Logging.ILoggerFactory.Create(System.String)

 Create the ILogger for a particular name. 

|Name | Description |
|-----|------|
|name: |The name to create the logger for.|
Returns: The ILogger instance.



---
# T:GSoft.Dynamite.Logging.TraceLogger

 A logger that logs to SharePoint's ULS. 



---
##### M:GSoft.Dynamite.Logging.TraceLogger.#ctor(System.String,System.String,System.Boolean)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Logging.TraceLogger]] class. 

|Name | Description |
|-----|------|
|name: |The name.|
|Name | Description |
|-----|------|
|categoryName: |Name of the category.|
|Name | Description |
|-----|------|
|isDebugEnabled: |if set to `true` [is debug enabled].|


---
##### M:GSoft.Dynamite.Logging.TraceLogger.Debug(System.Object)

 Output the message at the Debug level. 

|Name | Description |
|-----|------|
|message: |The message to output.|


---
##### M:GSoft.Dynamite.Logging.TraceLogger.Debug(System.String,System.Object[])

 Output the formatted message at the Debug level. 

|Name | Description |
|-----|------|
|format: |The format to use.|
|Name | Description |
|-----|------|
|args: |The arguments to pass to the formatter.|


---
##### M:GSoft.Dynamite.Logging.TraceLogger.Info(System.Object)

 Output the message at the Info level. 

|Name | Description |
|-----|------|
|message: |The message to output.|


---
##### M:GSoft.Dynamite.Logging.TraceLogger.Info(System.String,System.Object[])

 Output the formatted message at the Info level. 

|Name | Description |
|-----|------|
|format: |The format to use.|
|Name | Description |
|-----|------|
|args: |The arguments to pass to the formatter.|


---
##### M:GSoft.Dynamite.Logging.TraceLogger.Warn(System.Object)

 Output the message at the Warn level. 

|Name | Description |
|-----|------|
|message: |The message to output.|


---
##### M:GSoft.Dynamite.Logging.TraceLogger.Warn(System.String,System.Object[])

 Output the formatted message at the Warn level. 

|Name | Description |
|-----|------|
|format: |The format to use.|
|Name | Description |
|-----|------|
|args: |The arguments to pass to the formatter.|


---
##### M:GSoft.Dynamite.Logging.TraceLogger.Error(System.Object)

 Output the message at the Error level. 

|Name | Description |
|-----|------|
|message: |The message to output.|


---
##### M:GSoft.Dynamite.Logging.TraceLogger.Error(System.String,System.Object[])

 Output the formatted message at the Error level. 

|Name | Description |
|-----|------|
|format: |The format to use.|
|Name | Description |
|-----|------|
|args: |The arguments to pass to the formatter.|


---
##### M:GSoft.Dynamite.Logging.TraceLogger.Fatal(System.Object)

 Output the message at the Fatal level. 

|Name | Description |
|-----|------|
|message: |The message to output.|


---
##### M:GSoft.Dynamite.Logging.TraceLogger.Fatal(System.String,System.Object[])

 Output the formatted message at the Fatal level. 

|Name | Description |
|-----|------|
|format: |The format to use.|
|Name | Description |
|-----|------|
|args: |The arguments to pass to the formatter.|


---
##### M:GSoft.Dynamite.Logging.TraceLogger.Exception(System.Exception)

 Output the information on an exception 

|Name | Description |
|-----|------|
|exceptionToLog: |The exception to log|


---
##### M:GSoft.Dynamite.Logging.TraceLogger.InnerLog(Microsoft.SharePoint.Administration.TraceSeverity,System.String,System.Object[])

 Logs to the ULS. 

|Name | Description |
|-----|------|
|traceSeverity: |The trace severity.|
|Name | Description |
|-----|------|
|message: |The message.|
|Name | Description |
|-----|------|
|args: |The message arguments.|


---
##### P:GSoft.Dynamite.Logging.TraceLogger.Name

 Gets or sets the name. 



---
##### P:GSoft.Dynamite.Logging.TraceLogger.IsDebugEnabled

 Returns TRUE if debug-level logging is enabled. 



---
##### P:GSoft.Dynamite.Logging.TraceLogger.CategoryName

 Gets the name of the category. 



---
# T:GSoft.Dynamite.Logging.TraceLoggerFactory

 The factory for Trace loggers. 



---
##### M:GSoft.Dynamite.Logging.TraceLoggerFactory.#ctor(System.String,System.Boolean)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Logging.TraceLoggerFactory]] class. 

|Name | Description |
|-----|------|
|categoryName: |Name of the category.|
|Name | Description |
|-----|------|
|isDebugEnabled: |if set to `true` sets if debug is enabled.|


---
##### M:GSoft.Dynamite.Logging.TraceLoggerFactory.Create(System.Type)

 Create the ILogger for a particular type. 

|Name | Description |
|-----|------|
|type: |The type to create the logger for.|
Returns:  The ILogger instance. 



---
##### M:GSoft.Dynamite.Logging.TraceLoggerFactory.Create(System.String)

 Create the ILogger for a particular name. 

|Name | Description |
|-----|------|
|name: |The name to create the logger for.|
Returns:  The ILogger instance. 



---
##### P:GSoft.Dynamite.Logging.TraceLoggerFactory.CategoryName

 Gets or sets the name of the category. 



---
##### P:GSoft.Dynamite.Logging.TraceLoggerFactory.IsDebugEnabled

 Gets or sets a value indicating whether this instance is debug enabled. 



---
# T:GSoft.Dynamite.Navigation.VariationNavigationHelper

 Catalog navigation context utility. Depends on HttpContext. 



---
# T:GSoft.Dynamite.Navigation.IVariationNavigationHelper

 Catalog navigation interface. 



---
##### M:GSoft.Dynamite.Navigation.IVariationNavigationHelper.GetPeerPageUrl(System.Uri,GSoft.Dynamite.Globalization.Variations.VariationLabelInfo)

 Get the peer url for a SharePoint page 

|Name | Description |
|-----|------|
|currentUrl: |The current page url|
|Name | Description |
|-----|------|
|label: |The target label to resolve|
Returns: The url of the peer page



---
##### M:GSoft.Dynamite.Navigation.IVariationNavigationHelper.GetPeerCatalogCategoryUrl(System.Uri,GSoft.Dynamite.Globalization.Variations.VariationLabelInfo)

 Get the peer url for a taxonomy navigation page (generated by a term set) 

|Name | Description |
|-----|------|
|currentUrl: |The current page url|
|Name | Description |
|-----|------|
|label: |The target label to resolve|
Returns: The url of the peer page



---
##### M:GSoft.Dynamite.Navigation.IVariationNavigationHelper.GetPeerCatalogItemUrl(System.Uri,GSoft.Dynamite.Globalization.Variations.VariationLabelInfo,System.String,System.String,System.String,System.String)

 Get the peer url for a page represents a cross site publishing catalog item 

|Name | Description |
|-----|------|
|currentUrl: |The current page url|
|Name | Description |
|-----|------|
|label: |The target label to resolve|
|Name | Description |
|-----|------|
|associationKeyManagedPropertyName: |The content association key search managed property name|
|Name | Description |
|-----|------|
|associationKeyValue: |The value of the content association key for the current item|
|Name | Description |
|-----|------|
|languageManagedPropertyName: |The language search managed property name|
|Name | Description |
|-----|------|
|catalogNavigationTermManagedPropertyName: |The navigation search managed property name used for the friendly url generation|
Returns: The url of the peer page



---
##### M:GSoft.Dynamite.Navigation.IVariationNavigationHelper.IsCurrentItem(System.Uri)

 Determines whether [is current item] [the specified item URL]. 

|Name | Description |
|-----|------|
|itemUrl: |The item URL.|
Returns: True if URL is the current catalog item.



---
##### P:GSoft.Dynamite.Navigation.IVariationNavigationHelper.CurrentNavigationContextType

 Determine the current navigation context type 

Returns: The current variation navigation context



---
##### M:GSoft.Dynamite.Navigation.VariationNavigationHelper.#ctor(GSoft.Dynamite.Logging.ILogger,GSoft.Dynamite.Navigation.INavigationHelper,GSoft.Dynamite.Search.ISearchHelper)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Navigation.VariationNavigationHelper]] class. 

|Name | Description |
|-----|------|
|logger: |The logger.|
|Name | Description |
|-----|------|
|navigationHelper: |The navigation helper.|
|Name | Description |
|-----|------|
|searchHelper: |The search helper.|


---
##### M:GSoft.Dynamite.Navigation.VariationNavigationHelper.IsCurrentItem(System.Uri)

 Determines whether [is current item] [the specified item URL]. 

|Name | Description |
|-----|------|
|itemUrl: |The item URL.|
Returns: True if URL is the current catalog item.



---
##### M:GSoft.Dynamite.Navigation.VariationNavigationHelper.GetPeerPageUrl(System.Uri,GSoft.Dynamite.Globalization.Variations.VariationLabelInfo)

 Get the peer url for a SharePoint page 

|Name | Description |
|-----|------|
|currentUrl: |The current page url|
|Name | Description |
|-----|------|
|label: |The target label to resolve|
Returns: The url of the peer page



---
##### M:GSoft.Dynamite.Navigation.VariationNavigationHelper.GetPeerCatalogCategoryUrl(System.Uri,GSoft.Dynamite.Globalization.Variations.VariationLabelInfo)

 Get the peer url for a taxonomy navigation page (generated by a term set) 

|Name | Description |
|-----|------|
|currentUrl: |The current page url|
|Name | Description |
|-----|------|
|label: |The target label to resolve|
Returns: The url of the peer page



---
##### M:GSoft.Dynamite.Navigation.VariationNavigationHelper.GetPeerCatalogItemUrl(System.Uri,GSoft.Dynamite.Globalization.Variations.VariationLabelInfo,System.String,System.String,System.String,System.String)

 Get the peer url for a page represents a cross site publishing catalog item 

|Name | Description |
|-----|------|
|currentUrl: |The current page url|
|Name | Description |
|-----|------|
|label: |The target label to resolve|
|Name | Description |
|-----|------|
|associationKeyManagedPropertyName: |The content association key search managed property name|
|Name | Description |
|-----|------|
|associationKeyValue: |The value of the content association key for the current item|
|Name | Description |
|-----|------|
|languageManagedPropertyName: |The language search managed property name|
|Name | Description |
|-----|------|
|catalogNavigationTermManagedPropertyName: |The navigation search managed property name used for the friendly url generation|
Returns: The url of the peer page



---
##### P:GSoft.Dynamite.Navigation.VariationNavigationHelper.CurrentNavigationContextType

 Determine the current navigation context type 

Returns: The current variation navigation context



---
# T:GSoft.Dynamite.Navigation.VariationNavigationType

 Catalog navigation type 



---
##### F:GSoft.Dynamite.Navigation.VariationNavigationType.None

 Type not determined 



---
##### F:GSoft.Dynamite.Navigation.VariationNavigationType.CategoryPage

 The category page 



---
##### F:GSoft.Dynamite.Navigation.VariationNavigationType.ItemPage

 The item page 



---
# T:GSoft.Dynamite.Fields.Constants.PublishingFields

 Site column constants for Publishing (OOTB) content types 



---
##### F:GSoft.Dynamite.Fields.Constants.PublishingFields.ModerationStatusName

 ModerationStatus field internal name 



---
##### F:GSoft.Dynamite.Fields.Constants.PublishingFields.PublishingPageContentName

 PublishingPageContent field internal name 



---
##### F:GSoft.Dynamite.Fields.Constants.PublishingFields.PublishingPageLayoutName

 PublishingPageLayout field internal name 



---
##### F:GSoft.Dynamite.Fields.Constants.PublishingFields.PublishingStartDateName

 PublishingStartDate field internal name 



---
##### F:GSoft.Dynamite.Fields.Constants.PublishingFields.PublishingEndDateName

 PublishingEndDate field internal name 



---
##### F:GSoft.Dynamite.Fields.Constants.PublishingFields.ArticleStartDateName

 ArticleStartDate field internal name 



---
##### F:GSoft.Dynamite.Fields.Constants.PublishingFields.AutomaticUpdateName

 Reusable Content AutomaticUpdate name 



---
##### F:GSoft.Dynamite.Fields.Constants.PublishingFields.ShowInRibbonName

 Reusable Content ShowInRibbon name 



---
##### F:GSoft.Dynamite.Fields.Constants.PublishingFields.ReusableHtmlName

 Reusable Content ReusableHtml name 



---
##### F:GSoft.Dynamite.Fields.Constants.PublishingFields.ContentCategoryName

 Reusable Content ContentCategory name 



---
##### F:GSoft.Dynamite.Fields.Constants.PublishingFields.PublishingContactName

 PublishingContact name 



---
##### F:GSoft.Dynamite.Fields.Constants.PublishingFields.PublishingPageImageName

 PublishingPageImage name 



---
##### F:GSoft.Dynamite.Fields.Constants.PublishingFields.BrowserTitleName

 BrowserTitle name 



---
##### F:GSoft.Dynamite.Fields.Constants.PublishingFields.MetaDescriptionName

 MetaDescription name 



---
##### F:GSoft.Dynamite.Fields.Constants.PublishingFields.MetaKeywordsName

 MetaKeywords name 



---
##### F:GSoft.Dynamite.Fields.Constants.PublishingFields.HideFromInternetSearchEnginesName

 HideFromInternetSearchEngines name 



---
##### P:GSoft.Dynamite.Fields.Constants.PublishingFields.ModerationStatus

 ModerationStatus field info (OOTB type = ModStat) 



---
##### P:GSoft.Dynamite.Fields.Constants.PublishingFields.PublishingPageContent

 PublishingPageContent field info (OOTB type = HTML) 



---
##### P:GSoft.Dynamite.Fields.Constants.PublishingFields.PublishingPageLayout

 PublishingPageLayout field info (OOTB type = URL) 



---
##### P:GSoft.Dynamite.Fields.Constants.PublishingFields.PublishingStartDate

 PublishingStartDate field info (OOTB type = DateTime) 



---
##### P:GSoft.Dynamite.Fields.Constants.PublishingFields.PublishingEndDate

 PublishingEndDate field info (OOTB type = DateTime) 



---
##### P:GSoft.Dynamite.Fields.Constants.PublishingFields.ArticleStartDate

 ArticleStartDate field info (OOTB type = DateTime, Format = DateOnly) 



---
##### P:GSoft.Dynamite.Fields.Constants.PublishingFields.AutomaticUpdate

 Reusable Content AutomaticUpdate field (OOTB type = Boolean) 



---
##### P:GSoft.Dynamite.Fields.Constants.PublishingFields.ShowInRibbon

 Reusable Content ShowInRibbon name (OOTB type = Boolean) 



---
##### P:GSoft.Dynamite.Fields.Constants.PublishingFields.ReusableHtml

 Reusable Content ReusableHtml name (OOTB type = HTML) 



---
##### P:GSoft.Dynamite.Fields.Constants.PublishingFields.ContentCategory

 Reusable Content ContentCategory name (OOTB type = Choice) 



---
##### P:GSoft.Dynamite.Fields.Constants.PublishingFields.PublishingContact

 PublishingContact field info (OOTB type = User) 



---
##### P:GSoft.Dynamite.Fields.Constants.PublishingFields.PublishingPageImage

 PublishingPageImage field info (OOTB type = Image) 



---
##### P:GSoft.Dynamite.Fields.Constants.PublishingFields.BrowserTitle

 BrowserTitle field info (OOTB type = string) 



---
##### P:GSoft.Dynamite.Fields.Constants.PublishingFields.MetaDescription

 MetaDescription field info (OOTB type = string) 



---
##### P:GSoft.Dynamite.Fields.Constants.PublishingFields.MetaKeywords

 MetaKeywords field info (OOTB type = string) 



---
##### P:GSoft.Dynamite.Fields.Constants.PublishingFields.HideFromInternetSearchEngines

 HideFromInternetSearchEngines field info (OOTB type = string) 



---
# T:GSoft.Dynamite.Branding.ComposedLookRepository

 Composed look repository 



---
# T:GSoft.Dynamite.Branding.IComposedLookRepository

 Composed look repository interface 



---
##### M:GSoft.Dynamite.Branding.IComposedLookRepository.GetById(Microsoft.SharePoint.SPWeb,System.Int32)

 Gets the composed look by id. 

|Name | Description |
|-----|------|
|web: |The web.|
|Name | Description |
|-----|------|
|id: |The id.|
Returns: The composed look.



---
##### M:GSoft.Dynamite.Branding.IComposedLookRepository.GetByName(Microsoft.SharePoint.SPWeb,System.String)

 Retrieves a composed look by name. 

|Name | Description |
|-----|------|
|web: |The current web.|
|Name | Description |
|-----|------|
|name: |The name of the composed look.|
Returns:  Returns a composed look by name. 



---
##### M:GSoft.Dynamite.Branding.IComposedLookRepository.Create(Microsoft.SharePoint.SPWeb,GSoft.Dynamite.Branding.Entities.ComposedLook)

 Creates the specified composed look. 

|Name | Description |
|-----|------|
|web: |The web.|
|Name | Description |
|-----|------|
|entity: |The entity.|
Returns: The newly created composed look.



---
##### M:GSoft.Dynamite.Branding.IComposedLookRepository.Update(Microsoft.SharePoint.SPWeb,GSoft.Dynamite.Branding.Entities.ComposedLook)

 Updates the specified composed look. 

|Name | Description |
|-----|------|
|web: |The web.|
|Name | Description |
|-----|------|
|entity: |The entity.|


---
##### M:GSoft.Dynamite.Branding.IComposedLookRepository.Delete(Microsoft.SharePoint.SPWeb,GSoft.Dynamite.Branding.Entities.ComposedLook)

 Deletes the specified composed look. 

|Name | Description |
|-----|------|
|web: |The web.|
|Name | Description |
|-----|------|
|entity: |The entity.|


---
##### M:GSoft.Dynamite.Branding.ComposedLookRepository.#ctor(GSoft.Dynamite.Binding.ISharePointEntityBinder)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Branding.ComposedLookRepository]] class. 

|Name | Description |
|-----|------|
|binder: |The binder.|


---
##### M:GSoft.Dynamite.Branding.ComposedLookRepository.GetById(Microsoft.SharePoint.SPWeb,System.Int32)

 Gets the composed look by id. 

|Name | Description |
|-----|------|
|web: |The web.|
|Name | Description |
|-----|------|
|id: |The id.|
Returns: The composed look.



---
##### M:GSoft.Dynamite.Branding.ComposedLookRepository.GetByName(Microsoft.SharePoint.SPWeb,System.String)

 Retrieves a composed look by name. 

|Name | Description |
|-----|------|
|web: |The current web.|
|Name | Description |
|-----|------|
|name: |The name of the composed look.|
Returns:  Returns a composed look by name. 



---
##### M:GSoft.Dynamite.Branding.ComposedLookRepository.Create(Microsoft.SharePoint.SPWeb,GSoft.Dynamite.Branding.Entities.ComposedLook)

 Creates the specified composed look. 

|Name | Description |
|-----|------|
|web: |The web.|
|Name | Description |
|-----|------|
|entity: |The entity.|
Returns:  The newly created composed look. 



---
##### M:GSoft.Dynamite.Branding.ComposedLookRepository.Update(Microsoft.SharePoint.SPWeb,GSoft.Dynamite.Branding.Entities.ComposedLook)

 Updates the specified composed look. 

|Name | Description |
|-----|------|
|web: |The web.|
|Name | Description |
|-----|------|
|entity: |The entity.|


---
##### M:GSoft.Dynamite.Branding.ComposedLookRepository.Delete(Microsoft.SharePoint.SPWeb,GSoft.Dynamite.Branding.Entities.ComposedLook)

 Deletes the specified composed look. 

|Name | Description |
|-----|------|
|web: |The web.|
|Name | Description |
|-----|------|
|entity: |The entity.|


---
# T:GSoft.Dynamite.Branding.Entities.ComposedLook

 A composed look. 



---
##### M:GSoft.Dynamite.Branding.Entities.ComposedLook.#ctor

 Initializes a new instance of the [[|T:GSoft.Dynamite.Branding.Entities.ComposedLook]] class. 



---
##### M:GSoft.Dynamite.Branding.Entities.ComposedLook.#ctor(Microsoft.SharePoint.SPWeb,System.String,System.String,System.String)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Branding.Entities.ComposedLook]] class and appends the web's server relative url. 

|Name | Description |
|-----|------|
|web: |The web.|
|Name | Description |
|-----|------|
|name: |The name.|
|Name | Description |
|-----|------|
|masterPagePath: |The web relative master page URL path (ex: /_catalogs/masterpage/custom.master).|
|Name | Description |
|-----|------|
|themePath: |The web relative theme URL path (ex: /_catalogs/theme/15/custom.spcolor).|


---
##### M:GSoft.Dynamite.Branding.Entities.ComposedLook.#ctor(Microsoft.SharePoint.SPWeb,System.String,System.String,System.String,System.String)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Branding.Entities.ComposedLook]] class and appends the web's server relative url. 

|Name | Description |
|-----|------|
|web: |The web.|
|Name | Description |
|-----|------|
|name: |The name.|
|Name | Description |
|-----|------|
|masterPagePath: |The web relative master page URL path (ex: /_catalogs/masterpage/custom.master).|
|Name | Description |
|-----|------|
|themePath: |The web relative theme URL path (ex: /_catalogs/theme/15/custom.spcolor).|
|Name | Description |
|-----|------|
|fontSchemePath: |The web relative font scheme URL path (ex: /_catalogs/theme/15/custom.spfont).|


---
##### M:GSoft.Dynamite.Branding.Entities.ComposedLook.#ctor(Microsoft.SharePoint.SPWeb,System.String,System.String,System.String,System.String,System.String,System.Int32)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Branding.Entities.ComposedLook]] class and appends the web's server relative url. 

|Name | Description |
|-----|------|
|web: |The web.|
|Name | Description |
|-----|------|
|name: |The name.|
|Name | Description |
|-----|------|
|masterPagePath: |The web relative master page URL path (ex: /_catalogs/masterpage/custom.master).|
|Name | Description |
|-----|------|
|themePath: |The web relative theme URL path (ex: /_catalogs/theme/15/custom.spcolor).|
|Name | Description |
|-----|------|
|fontSchemePath: |The web relative font scheme URL path (ex: /_catalogs/theme/15/custom.spfont).|
|Name | Description |
|-----|------|
|imagePath: |The web relative image URL path (ex: /_layouts/15/images/custom.jpg).|
|Name | Description |
|-----|------|
|displayOrder: |The display order in the list.|


---
##### P:GSoft.Dynamite.Branding.Entities.ComposedLook.Name

 Gets or sets the name. 

 The name. 



---
##### P:GSoft.Dynamite.Branding.Entities.ComposedLook.DisplayOrder

 Gets or sets the display order. 

 The display order. 



---
##### P:GSoft.Dynamite.Branding.Entities.ComposedLook.MasterPagePath

 Gets or sets the master page path. 

 The master page path. 



---
##### P:GSoft.Dynamite.Branding.Entities.ComposedLook.ImagePath

 Gets or sets the image path. 

 The image path. 



---
##### P:GSoft.Dynamite.Branding.Entities.ComposedLook.ThemePath

 Gets or sets the theme path. 

 The theme path. 



---
##### P:GSoft.Dynamite.Branding.Entities.ComposedLook.FontSchemePath

 Gets or sets the font scheme path. 

 The font scheme path. 



---
# T:GSoft.Dynamite.Caml.IQueryHelper

 Helps with building CAML queries 



---
##### M:GSoft.Dynamite.Caml.IQueryHelper.ViewFieldsForEntityType(System.Type)

 Returns a string corresponding the the ViewFields attribute of a SPQuery with all the properties of a particular Entity 

|Name | Description |
|-----|------|
|entityType: |The type of the entity|
Returns: A string representing the list of view fields



---
##### M:GSoft.Dynamite.Caml.IQueryHelper.TrimIfNotNullOrEmpty(System.String)

 Trimming utility for rich text content returned from SPQueries 

|Name | Description |
|-----|------|
|toTrim: |The content to trim|
Returns: The trimmed string



---
##### M:GSoft.Dynamite.Caml.IQueryHelper.TermFilter(Microsoft.SharePoint.SPList,System.String,Microsoft.SharePoint.Taxonomy.Term,System.Boolean)

 Generates a SPQuery filter for Taxonomy Term 

|Name | Description |
|-----|------|
|list: |The list over which the query will be done|
|Name | Description |
|-----|------|
|taxonomyFieldInternalName: |The name of the site column associated with the term set|
|Name | Description |
|-----|------|
|term: |Term to match for|
|Name | Description |
|-----|------|
|includeDescendants: |Whether the Term's child terms should be query hits as well|
Returns: The SPQuery filter



---
##### M:GSoft.Dynamite.Caml.IQueryHelper.TermFilter(Microsoft.SharePoint.SPList,System.String,System.Collections.Generic.IList{Microsoft.SharePoint.Taxonomy.Term},System.Boolean)

 Generates a SPQuery filter for Taxonomy Term 

|Name | Description |
|-----|------|
|list: |The list over which the query will be done|
|Name | Description |
|-----|------|
|taxonomyFieldInternalName: |The name of the site column associated with the term set|
|Name | Description |
|-----|------|
|terms: |List of terms for why we want to match in an OR fashion|
|Name | Description |
|-----|------|
|includeDescendants: |Whether the Term's child terms should be query hits as well|
Returns: The SPQuery filter



---
##### M:GSoft.Dynamite.Caml.IQueryHelper.TermFilter(Microsoft.SharePoint.SPList,System.String,System.String,System.String,System.Boolean)

 Generates a SPQuery filter for Taxonomy Term from the site-collection-reserved term store group 

|Name | Description |
|-----|------|
|list: |The list over which the query will be done|
|Name | Description |
|-----|------|
|taxonomyFieldInternalName: |The name of the site column associated with the term set|
|Name | Description |
|-----|------|
|termSetName: |Name of the term set|
|Name | Description |
|-----|------|
|termLabel: |Label by which to find the term (dupes not supported)|
|Name | Description |
|-----|------|
|includeDescendants: |Whether the Term's child terms should be query hits as well|
Returns:  The SPQuery filter 



---
##### M:GSoft.Dynamite.Caml.IQueryHelper.TermFilter(Microsoft.SharePoint.SPList,System.String,System.String,System.String,System.String,System.Boolean)

 Generates a SPQuery filter for Taxonomy Term in a global farm term store group 

|Name | Description |
|-----|------|
|list: |The list over which the query will be done|
|Name | Description |
|-----|------|
|taxonomyFieldInternalName: |The name of the site column associated with the term set|
|Name | Description |
|-----|------|
|termStoreGroupName: |Name of the global farm term store group|
|Name | Description |
|-----|------|
|termSetName: |Name of the term set|
|Name | Description |
|-----|------|
|termLabel: |Label by which to find the term (dupes not supported)|
|Name | Description |
|-----|------|
|includeDescendants: |Whether the Term's child terms should be query hits as well|
Returns:  The SPQuery filter 



---
##### P:GSoft.Dynamite.Caml.IQueryHelper.NowInCAML

 Gets the now in CAML. 

The now in CAML.



---
# T:GSoft.Dynamite.Repositories.IRepository`1

 Interface for Generic Repository 

# T

The Type that the Repository will serve

---


---
##### M:GSoft.Dynamite.Repositories.IRepository`1.GetById(Microsoft.SharePoint.SPWeb,System.Int32)

 Retrieves an entity by id 

|Name | Description |
|-----|------|
|web: |The current web|
|Name | Description |
|-----|------|
|id: |Id the list item|
Returns: Returns an entity



---
##### M:GSoft.Dynamite.Repositories.IRepository`1.Create(Microsoft.SharePoint.SPWeb,`0)

 Creates a new entity 

|Name | Description |
|-----|------|
|web: |The current web|
|Name | Description |
|-----|------|
|entity: |The entity|


---
##### M:GSoft.Dynamite.Repositories.IRepository`1.Update(Microsoft.SharePoint.SPWeb,`0)

 Update the entity 

|Name | Description |
|-----|------|
|web: |The current web|
|Name | Description |
|-----|------|
|entity: |The entity to update|


---
##### M:GSoft.Dynamite.Repositories.IRepository`1.Publish(Microsoft.SharePoint.SPWeb,`0,System.String)

 Publish the entity 

|Name | Description |
|-----|------|
|web: |The current web|
|Name | Description |
|-----|------|
|entity: |The entity to update|
|Name | Description |
|-----|------|
|comment: |The publishing comment|


---
##### M:GSoft.Dynamite.Repositories.IRepository`1.Approve(Microsoft.SharePoint.SPWeb,`0,System.String)

 Approve the entity 

|Name | Description |
|-----|------|
|web: |The current web|
|Name | Description |
|-----|------|
|entity: |The entity to update|
|Name | Description |
|-----|------|
|comment: |The Approval comment|


---
##### M:GSoft.Dynamite.Repositories.IRepository`1.Delete(Microsoft.SharePoint.SPWeb,`0)

 Delete a configuration value 

|Name | Description |
|-----|------|
|web: |The current web|
|Name | Description |
|-----|------|
|entity: |The entity|


---
# T:GSoft.Dynamite.Lists.ListLocator

 Utility to find lists 



---
##### M:GSoft.Dynamite.Lists.ListLocator.#ctor(GSoft.Dynamite.Globalization.IResourceLocator,GSoft.Dynamite.Logging.ILogger)

 Creates a list finder 

|Name | Description |
|-----|------|
|resources: |The resource locator|
|Name | Description |
|-----|------|
|logger: |The Logger|


---
##### M:GSoft.Dynamite.Lists.ListLocator.GetByUrl(Microsoft.SharePoint.SPWeb,System.Uri)

 Find a list by its web-relative url 

|Name | Description |
|-----|------|
|web: |The context's web|
|Name | Description |
|-----|------|
|listUrl: |The web-relative path to the list|
Returns: The list



---
##### M:GSoft.Dynamite.Lists.ListLocator.GetByUrl(Microsoft.SharePoint.SPWeb,System.String)

 Find a list by its web-relative url 

|Name | Description |
|-----|------|
|web: |The context's web|
|Name | Description |
|-----|------|
|listUrl: |The web-relative path to the list|
Returns: The list



---
##### M:GSoft.Dynamite.Lists.ListLocator.GetByNameResourceKey(Microsoft.SharePoint.SPWeb,System.String)

 Find a list by its name's resource key. The web's Language will be used to resolve the name of the list. 

|Name | Description |
|-----|------|
|web: |The context's web|
|Name | Description |
|-----|------|
|listNameResourceKey: |The web-relative path to the list|
Returns: The list



---
##### M:GSoft.Dynamite.Lists.ListLocator.TryGetList(Microsoft.SharePoint.SPWeb,System.String)

 Attempts to find a list by trying to match with: 1) the name of the list, 2) the web-relative URL of the list, 3) the list's root folder name (relative to /Lists/), 4) by resolving the list's title through its resource key 

|Name | Description |
|-----|------|
|web: |The web in which we should look for the list.|
|Name | Description |
|-----|------|
|titleOrUrlOrResourceString: | Can be 1) list title or 2) the web-relative URL of the list or 3) the list's root folder name (i.e. the list's /Lists/-relative URL) or 4) a resource string formatted like "$Resources:Resource.File.Name,TitleResource.Key" or 5) the list's title resource key (i.e. TitleResource.Key only). |
Returns: The list if it was found, null otherwise.



---
# T:GSoft.Dynamite.Caml.QueryHelper

 Utility to help build SPQuery filter strings 



---
##### M:GSoft.Dynamite.Caml.QueryHelper.#ctor(GSoft.Dynamite.Taxonomy.ITaxonomyService,GSoft.Dynamite.Logging.ILogger)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Caml.QueryHelper]] class. 

|Name | Description |
|-----|------|
|taxonomyService: |The taxonomy service.|
|Name | Description |
|-----|------|
|logger: |The logger.|


---
##### M:GSoft.Dynamite.Caml.QueryHelper.ViewFieldsForEntityType(System.Type)

 Returns a string corresponding the the ViewFields attribute of a SPQuery with all the properties of a particular Entity 

|Name | Description |
|-----|------|
|entityType: |The type of the entity|
Returns: A string representing the list of view fields



---
##### M:GSoft.Dynamite.Caml.QueryHelper.TrimIfNotNullOrEmpty(System.String)

 Trimming utility for rich text content returned from SPQueries 

|Name | Description |
|-----|------|
|toTrim: |The content to trim|
Returns: The trimmed string



---
##### M:GSoft.Dynamite.Caml.QueryHelper.TermFilter(Microsoft.SharePoint.SPList,System.String,Microsoft.SharePoint.Taxonomy.Term,System.Boolean)

 Generates a SPQuery filter for Taxonomy Term 

|Name | Description |
|-----|------|
|list: |The list over which the query will be done|
|Name | Description |
|-----|------|
|taxonomyFieldInternalName: |The name of the site column associated with the term set|
|Name | Description |
|-----|------|
|term: |Term to match for|
|Name | Description |
|-----|------|
|includeDescendants: |Whether the Term's child terms should be query hits as well|
Returns: The SPQuery filter



---
##### M:GSoft.Dynamite.Caml.QueryHelper.TermFilter(Microsoft.SharePoint.SPList,System.String,System.Collections.Generic.IList{Microsoft.SharePoint.Taxonomy.Term},System.Boolean)

 Generates a SPQuery filter for Taxonomy Term 

|Name | Description |
|-----|------|
|list: |The list over which the query will be done|
|Name | Description |
|-----|------|
|taxonomyFieldInternalName: |The name of the site column associated with the term set|
|Name | Description |
|-----|------|
|terms: |List of terms for why we want to match in an OR fashion|
|Name | Description |
|-----|------|
|includeDescendants: |Whether the Term's child terms should be query hits as well|
Returns: The SPQuery filter



---
##### M:GSoft.Dynamite.Caml.QueryHelper.TermFilter(Microsoft.SharePoint.SPList,System.String,System.String,System.String,System.Boolean)

 Generates a SPQuery filter for Taxonomy Term from the site-collection-reserved term store group 

|Name | Description |
|-----|------|
|list: |The list over which the query will be done|
|Name | Description |
|-----|------|
|taxonomyFieldInternalName: |The name of the site column associated with the term set|
|Name | Description |
|-----|------|
|termSetName: |Name of the term set|
|Name | Description |
|-----|------|
|termLabel: |Label by which to find the term (dupes not supported)|
|Name | Description |
|-----|------|
|includeDescendants: |Whether the Term's child terms should be query hits as well|
Returns:  The SPQuery filter 



---
##### M:GSoft.Dynamite.Caml.QueryHelper.TermFilter(Microsoft.SharePoint.SPList,System.String,System.String,System.String,System.String,System.Boolean)

 Generates a SPQuery filter for Taxonomy Term in a global farm term store group 

|Name | Description |
|-----|------|
|list: |The list over which the query will be done|
|Name | Description |
|-----|------|
|taxonomyFieldInternalName: |The name of the site column associated with the term set|
|Name | Description |
|-----|------|
|termStoreGroupName: |Name of the global farm term store group|
|Name | Description |
|-----|------|
|termSetName: |Name of the term set|
|Name | Description |
|-----|------|
|termLabel: |Label by which to find the term (dupes not supported)|
|Name | Description |
|-----|------|
|includeDescendants: |Whether the Term's child terms should be query hits as well|
Returns:  The SPQuery filter 



---
##### P:GSoft.Dynamite.Caml.QueryHelper.NowInCAML

 Gets the now in CAML. 

The now in CAML.



---
# T:GSoft.Dynamite.ContentTypes.ContentTypeInfo

 Encapsulates Content Type metadata and structure information 



---
##### M:GSoft.Dynamite.ContentTypes.ContentTypeInfo.#ctor

 Default constructor for ContentTypeInfo for serialization purposes 



---
##### M:GSoft.Dynamite.ContentTypes.ContentTypeInfo.#ctor(System.String,System.String,System.String,System.String)

 Initializes a new ContentTypeInfo 

|Name | Description |
|-----|------|
|contentTypeId: |The content type identifier|
|Name | Description |
|-----|------|
|displayNameResourceKey: |Display name resource key|
|Name | Description |
|-----|------|
|descriptionResourceKey: |Description resource key|
|Name | Description |
|-----|------|
|groupResourceKey: |Content group resource key|


---
##### M:GSoft.Dynamite.ContentTypes.ContentTypeInfo.#ctor(System.String,System.String,System.String,System.String,System.String)

 Initializes a new ContentTypeInfo 

|Name | Description |
|-----|------|
|contentTypeId: |The content type identifier|
|Name | Description |
|-----|------|
|displayNameResourceKey: |Display name resource key|
|Name | Description |
|-----|------|
|descriptionResourceKey: |Description resource key|
|Name | Description |
|-----|------|
|groupResourceKey: |Content group resource key|
|Name | Description |
|-----|------|
|resourceFileName: |Name of the resource file.|


---
##### M:GSoft.Dynamite.ContentTypes.ContentTypeInfo.#ctor(Microsoft.SharePoint.SPContentTypeId,System.String,System.String,System.String)

 Initializes a new ContentTypeInfo 

|Name | Description |
|-----|------|
|contentTypeId: |The content type identifier|
|Name | Description |
|-----|------|
|displayNameResourceKey: |Display name resource key|
|Name | Description |
|-----|------|
|descriptionResourceKey: |Description resource key|
|Name | Description |
|-----|------|
|groupResourceKey: |Content group resource key|


---
##### M:GSoft.Dynamite.ContentTypes.ContentTypeInfo.#ctor(Microsoft.SharePoint.SPContentTypeId,System.String,System.String,System.String,System.String)

 Initializes a new ContentTypeInfo 

|Name | Description |
|-----|------|
|contentTypeId: |The content type identifier|
|Name | Description |
|-----|------|
|displayNameResourceKey: |Display name resource key|
|Name | Description |
|-----|------|
|descriptionResourceKey: |Description resource key|
|Name | Description |
|-----|------|
|groupResourceKey: |Content group resource key|
|Name | Description |
|-----|------|
|resourceFileName: |Name of the resource file.|


---
##### P:GSoft.Dynamite.ContentTypes.ContentTypeInfo.ContentTypeId

 The content type identifier 



---
##### P:GSoft.Dynamite.ContentTypes.ContentTypeInfo.ContentTypeIdAsString

 String representation of the content type ID, convenient for serialization/deserialization. 



---
##### P:GSoft.Dynamite.ContentTypes.ContentTypeInfo.Fields

 Field description for all of the content type's fields (not including fields from parent content types) 



---
# T:GSoft.Dynamite.Serializers.ISerializer

 Interface to any serializer 



---
##### M:GSoft.Dynamite.Serializers.ISerializer.Serialize(System.Object)

 The serialize method. 

|Name | Description |
|-----|------|
|valueToSerialize: | The object to serialize. |
Returns:  The serialized string 



---
##### M:GSoft.Dynamite.Serializers.ISerializer.Deserialize``1(System.String)

 The deserialize. 

|Name | Description |
|-----|------|
|json: |The JSON.|
# T

The type to deserialize to

---
Returns:  The [[|!:T]] The object type to cast to. 



---
# T:GSoft.Dynamite.Serializers.JavaScriptSerializer

 The JavaScript serializer. 



---
##### M:GSoft.Dynamite.Serializers.JavaScriptSerializer.#ctor

 Initializes a new instance of the [[|T:GSoft.Dynamite.Serializers.JavaScriptSerializer]] class. 



---
##### M:GSoft.Dynamite.Serializers.JavaScriptSerializer.Serialize(System.Object)

 The serialize. 

|Name | Description |
|-----|------|
|valueToSerialize: | The object to serialize. |
Returns:  The [[|T:System.String]]. 



---
##### M:GSoft.Dynamite.Serializers.JavaScriptSerializer.Deserialize``1(System.String)

 The deserialize method. 

|Name | Description |
|-----|------|
|json: | The JSON to deserialize. |
# T

 The type to deserialize 

---
Returns:  The deserialized object. 



---
# T:GSoft.Dynamite.Serializers.JsonNetSerializer

 The service stack serializer. 



---
##### M:GSoft.Dynamite.Serializers.JsonNetSerializer.Serialize(System.Object)

 The serialize. 

|Name | Description |
|-----|------|
|valueToSerialize: | The object to serialize. |
Returns:  The [[|T:System.String]]. 



---
##### M:GSoft.Dynamite.Serializers.JsonNetSerializer.Deserialize``1(System.String)

 The deserialize method. 

|Name | Description |
|-----|------|
|json: | The JSON to deserialize. |
# T

 The type to deserialize 

---
Returns:  The deserialized object. 



---
# T:GSoft.Dynamite.Serializers.XmlHelper

 Helper to work with Xml 



---
##### M:GSoft.Dynamite.Serializers.XmlHelper.#ctor(GSoft.Dynamite.Logging.ILogger)

 The default constructor 

|Name | Description |
|-----|------|
|logger: |The logger|


---
##### M:GSoft.Dynamite.Serializers.XmlHelper.CreateXmlElementInnerTextFromString(System.String)

 Method to create a XmlElement from a string. We put the string in the InnerText because the SharePoint API only reads that property 

|Name | Description |
|-----|------|
|xml: |The xml content|
Returns: An XmlElement if the xml was parsed.



---
# T:GSoft.Dynamite.ServiceLocator.AddOn.AddOnProvidedServiceLocator





---
# T:GSoft.Dynamite.ServiceLocator.ISharePointServiceLocator





---
##### M:GSoft.Dynamite.ServiceLocator.ISharePointServiceLocator.BeginLifetimeScope



Returns: A new child lifetime scope which should be disposed by the caller.



---
##### M:GSoft.Dynamite.ServiceLocator.ISharePointServiceLocator.BeginLifetimeScope(Microsoft.SharePoint.SPFeature)



|Name | Description |
|-----|------|
|feature: |The current feature context from which we are requesting a child lifetime scope|
Returns: A new child lifetime scope which should be disposed by the caller.



---
##### M:GSoft.Dynamite.ServiceLocator.ISharePointServiceLocator.BeginLifetimeScope(Microsoft.SharePoint.SPWeb)



|Name | Description |
|-----|------|
|web: |The current web from which we are requesting a child lifetime scope|
Returns: A new child lifetime scope which should be disposed by the caller.



---
##### M:GSoft.Dynamite.ServiceLocator.ISharePointServiceLocator.BeginLifetimeScope(Microsoft.SharePoint.SPSite)



|Name | Description |
|-----|------|
|site: |The current site collection from which we are requesting a child lifetime scope|
Returns: A new child lifetime scope which should be disposed by the caller.



---
##### M:GSoft.Dynamite.ServiceLocator.ISharePointServiceLocator.BeginLifetimeScope(Microsoft.SharePoint.Administration.SPWebApplication)



|Name | Description |
|-----|------|
|webApplication: |The current context's web application|
Returns: A new child lifetime scope which should be disposed by the caller.



---
##### M:GSoft.Dynamite.ServiceLocator.ISharePointServiceLocator.BeginLifetimeScope(Microsoft.SharePoint.Administration.SPFarm)



|Name | Description |
|-----|------|
|farm: |The current context's farm|
Returns: A new child lifetime scope which should be disposed by the caller.



---
##### P:GSoft.Dynamite.ServiceLocator.ISharePointServiceLocator.Current





---
##### F:GSoft.Dynamite.ServiceLocator.AddOn.AddOnProvidedServiceLocator.KeyServiceLocatorAssemblyName

 Constant for the KeyServiceLocator Assembly name 



---
##### M:GSoft.Dynamite.ServiceLocator.AddOn.AddOnProvidedServiceLocator.BeginLifetimeScope



Returns: A new child lifetime scope which should be disposed by the caller.



---
##### M:GSoft.Dynamite.ServiceLocator.AddOn.AddOnProvidedServiceLocator.BeginLifetimeScope(Microsoft.SharePoint.SPFeature)



|Name | Description |
|-----|------|
|feature: |The current feature context from which we are requesting a child lifetime scope|
Returns: A new child lifetime scope which should be disposed by the caller.



---
##### M:GSoft.Dynamite.ServiceLocator.AddOn.AddOnProvidedServiceLocator.BeginLifetimeScope(Microsoft.SharePoint.SPWeb)



|Name | Description |
|-----|------|
|web: |The current web from which we are requesting a child lifetime scope|
Returns: A new child lifetime scope which should be disposed by the caller.



---
##### M:GSoft.Dynamite.ServiceLocator.AddOn.AddOnProvidedServiceLocator.BeginLifetimeScope(Microsoft.SharePoint.SPSite)



|Name | Description |
|-----|------|
|site: |The current site collection from which we are requesting a child lifetime scope|
Returns: A new child lifetime scope which should be disposed by the caller.



---
##### M:GSoft.Dynamite.ServiceLocator.AddOn.AddOnProvidedServiceLocator.BeginLifetimeScope(Microsoft.SharePoint.Administration.SPWebApplication)



|Name | Description |
|-----|------|
|webApplication: |The current context's web application|
Returns: A new child lifetime scope which should be disposed by the caller.



---
##### M:GSoft.Dynamite.ServiceLocator.AddOn.AddOnProvidedServiceLocator.BeginLifetimeScope(Microsoft.SharePoint.Administration.SPFarm)



|Name | Description |
|-----|------|
|farm: |The current context's farm|
Returns: A new child lifetime scope which should be disposed by the caller.



---
##### M:GSoft.Dynamite.ServiceLocator.AddOn.AddOnProvidedServiceLocator.EnsureServiceLocatorAccessor(Microsoft.SharePoint.SPWeb,Microsoft.SharePoint.SPSite,Microsoft.SharePoint.Administration.SPWebApplication,Microsoft.SharePoint.Administration.SPFarm)

 Triggers ServiceLocator bootstrapping (scans the GAC for assemblies with a name that matches *.ServiceLocator.DLL, by convention). 

|Name | Description |
|-----|------|
|web: |The context's SPWeb. Keep null if none available.|
|Name | Description |
|-----|------|
|site: |The context's SPSite. Keep null if none available.|
|Name | Description |
|-----|------|
|webApplication: |The context's SPWebApplication. Keep null if none available.|
|Name | Description |
|-----|------|
|farm: |The context's SPFarm. Keep null if none available.|


---
##### M:GSoft.Dynamite.ServiceLocator.AddOn.AddOnProvidedServiceLocator.FindServiceLocatorAccessorTypeNameFromMostSpecificPropertyBag(Microsoft.SharePoint.SPWeb,Microsoft.SharePoint.SPSite,Microsoft.SharePoint.Administration.SPWebApplication,Microsoft.SharePoint.Administration.SPFarm,System.String@)

 Inspects the property bags of all SPPersistedObjects in the context, from SPWeb to SPSite to SPWebApplication to SPFarm. 

|Name | Description |
|-----|------|
|web: |The context's SPWeb. Keep null if none available.|
|Name | Description |
|-----|------|
|site: |The context's SPSite. Keep null if none available.|
|Name | Description |
|-----|------|
|webApplication: |The context's SPWebApplication. Keep null if none available.|
|Name | Description |
|-----|------|
|farm: |The context's SPFarm. Keep null if none available.|
|Name | Description |
|-----|------|
|locationWhereDiscriminatorWasFound: |An out parameter string that returns the identity of the SPPersistedObject where the discriminator setting was found|
Returns: The ServiceLocatorAssemblyName discriminator settings, if found in one of the context objects' property bags



---
##### M:GSoft.Dynamite.ServiceLocator.AddOn.AddOnProvidedServiceLocator.FindServiceLocatorAccessorType(System.Reflection.Assembly)

 Loops through all Types in an assembly to find one that implements the [[|T:GSoft.Dynamite.ServiceLocator.AddOn.ISharePointServiceLocatorAccessor]] interface, so that it can be used to access the preferred add-on ServiceLocator. 

|Name | Description |
|-----|------|
|assembly: |The assembly to scan|
Returns: The add-on service locator accessor type



---
##### P:GSoft.Dynamite.ServiceLocator.AddOn.AddOnProvidedServiceLocator.Current





---
# T:GSoft.Dynamite.ServiceLocator.DefaultResourceLocatorConfig

 Resource Locator 



---
##### P:GSoft.Dynamite.ServiceLocator.DefaultResourceLocatorConfig.ResourceFileKeys

 The keys for the resource files 



---
# T:GSoft.Dynamite.ServiceLocator.Internal.FallbackServiceLocator

 Service Locator that will be used by default if you fail to define a [[|!:ISharePointServiceLocatorAccess]] of your own (the usual convention is that you provide such an implementation within an assembly that matches the pattern *.ServiceLocator.DLL. By default, this fallback service locator will load all available Dynamite modules. 



---
# T:GSoft.Dynamite.ServiceLocator.AddOn.ISharePointServiceLocatorAccessor

 The locator accessor interface 



---
##### P:GSoft.Dynamite.ServiceLocator.AddOn.ISharePointServiceLocatorAccessor.ServiceLocatorInstance

 Service locator instance 



---
##### F:GSoft.Dynamite.ServiceLocator.Internal.FallbackServiceLocator.InnerFallbackServiceLocator

 By default, the service locator instance will load all Dynamite registration modules available in the GAC (i.e. all those modules located within assemblies that match the pattern "GSoft.Dynamite*.DLL") 



---
##### P:GSoft.Dynamite.ServiceLocator.Internal.FallbackServiceLocator.ServiceLocatorInstance

 Service locator instance 



---
# T:GSoft.Dynamite.ServiceLocator.SharePointServiceLocator





---
##### M:GSoft.Dynamite.ServiceLocator.SharePointServiceLocator.#ctor(System.String)

 Initializes a new instance of the [[|T:GSoft.Dynamite.ServiceLocator.SharePointServiceLocator]] class. 

|Name | Description |
|-----|------|
|appRootNamespace: | The app root namespace. |


---
##### M:GSoft.Dynamite.ServiceLocator.SharePointServiceLocator.#ctor(System.String,System.Func{System.String,System.Boolean})

 Initializes a new instance of the [[|T:GSoft.Dynamite.ServiceLocator.SharePointServiceLocator]] class. 

|Name | Description |
|-----|------|
|appRootNamespace: | The app root namespace. |
|Name | Description |
|-----|------|
|assemblyFileNameMatcher: | The assembly file name matcher (will be used instead of the AppRootNamespace to match assembly names in the GAC). The AppRootNamespace still acts as the provided container's unique key among all the other containers that live in the AppDomain. |


---
##### M:GSoft.Dynamite.ServiceLocator.SharePointServiceLocator.BeginLifetimeScope



Returns: A new child lifetime scope which should be disposed by the caller.



---
##### M:GSoft.Dynamite.ServiceLocator.SharePointServiceLocator.BeginLifetimeScope(Microsoft.SharePoint.SPFeature)



|Name | Description |
|-----|------|
|feature: |The current feature context from which we are requesting a child lifetime scope|
Returns: A new child lifetime scope which should be disposed by the caller.



---
##### M:GSoft.Dynamite.ServiceLocator.SharePointServiceLocator.BeginLifetimeScope(Microsoft.SharePoint.SPWeb)



|Name | Description |
|-----|------|
|web: |The current web from which we are requesting a child lifetime scope|
Returns: A new child lifetime scope which should be disposed by the caller.



---
##### M:GSoft.Dynamite.ServiceLocator.SharePointServiceLocator.BeginLifetimeScope(Microsoft.SharePoint.SPSite)



|Name | Description |
|-----|------|
|site: |The current site collection from which we are requesting a child lifetime scope|
Returns: A new child lifetime scope which should be disposed by the caller.



---
##### M:GSoft.Dynamite.ServiceLocator.SharePointServiceLocator.BeginLifetimeScope(Microsoft.SharePoint.Administration.SPWebApplication)



|Name | Description |
|-----|------|
|webApplication: |The current context's web application|
Returns: A new child lifetime scope which should be disposed by the caller.



---
##### M:GSoft.Dynamite.ServiceLocator.SharePointServiceLocator.BeginLifetimeScope(Microsoft.SharePoint.Administration.SPFarm)



|Name | Description |
|-----|------|
|farm: |The current context's farm|
Returns: A new child lifetime scope which should be disposed by the caller.



---
##### P:GSoft.Dynamite.ServiceLocator.SharePointServiceLocator.Current





---
# T:GSoft.Dynamite.ServiceLocator.Lifetime.RegistrationExtensions

 TODO: Update summary. 



---
##### M:GSoft.Dynamite.ServiceLocator.Lifetime.RegistrationExtensions.InstancePerSite``3(Autofac.Builder.IRegistrationBuilder{``0,``1,``2})

 Share one instance of the component within the context of a single SharePoint site collection (SPSite). 

# TLimit

Registration limit type.

---
# TActivatorData

Activator data type.

---
# TStyle

Registration style.

---
|Name | Description |
|-----|------|
|registration: |The registration to configure.|
Returns: A registration builder allowing further configuration of the component.



---
##### M:GSoft.Dynamite.ServiceLocator.Lifetime.RegistrationExtensions.InstancePerWeb``3(Autofac.Builder.IRegistrationBuilder{``0,``1,``2})

 Share one instance of the component within the context of a single SharePoint site (SPWeb). 

# TLimit

Registration limit type.

---
# TActivatorData

Activator data type.

---
# TStyle

Registration style.

---
|Name | Description |
|-----|------|
|registration: |The registration to configure.|
Returns: A registration builder allowing further configuration of the component.



---
##### M:GSoft.Dynamite.ServiceLocator.Lifetime.RegistrationExtensions.InstancePerRequest``3(Autofac.Builder.IRegistrationBuilder{``0,``1,``2})

 Share one instance of the component within the context of a single HTTP request (in a SharePoint context). 

# TLimit

Registration limit type.

---
# TActivatorData

Activator data type.

---
# TStyle

Registration style.

---
|Name | Description |
|-----|------|
|registration: |The registration to configure.|
Returns: A registration builder allowing further configuration of the component.



---
# T:GSoft.Dynamite.ServiceLocator.Lifetime.RequestLifetimeHttpModule

`Autofac-related` HttpModule that takes care of disposing per-request lifetimes at the end of each HTTP request. 



---
##### M:GSoft.Dynamite.ServiceLocator.Lifetime.RequestLifetimeHttpModule.Init(System.Web.HttpApplication)

 Initializes a module and prepares it to handle requests. 

|Name | Description |
|-----|------|
|context: |An [[|T:System.Web.HttpApplication]] that provides access to the methods, properties, and events common to all application objects within an ASP.NET application|


---
##### M:GSoft.Dynamite.ServiceLocator.Lifetime.RequestLifetimeHttpModule.Dispose

 Disposes of the resources (other than memory) used by the module that implements [[|T:System.Web.IHttpModule]]. 



---
##### M:GSoft.Dynamite.ServiceLocator.Lifetime.RequestLifetimeHttpModule.AddRequestLifetimeScopeProvider(System.String,GSoft.Dynamite.ServiceLocator.Lifetime.SPRequestLifetimeScopeProvider)

 Add a new Lifetime scope provider. 

|Name | Description |
|-----|------|
|uniqueContainerKey: |The unique container key|
|Name | Description |
|-----|------|
|requestLifetimeScopeProvider: |The provider to add in the dictionary|


---
##### M:GSoft.Dynamite.ServiceLocator.Lifetime.RequestLifetimeHttpModule.OnEndRequest(System.Object,System.EventArgs)

 Event handler to end a Lifetime scope at the end of a http request 

|Name | Description |
|-----|------|
|sender: |The event sender|
|Name | Description |
|-----|------|
|e: |Arguments related to the event|


---
# T:GSoft.Dynamite.ServiceLocator.Lifetime.SPRequestLifetimeScopeProvider

 Lifetime scope provider the help share state at the HTTP request level 



---
# T:GSoft.Dynamite.ServiceLocator.Lifetime.SPLifetimeScopeProvider

 Base class for all type of SharePoint Life time scopes. 



---
# T:GSoft.Dynamite.ServiceLocator.Lifetime.ILifetimeScopeProvider

 Interface for the retrieval of `Autofac` dependency injection lifetime scopes 



---
##### M:GSoft.Dynamite.ServiceLocator.Lifetime.ILifetimeScopeProvider.EndLifetimeScope

 Disposes a lifetime scope and all its children 



---
##### P:GSoft.Dynamite.ServiceLocator.Lifetime.ILifetimeScopeProvider.ApplicationContainer

 The global root container 



---
##### P:GSoft.Dynamite.ServiceLocator.Lifetime.ILifetimeScopeProvider.LifetimeScope

 Creates a new scope or returns an existing scope 



---
##### M:GSoft.Dynamite.ServiceLocator.Lifetime.SPLifetimeScopeProvider.#ctor(GSoft.Dynamite.ServiceLocator.ISharePointContainerProvider)

 Initializes a new instance of the [[|T:GSoft.Dynamite.ServiceLocator.Lifetime.SPLifetimeScopeProvider]] class. 

|Name | Description |
|-----|------|
|containerProvider: | The container provider. |


---
##### M:GSoft.Dynamite.ServiceLocator.Lifetime.SPLifetimeScopeProvider.EndLifetimeScope

 The end lifetime scope abstract method. 



---
##### M:GSoft.Dynamite.ServiceLocator.Lifetime.SPLifetimeScopeProvider.ThrowExceptionIfNotSPContext

 The throw exception if no SPContext exists. 

[[T:System.InvalidOperationException|T:System.InvalidOperationException]]:  Throws the InvalidOperationException if context is null 



---
##### P:GSoft.Dynamite.ServiceLocator.Lifetime.SPLifetimeScopeProvider.LifetimeScope

 Gets the lifetime scope abstract property. 



---
##### P:GSoft.Dynamite.ServiceLocator.Lifetime.SPLifetimeScopeProvider.ApplicationContainer

 Gets the application container. 



---
##### P:GSoft.Dynamite.ServiceLocator.Lifetime.SPLifetimeScopeProvider.ChildScopeFactory

 The child scope factory. 



---
##### P:GSoft.Dynamite.ServiceLocator.Lifetime.SPLifetimeScopeProvider.ContainerProvider

 The SharePoint container provider. 



---
##### M:GSoft.Dynamite.ServiceLocator.Lifetime.SPRequestLifetimeScopeProvider.#ctor(GSoft.Dynamite.ServiceLocator.ISharePointContainerProvider)

 Create a new per-HTTP-request lifetime scope so that state can be shared across a whole SPRequest. 

|Name | Description |
|-----|------|
|containerProvider: |The current container provider|


---
##### M:GSoft.Dynamite.ServiceLocator.Lifetime.SPRequestLifetimeScopeProvider.EndLifetimeScope

 Disposes the current HTTP request's lifetime scope and all its children. 



---
##### P:GSoft.Dynamite.ServiceLocator.Lifetime.SPRequestLifetimeScopeProvider.LifetimeScope

 Creates a new scope or returns an existing scope 



---
# T:GSoft.Dynamite.ServiceLocator.Lifetime.SPWebLifetimeScopeProvider

 Lifetime scope provider the help share state at the SPWeb-level 



---
##### M:GSoft.Dynamite.ServiceLocator.Lifetime.SPWebLifetimeScopeProvider.#ctor(GSoft.Dynamite.ServiceLocator.ISharePointContainerProvider)

 Initializes a new instance of the [[|T:GSoft.Dynamite.ServiceLocator.Lifetime.SPWebLifetimeScopeProvider]] class. 

|Name | Description |
|-----|------|
|containerProvider: | The container provider. |


---
##### M:GSoft.Dynamite.ServiceLocator.Lifetime.SPWebLifetimeScopeProvider.EnsureWebScope(Microsoft.SharePoint.SPWeb)

 Ensure the creation of a web-specific lifetime scope (or reuse an existing one). Don't dispose this instance, as it is meant to live as long as the root app container. 

|Name | Description |
|-----|------|
|web: |The current web|
Returns: The current web-specific lifetime scope



---
##### M:GSoft.Dynamite.ServiceLocator.Lifetime.SPWebLifetimeScopeProvider.EndLifetimeScope

 This implementation should be empty because SPWeb-bound scope should live as long as their parent SPSite scope, which in turn lives as long as the application container. 



---
##### P:GSoft.Dynamite.ServiceLocator.Lifetime.SPWebLifetimeScopeProvider.LifetimeScope

 Creates a new scope or returns the existing scope unique to the current SPWeb. The parent scope of the new SPWeb-bound scope should be the current SPSite's own lifetime scope. 

[[T:System.InvalidOperationException|T:System.InvalidOperationException]]:  If called from a non-http-request context. Use EnsureWebScope to force the creation of web lifetime scopes outside of a web request context. 



---
# T:GSoft.Dynamite.ServiceLocator.Lifetime.SPLifetimeTag

 Constants used to tag lifetime scopes within SharePoint `Autofac` web applications. 



---
##### F:GSoft.Dynamite.ServiceLocator.Lifetime.SPLifetimeTag.Application

 Application lifetime 



---
##### F:GSoft.Dynamite.ServiceLocator.Lifetime.SPLifetimeTag.Site

 Per-site collection lifetime 



---
##### F:GSoft.Dynamite.ServiceLocator.Lifetime.SPLifetimeTag.Web

 Per-web lifetime 



---
##### F:GSoft.Dynamite.ServiceLocator.Lifetime.SPLifetimeTag.Request

 HTTP Request lifetime 



---
# T:GSoft.Dynamite.ServiceLocator.IChildScopeFactory

 The ChildScopeFactory interface. 



---
##### M:GSoft.Dynamite.ServiceLocator.IChildScopeFactory.GetChildLifetimeScope(Autofac.ILifetimeScope,System.String,System.String)

 The get Child life time scope. 

|Name | Description |
|-----|------|
|parentScope: | The parent scope. |
|Name | Description |
|-----|------|
|scopeKindTag: | A tag to identify this kind of scope so it can be reused to share objects through fancy registration extensions (e.g. InstancePerSPSite, InstancePerSPWeb) |
|Name | Description |
|-----|------|
|childScopeKey: | The child scope's id, a per-container unique key. |
Returns:  The [[|T:Autofac.ILifetimeScope]]. 



---
# T:GSoft.Dynamite.ServiceLocator.ChildScopeFactory

 Helps to maintain long-lived child containers 



---
##### F:GSoft.Dynamite.ServiceLocator.ChildScopeFactory.childScopes

 Shared dictionary of container child scopes, sandboxed child containers that are meant to live as long as their parent root container 



---
##### M:GSoft.Dynamite.ServiceLocator.ChildScopeFactory.GetChildLifetimeScope(Autofac.ILifetimeScope,System.String,System.String)

 Creates a new child scope or returns an existing child scope. 

|Name | Description |
|-----|------|
|parentScope: |The current parent container.|
|Name | Description |
|-----|------|
|scopeKindTag: | A tag to identify this kind of scope so it can be reused to share objects through fancy registration extensions (e.g. InstancePerSPSite, InstancePerSPWeb) |
|Name | Description |
|-----|------|
|childScopeKey: |A key to uniquely identify this scope within the container.|
Returns: The child scope for the uniquely identified resource



---
# T:GSoft.Dynamite.ServiceLocator.SharePointContainerProvider

 A SharePoint-specific `Autofac` container provider implementation, which is meant to provide your application with a Container that automatically scans the GAC (using the AppRootNamespace or AssemblyFileNameMatcher as assembly filename filter) and loads the matched assemblies' registration modules. 



> In your application, create and maintain your own [[|T:GSoft.Dynamite.ServiceLocator.SharePointContainerProvider]] instance to act as Service Locator for your entire application. Avoid using the same AppRootNamespace with two different provider instances, as the same AppDomain-wide inner container instance will be reused in that case (details in [[|T:GSoft.Dynamite.ServiceLocator.AppDomainContainers]] ). 

_C# code_

```c#
    How to share all instances registered with InstancePerLifetimeScope throughout
    the current request (requires the  to
    be deployed to your web.config):
     
    var myPerRequestCache = provider.CurrentRequest.Resolve<ISomePerRequestCache>();
    
    Similarly, object sharing scoped to a site collection:
     
    var userService = provider.CurrentSite.Resolve<IUserService>();
    
    Using Dynamite utilities from a feature event receiver:
     
    var currentSite = properties.Feature.Parent as SPSite;
    using (var siteScope = provider.EnsureSiteScope(currentSite))
    {
        var logger = siteScope.Resolve<ILogger>();
        var taxonomyService = siteScope.Resolve<ITaxonomyService>();
        taxonomyService.GetTermForId(currentSite, Guid.NewsGuid());
        logger.Info("Tough luck!");
    }
    
```



---
# T:GSoft.Dynamite.ServiceLocator.NamespaceFilteredContainerProvider

 Basic `Autofac` container provider that will automatically scan the GAC for assemblies that match the provider's AppRootNamespace (or, alternatively, those that match the provider's AssemblyFileMatcher). All `Autofac` registration modules found in those assemblies will be loaded in the provided container when Current is accessed for the first time after an application pool recycle. 



---
# T:GSoft.Dynamite.ServiceLocator.IContainerProvider

 Interface for the retrieval of `Autofac` dependency injection containers 



---
##### P:GSoft.Dynamite.ServiceLocator.IContainerProvider.ContainerKey

 A unique string to distinguish the provided container from all other containers in the current AppDomain. 



---
##### P:GSoft.Dynamite.ServiceLocator.IContainerProvider.Current

 Returns the current global application-wide container. Whenever applicable, prefer creating a child lifetime scope instead of resolving directly for this root Container instance. 



---
##### M:GSoft.Dynamite.ServiceLocator.NamespaceFilteredContainerProvider.#ctor(System.String)

 Initializes a new instance of the [[|!:ContainerScopeProvider]] class. 

|Name | Description |
|-----|------|
|appRootNamespace: | The app root namespace. |


---
##### M:GSoft.Dynamite.ServiceLocator.NamespaceFilteredContainerProvider.#ctor(System.String,System.Func{System.String,System.Boolean})

 Initializes a new instance of the [[|!:ContainerScopeProvider]] class. 

|Name | Description |
|-----|------|
|appRootNamespace: | The app root namespace. |
|Name | Description |
|-----|------|
|assemblyFileNameMatcher: | The assembly file name matcher (will be used instead of the AppRootNamespace to match assembly names in the GAC). The AppRootNamespace still acts as the provided container's unique key among all the other containers that live in the AppDomain. |


---
##### P:GSoft.Dynamite.ServiceLocator.NamespaceFilteredContainerProvider.ContainerKey

 A unique string to distinguish the provided container from all other containers in the current AppDomain. 



---
##### P:GSoft.Dynamite.ServiceLocator.NamespaceFilteredContainerProvider.Current

 Returns the current global application-wide container. Whenever applicable, prefer creating a child lifetime scope instead of resolving directly for this root Container instance. 



---
##### P:GSoft.Dynamite.ServiceLocator.NamespaceFilteredContainerProvider.AppRootNamespace

 The App Root namespace 



---
##### P:GSoft.Dynamite.ServiceLocator.NamespaceFilteredContainerProvider.AssemblyFileNameMatcher

 The Assembly file matcher 



---
# T:GSoft.Dynamite.ServiceLocator.ISharePointContainerProvider

 Interface for the retrieval of `Autofac` dependency injection containers, with SharePoint-specific lifetime scopes. Prefer using a more specific/narrow lifetime scope whenever appropriate: i.e. prefer using CurrentRequest, before CurrentWeb, before Current Site, etc. Avoid using the root container Current 



---
##### M:GSoft.Dynamite.ServiceLocator.ISharePointContainerProvider.EnsureSiteScope(Microsoft.SharePoint.SPSite)

 Either creates a new lifetime scope from the specified site or returns the existing one. Don't dispose this scope instance, as it could be reused by others. Allows for the usage of InstancePerSite even when outside of a typical http request context (for example, use EnsureSiteScope from a FeatureActivated even receiver run from PowerShell.exe to reuse objects across many event receivers triggered by the same process). In typical HTTP request context, use CurrentSite property instead. 

|Name | Description |
|-----|------|
|site: |The current site to use in retrieving or creating the scope|
Returns:  The site-collection-specific lifetime scope (a child container of the root application one) 



---
##### M:GSoft.Dynamite.ServiceLocator.ISharePointContainerProvider.EnsureWebScope(Microsoft.SharePoint.SPWeb)

 Either creates a new lifetime scope from the specified web or returns the existing one. Don't dispose this scope instance, as it could be reused by others. Allows for the usage of InstancePerWeb even when outside of a typical http request context (for example, use EnsureSiteScope from a FeatureActivated even receiver run from PowerShell.exe to reuse objects across many event receivers triggered by the same process). In typical HTTP request context, use CurrentWeb property instead. 

|Name | Description |
|-----|------|
|web: |The current web to use in retrieving or creating the scope|
Returns:  The web-specific lifetime scope (a child container of the root application one) 



---
##### P:GSoft.Dynamite.ServiceLocator.ISharePointContainerProvider.CurrentSite

 A lifetime scope reserved for the current context's SPSite. Use to inject and share InstancePerLifetimeScope-registered objects across all interactions with the current site collection. Classes registered with the InstancePerSPSite registration extension will be shared through this scope. Should be a direct child scope of the global application container. This scope should not be disposed manually: it is meant to live as long as its parent. Do not use outside typical HTTP request context (use EnsureSiteScope instead). 



---
##### P:GSoft.Dynamite.ServiceLocator.ISharePointContainerProvider.CurrentWeb

 A lifetime scope reserved for the current context's SPWeb. Use to inject and share InstancePerLifetimeScope-registered objects across all interactions with the current SharePoint web. Classes registered with the InstancePerSPWeb registration extension will be shared through this scope. Should be a direct child scope of the CurrentSite lifetime scope. This scope should not be disposed manually: it is meant to live as long as its parent. Do not use outside typical HTTP request context (use EnsureWebScope instead). 



---
##### P:GSoft.Dynamite.ServiceLocator.ISharePointContainerProvider.CurrentRequest

 A lifetime scope reserved for the current context's HTTP request. Use to inject and share InstancePerLifetimeScope-registered objects across all interactions within the current SPRequest. Classes registered with the InstancePerSPRequest registration extension will be shared through this scope. Should be a direct child scope of the CurrentWeb lifetime scope. This scope should not be disposed manually: the [[|!:SharePointRequestAutofacHttpModule]] should be the one to take care of its automatic disposal. 



> Depends on the successful deployment and configuration of the [[|!:SharePointRequestAutofacHttpModule]]



---
##### M:GSoft.Dynamite.ServiceLocator.SharePointContainerProvider.#ctor(System.String)

 Initializes a new instance of the [[|T:GSoft.Dynamite.ServiceLocator.SharePointContainerProvider]] class. 

|Name | Description |
|-----|------|
|appRootNamespace: | The app root namespace. |


---
##### M:GSoft.Dynamite.ServiceLocator.SharePointContainerProvider.#ctor(System.String,System.Func{System.String,System.Boolean})

 Initializes a new instance of the [[|T:GSoft.Dynamite.ServiceLocator.SharePointContainerProvider]] class. 

|Name | Description |
|-----|------|
|appRootNamespace: | The app root namespace. |
|Name | Description |
|-----|------|
|assemblyFileNameMatcher: | The assembly file name matcher (will be used instead of the AppRootNamespace to match assembly names in the GAC). The AppRootNamespace still acts as the provided container's unique key among all the other containers that live in the AppDomain. |


---
##### M:GSoft.Dynamite.ServiceLocator.SharePointContainerProvider.EnsureSiteScope(Microsoft.SharePoint.SPSite)

 Either creates a new lifetime scope from the specified site or returns the existing one. Don't dispose this scope instance, as it could be reused by others. Allows for the usage of InstancePerSite even when outside of a typical HTTP request context (for example, use EnsureSiteScope from a FeatureActivated even receiver run from PowerShell.exe to reuse objects across many event receivers triggered by the same process). In typical HTTP request context, use CurrentSite property instead. 

|Name | Description |
|-----|------|
|site: |The current site to use in retrieving or creating the scope|
Returns:  The site-collection-specific lifetime scope (a child container of the root application one) 



---
##### M:GSoft.Dynamite.ServiceLocator.SharePointContainerProvider.EnsureWebScope(Microsoft.SharePoint.SPWeb)

 Either creates a new lifetime scope from the specified web or returns the existing one. Don't dispose this scope instance, as it could be reused by others. Allows for the usage of InstancePerWeb even when outside of a typical http request context (for example, use EnsureSiteScope from a FeatureActivated even receiver run from PowerShell.exe to reuse objects across many event receivers triggered by the same process). In typical HTTP request context, use CurrentWeb property instead. 

|Name | Description |
|-----|------|
|web: |The current web to use in retrieving or creating the scope|
Returns:  The web-specific lifetime scope (a child container of the root application one) 



---
##### P:GSoft.Dynamite.ServiceLocator.SharePointContainerProvider.CurrentSite

 A lifetime scope reserved for the current context's SPSite. Use to inject and share InstancePerLifetimeScope-registered objects across all interactions with the current site collection. Classes registered with the InstancePerSPSite registration extension will be shared through this scope. Should be a direct child scope of the global application container. This scope should not be disposed manually: it is meant to live as long as its parent. Do not use outside typical HTTP request context (use EnsureSiteScope instead). 



---
##### P:GSoft.Dynamite.ServiceLocator.SharePointContainerProvider.CurrentWeb

 A lifetime scope reserved for the current context's SPWeb. Use to inject and share InstancePerLifetimeScope-registered objects across all interactions with the current SharePoint web. Classes registered with the InstancePerSPWeb registration extension will be shared through this scope. Should be a direct child scope of the CurrentSite lifetime scope. This scope should not be disposed manually: it is meant to live as long as its parent. Do not use outside typical HTTP request context (use EnsureWebScope instead). 



---
##### P:GSoft.Dynamite.ServiceLocator.SharePointContainerProvider.CurrentRequest

 A lifetime scope reserved for the current context's HTTP request. Use to inject and share InstancePerLifetimeScope-registered objects across all interactions within the current SPRequest. Classes registered with the InstancePerSPRequest registration extension will be shared through this scope. Should be a direct child scope of the CurrentWeb lifetime scope. This scope should not be disposed manually: the [[|!:SharePointRequestAutofacHttpModule]] should be the one to take care of its automatic disposal. 



> Depends on the successful deployment and configuration of the [[|!:SharePointRequestAutofacHttpModule]]



---
# T:GSoft.Dynamite.ServiceLocator.Lifetime.SPSiteLifetimeScopeProvider

 Lifetime scope provider the help share state at the SPSite-level 



---
##### M:GSoft.Dynamite.ServiceLocator.Lifetime.SPSiteLifetimeScopeProvider.#ctor(GSoft.Dynamite.ServiceLocator.ISharePointContainerProvider)

 Creates a new per-SPSite lifetime scope provider so that state can be shared throughout the app's lifetime on a per-site-collection basis. 

|Name | Description |
|-----|------|
|containerProvider: |The current container provider|


---
##### M:GSoft.Dynamite.ServiceLocator.Lifetime.SPSiteLifetimeScopeProvider.EnsureSiteScope(Microsoft.SharePoint.SPSite)

 Ensure the creation of a site-collection-specific lifetime scope (or reuse an existing one). Don't dispose this instance, as it is meant to live as long as the root app container. 

|Name | Description |
|-----|------|
|site: |The current site collection|
Returns: The current site-collection-specific lifetime scope



---
##### M:GSoft.Dynamite.ServiceLocator.Lifetime.SPSiteLifetimeScopeProvider.EndLifetimeScope

 Disposes a lifetime scope and all its children. This implementation should be empty because SPSite-bound scope should live as long as the application container. 



---
##### P:GSoft.Dynamite.ServiceLocator.Lifetime.SPSiteLifetimeScopeProvider.LifetimeScope

 Creates a new scope or returns the existing scope unique to the current SPSite. The parent scope of the new SPSite-bound scope should be the root application container. 



---
# T:GSoft.Dynamite.SPUrl

 A class for encapsulating a SharePoint URL. 



---
##### M:GSoft.Dynamite.SPUrl.#ctor(Microsoft.SharePoint.SPWeb,System.String)

 Initializes a new instance of the [[|T:GSoft.Dynamite.SPUrl]] class. 

|Name | Description |
|-----|------|
|web: |The web the URL targets.|
|Name | Description |
|-----|------|
|webRelativeUrl: |The web relative URL.|


---
##### P:GSoft.Dynamite.SPUrl.AbsoluteUrl

 Gets the absolute URL. 



---
##### P:GSoft.Dynamite.SPUrl.ServerRelativeUrl

 Gets the server relative URL. 



---
##### P:GSoft.Dynamite.SPUrl.WebRelativeUrl

 Gets the web relative URL. 



---
# T:GSoft.Dynamite.Taxonomy.ITaxonomyHelper

 Helper for managing Taxonomy. 



---
##### M:GSoft.Dynamite.Taxonomy.ITaxonomyHelper.AssignTermStoreMappingToField(Microsoft.SharePoint.SPSite,Microsoft.SharePoint.SPField,GSoft.Dynamite.Taxonomy.TaxonomyContext)

 Applies a term store mapping to a SharePoint field 

|Name | Description |
|-----|------|
|site: |The current site collection|
|Name | Description |
|-----|------|
|field: |The site or list column to map to the term store|
|Name | Description |
|-----|------|
|columnTermStoreMapping: | The term set or sub-term-specific anchor which will determine what's available in the field's taxonomy picker |


---
##### M:GSoft.Dynamite.Taxonomy.ITaxonomyHelper.AssignTermSetToSiteColumn(Microsoft.SharePoint.SPWeb,System.Guid,System.String,System.String,System.String,System.String)

 Assigns a term set to a site column. 

|Name | Description |
|-----|------|
|web: |The web containing the field.|
|Name | Description |
|-----|------|
|fieldId: |The field to associate with the term set.|
|Name | Description |
|-----|------|
|termStoreName: |The name of the term store.|
|Name | Description |
|-----|------|
|termStoreGroupName: |The name of the term store group.|
|Name | Description |
|-----|------|
|termSetName: |The name of the term set to assign to the column.|
|Name | Description |
|-----|------|
|termSubsetName: |The name of the term sub set the term is attached to. This parameter can be null.|


---
##### M:GSoft.Dynamite.Taxonomy.ITaxonomyHelper.AssignTermSetToSiteColumn(Microsoft.SharePoint.SPWeb,System.Guid,System.String,System.String,System.String)

 Assigns a term set to a site column in the default site collection term store. 

|Name | Description |
|-----|------|
|web: |The web containing the field.|
|Name | Description |
|-----|------|
|fieldId: |The field to associate with the term set.|
|Name | Description |
|-----|------|
|termStoreGroupName: |The name of the term store group.|
|Name | Description |
|-----|------|
|termSetName: |The name of the term set to assign to the column.|
|Name | Description |
|-----|------|
|termSubsetName: |The name of the term sub set the term is attached to. This parameter can be null.|


---
##### M:GSoft.Dynamite.Taxonomy.ITaxonomyHelper.AssignTermSetToSiteColumn(Microsoft.SharePoint.SPWeb,System.Guid,System.String,System.String)

 Assigns a term set to a site column in the default term store from the site collection's reserved group term store. 

|Name | Description |
|-----|------|
|web: |The web containing the field.|
|Name | Description |
|-----|------|
|fieldId: |The field to associate with the term set.|
|Name | Description |
|-----|------|
|termSetName: |The name of the term set to assign to the column.|
|Name | Description |
|-----|------|
|termSubsetName: |The name of the term sub set the term is attached to. This parameter can be null.|


---
##### M:GSoft.Dynamite.Taxonomy.ITaxonomyHelper.AssignTermSetToSiteColumn(Microsoft.SharePoint.SPWeb,System.Guid,System.Guid,System.Guid,System.Guid)

 Assigns a term set to a site column in the default site collection term store. 

|Name | Description |
|-----|------|
|web: |The web containing the field.|
|Name | Description |
|-----|------|
|fieldId: |The field to associate with the term set.|
|Name | Description |
|-----|------|
|termStoreGroupId: |The term store group identifier.|
|Name | Description |
|-----|------|
|termSetId: |The term set identifier.|
|Name | Description |
|-----|------|
|termSubsetId: |The ID of the term sub set the term is attached to.|


---
##### M:GSoft.Dynamite.Taxonomy.ITaxonomyHelper.AssignTermSetToListColumn(Microsoft.SharePoint.SPList,System.Guid,System.String,System.String,System.String,System.String)

 Assigns a term set to a list column. 

|Name | Description |
|-----|------|
|list: |The list containing the field.|
|Name | Description |
|-----|------|
|fieldId: |The field to associate with the term set.|
|Name | Description |
|-----|------|
|termStoreName: |The name of the term store.|
|Name | Description |
|-----|------|
|termStoreGroupName: |The name of the term store group.|
|Name | Description |
|-----|------|
|termSetName: |The name of the term set to assign to the column.|
|Name | Description |
|-----|------|
|termSubsetName: |The name of the term sub set the term is attached to. This parameter can be null.|


---
##### M:GSoft.Dynamite.Taxonomy.ITaxonomyHelper.AssignTermSetToListColumn(Microsoft.SharePoint.SPList,System.Guid,System.Guid,System.Guid,System.Guid)

 Assigns a term set to a list column in the default site collection term store. 

|Name | Description |
|-----|------|
|list: |The list containing the field.|
|Name | Description |
|-----|------|
|fieldId: |The field to associate with the term set.|
|Name | Description |
|-----|------|
|termStoreGroupId: |The term store group identifier.|
|Name | Description |
|-----|------|
|termSetId: |The term set identifier.|
|Name | Description |
|-----|------|
|termSubsetId: |The ID of the term sub set the term is attached to.|


---
##### M:GSoft.Dynamite.Taxonomy.ITaxonomyHelper.AssignTermSetToListColumn(Microsoft.SharePoint.SPList,System.Guid,System.String,System.String,System.String)

 Assigns a global farm-wide term set to a list column term store. 

|Name | Description |
|-----|------|
|list: |The list containing the field.|
|Name | Description |
|-----|------|
|fieldId: |The field to associate with the term set.|
|Name | Description |
|-----|------|
|termStoreGroupName: |The name of the term store group.|
|Name | Description |
|-----|------|
|termSetName: |The name of the term set to assign to the column.|
|Name | Description |
|-----|------|
|termSubsetName: |The name of the term sub set the term is attached to. This parameter can be null.|


---
##### M:GSoft.Dynamite.Taxonomy.ITaxonomyHelper.AssignTermSetToListColumn(Microsoft.SharePoint.SPList,System.Guid,System.String,System.String)

 Assigns a local site-collection-specific term set to a list column term store. 

|Name | Description |
|-----|------|
|list: |The list containing the field.|
|Name | Description |
|-----|------|
|fieldId: |The field to associate with the term set.|
|Name | Description |
|-----|------|
|termSetName: |The name of the term set to assign to the column.|
|Name | Description |
|-----|------|
|termSubsetName: |The name of the term sub set the term is attached to. This parameter can be null.|


---
##### M:GSoft.Dynamite.Taxonomy.ITaxonomyHelper.EnsureTaxonomyEventReceivers(Microsoft.SharePoint.SPEventReceiverDefinitionCollection)

 Ensures the taxonomy event receivers. 

|Name | Description |
|-----|------|
|eventReceivers: |The event receivers definition collection.|
[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: All null parameters.



---
##### M:GSoft.Dynamite.Taxonomy.ITaxonomyHelper.EnableListEnterpriseKeywordsSetting(Microsoft.SharePoint.SPList,System.Boolean)

 Changes the Enterprise Keywords setting on a list 



>To disable Enterprise Keywords, delete the field from the list manually.

|Name | Description |
|-----|------|
|list: |The list|
|Name | Description |
|-----|------|
|keywordsAsSocialTags: |Whether the list's keywords should be used as MySite social tags|


---
# T:GSoft.Dynamite.Taxonomy.PerRequestSiteTaxonomyCacheManager

 The site taxonomy cache manager. 



---
# T:GSoft.Dynamite.Taxonomy.ISiteTaxonomyCacheManager

 Interface for a Site Taxonomy cache manager. 



---
##### M:GSoft.Dynamite.Taxonomy.ISiteTaxonomyCacheManager.GetSiteTaxonomyCache(Microsoft.SharePoint.SPSite,System.String)

 Method to get the Taxonomy Cache from a Site scope 

|Name | Description |
|-----|------|
|site: |The site containing the cache|
|Name | Description |
|-----|------|
|termStoreName: |The name of the term store|
Returns: A site taxonomy cache



---
##### M:GSoft.Dynamite.Taxonomy.PerRequestSiteTaxonomyCacheManager.#ctor

 Per-request taxonomy cache manager (using HttpContext.Items) 



---
##### M:GSoft.Dynamite.Taxonomy.PerRequestSiteTaxonomyCacheManager.GetSiteTaxonomyCache(Microsoft.SharePoint.SPSite,System.String)

 The get site taxonomy cache. 

|Name | Description |
|-----|------|
|site: | The site. |
|Name | Description |
|-----|------|
|termStoreName: | The term store name. |
Returns:  The [[|T:GSoft.Dynamite.Taxonomy.SiteTaxonomyCache]]. 



---
# T:GSoft.Dynamite.Taxonomy.MonitoredTaxonomyService

 Helper class for interacting with the Managed Metadata Service 



> For all methods: if a term or a term set is not found by its default label in the term store's default working language, the other alternate available languages should be attempted. 



---
# T:GSoft.Dynamite.Taxonomy.ITaxonomyService

 Interface for interacting with the Managed Metadata Service. 



> For all methods: if a term or a term set is not found by its default label in the term store's default working language, the other alternate available languages should be attempted. 



---
##### M:GSoft.Dynamite.Taxonomy.ITaxonomyService.GetTaxonomyValueForLabel(Microsoft.SharePoint.SPSite,System.String,System.String,System.String,System.String)

 Retrieves a TaxonomyValue corresponding to a term label within a desired term store 



>If many terms are found with the corresponding label, a root term is returned if found.

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termStoreName: |The term store name|
|Name | Description |
|-----|------|
|termStoreGroupName: |The group name|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
|Name | Description |
|-----|------|
|termLabel: |The default label of the term|
Returns: The taxonomy value or null if not found



---
##### M:GSoft.Dynamite.Taxonomy.ITaxonomyService.GetTaxonomyValueForLabel(Microsoft.SharePoint.SPSite,System.String,System.String,System.String)

 Retrieves a TaxonomyValue corresponding to a term label within the default term store 



>If many terms are found with the corresponding label, a root term is returned if found.

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termStoreGroupName: |The group name|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
|Name | Description |
|-----|------|
|termLabel: |The default label of the term|
Returns: The taxonomy value or null if not found



---
##### M:GSoft.Dynamite.Taxonomy.ITaxonomyService.GetTaxonomyValueForLabel(Microsoft.SharePoint.SPSite,System.String,System.String)

 Retrieves a TaxonomyValue corresponding to a term label within the default term store in the site collection's reserved group 



> Use other overloads and specify a group name to fetch from farm-global term sets instead of being limited to the site collection's associated term group 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
|Name | Description |
|-----|------|
|termLabel: |The default label of the term|
Returns: The taxonomy value or null if not found



---
##### M:GSoft.Dynamite.Taxonomy.ITaxonomyService.GetTermForLabel(Microsoft.SharePoint.SPSite,System.String,System.String,System.String,System.String)

 Retrieves a Term corresponding to a term label within a desired term store 



>If many terms are found with the corresponding label, a root term is returned if found.

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termStoreName: |The term store name|
|Name | Description |
|-----|------|
|termStoreGroupName: |The group name|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
|Name | Description |
|-----|------|
|termLabel: |The default label of the term|
Returns: The term or null if not found



---
##### M:GSoft.Dynamite.Taxonomy.ITaxonomyService.GetTermForLabel(Microsoft.SharePoint.SPSite,System.String,System.String,System.String)

 Retrieves a Term corresponding to a term label within the default term store 



>If many terms are found with the corresponding label, a root term is returned if found.

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termStoreGroupName: |The group name|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
|Name | Description |
|-----|------|
|termLabel: |The default label of the term|
Returns: The term or null if not found



---
##### M:GSoft.Dynamite.Taxonomy.ITaxonomyService.GetTermForLabel(Microsoft.SharePoint.SPSite,System.String,System.String)

 Retrieves a Term corresponding to a term label within the default term store in the site collection's reserved group 



> Use other overloads and specify a group name to fetch from farm-global term sets instead of being limited to the site collection's associated term group 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
|Name | Description |
|-----|------|
|termLabel: |The default label of the term|
Returns: The term or null if not found



---
##### M:GSoft.Dynamite.Taxonomy.ITaxonomyService.GetTermForId(Microsoft.SharePoint.SPSite,System.Guid)

 Gets the term for identifier. 

|Name | Description |
|-----|------|
|site: |The site.|
|Name | Description |
|-----|------|
|id: |The identifier.|
Returns: The term



---
##### M:GSoft.Dynamite.Taxonomy.ITaxonomyService.GetTermForId(Microsoft.SharePoint.SPSite,System.String,System.Guid)

 Gets the term for identifier. 

|Name | Description |
|-----|------|
|site: |The site.|
|Name | Description |
|-----|------|
|termStoreName: |Name of the term store.|
|Name | Description |
|-----|------|
|id: |The identifier.|
Returns: The specific term



---
##### M:GSoft.Dynamite.Taxonomy.ITaxonomyService.GetTermForIdInTermSet(Microsoft.SharePoint.SPSite,System.String,System.Guid)

 Gets the term for identifier within site collection specific term store group. 

|Name | Description |
|-----|------|
|site: |The Site.|
|Name | Description |
|-----|------|
|termSetName: |The name of the term set containing the term|
|Name | Description |
|-----|------|
|id: |The GUID of the term to get.|
Returns: The term found



---
##### M:GSoft.Dynamite.Taxonomy.ITaxonomyService.GetTermForIdInTermSet(Microsoft.SharePoint.SPSite,System.String,System.String,System.Guid)

 Gets the term for identifier 

|Name | Description |
|-----|------|
|site: |The Site.|
|Name | Description |
|-----|------|
|termStoreGroupName: |The Group Name in the term store|
|Name | Description |
|-----|------|
|termSetName: |The name of the term set containing the term|
|Name | Description |
|-----|------|
|id: |The GUID of the term to get.|
Returns: The term



---
##### M:GSoft.Dynamite.Taxonomy.ITaxonomyService.GetTaxonomyValuesForLabel(Microsoft.SharePoint.SPSite,System.String,System.String,System.String,System.String)

 Retrieves all TaxonomyValues corresponding to a term label within a desired term store 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termStoreName: |The term store name|
|Name | Description |
|-----|------|
|termStoreGroupName: |The group name|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
|Name | Description |
|-----|------|
|termLabel: |The default label of the term|
Returns: A list of taxonomy values



---
##### M:GSoft.Dynamite.Taxonomy.ITaxonomyService.GetTaxonomyValuesForLabel(Microsoft.SharePoint.SPSite,System.String,System.String,System.String)

 Retrieves all TaxonomyValues corresponding to a term label within the default term store 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termStoreGroupName: |The group name|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
|Name | Description |
|-----|------|
|termLabel: |The default label of the term|
Returns: A list of taxonomy values



---
##### M:GSoft.Dynamite.Taxonomy.ITaxonomyService.GetTaxonomyValuesForLabel(Microsoft.SharePoint.SPSite,System.String,System.String)

 Retrieves all TaxonomyValues corresponding to a term label within the default term store in the site collection's reserved group 



> Use other overloads and specify a group name to fetch from farm-global term sets instead of being limited to the site collection's associated term group 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
|Name | Description |
|-----|------|
|termLabel: |The default label of the term|
Returns: A list of taxonomy values



---
##### M:GSoft.Dynamite.Taxonomy.ITaxonomyService.GetTermsForLabel(Microsoft.SharePoint.SPSite,System.String,System.String,System.String,System.String)

 Retrieves all terms corresponding to a term label within a desired term store 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termStoreName: |The term store name|
|Name | Description |
|-----|------|
|termStoreGroupName: |The group name|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
|Name | Description |
|-----|------|
|termLabel: |The default label of the term|
Returns: A list of terms



---
##### M:GSoft.Dynamite.Taxonomy.ITaxonomyService.GetTermsForLabel(Microsoft.SharePoint.SPSite,System.String,System.String,System.String)

 Retrieves a Term corresponding to a term label within the default term store 



>If many terms are found with the corresponding label, a root term is returned if found.

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termStoreGroupName: |The group name|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
|Name | Description |
|-----|------|
|termLabel: |The default label of the term|
Returns: A list of terms



---
##### M:GSoft.Dynamite.Taxonomy.ITaxonomyService.GetTermsForLabel(Microsoft.SharePoint.SPSite,System.String,System.String)

 Retrieves a Term corresponding to a term label within the default term store in the site collection's reserved group 



> Use other overloads and specify a group name to fetch from farm-global term sets instead of being limited to the site collection's associated term group 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
|Name | Description |
|-----|------|
|termLabel: |The default label of the term|
Returns: A list of terms



---
##### M:GSoft.Dynamite.Taxonomy.ITaxonomyService.GetTaxonomyValuesForTermSet(Microsoft.SharePoint.SPSite,System.String,System.String,System.String)

 Retrieves all TaxonomyValues corresponding to a term store term set 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termStoreName: |The term store name|
|Name | Description |
|-----|------|
|termStoreGroupName: |The group name|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
Returns: A list of taxonomy values



---
##### M:GSoft.Dynamite.Taxonomy.ITaxonomyService.GetTaxonomyValuesForTermSet(Microsoft.SharePoint.SPSite,System.String,System.String)

 Retrieves all TaxonomyValues corresponding to a term set in the default term store 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termStoreGroupName: |The group name|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
Returns: A list of taxonomy values



---
##### M:GSoft.Dynamite.Taxonomy.ITaxonomyService.GetTaxonomyValuesForTermSet(Microsoft.SharePoint.SPSite,System.String)

 Retrieves all TaxonomyValues corresponding to a term set in the default term store from the site collection's reserved group 



> Use other overloads and specify a group name to fetch from farm-global term sets instead of being limited to the site collection's associated term group 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
Returns: A list of taxonomy values



---
##### M:GSoft.Dynamite.Taxonomy.ITaxonomyService.GetTermsForTermSet(Microsoft.SharePoint.SPSite,System.String,System.String,System.String)

 Retrieves all Terms corresponding to a term store term set 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termStoreName: |The term store name|
|Name | Description |
|-----|------|
|termStoreGroupName: |The group name|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
Returns: A list of taxonomy values



---
##### M:GSoft.Dynamite.Taxonomy.ITaxonomyService.GetTermsForTermSet(Microsoft.SharePoint.SPSite,System.String,System.String)

 Retrieves all Terms corresponding to a term set in the default term store 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termStoreGroupName: |The group name|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
Returns: A list of taxonomy values



---
##### M:GSoft.Dynamite.Taxonomy.ITaxonomyService.GetTermPathFromRootToTerm(Microsoft.SharePoint.SPSite,System.Guid,System.Guid,System.Boolean)

 Get all parent terms from source term to root term in the term set 

|Name | Description |
|-----|------|
|site: |The current site collection.|
|Name | Description |
|-----|------|
|termSetId: |The term set id.|
|Name | Description |
|-----|------|
|termId: |The term.|
|Name | Description |
|-----|------|
|parentFirst: |if set to `true`, includes the [parent first].|
Returns:  List of terms. 



---
##### M:GSoft.Dynamite.Taxonomy.ITaxonomyService.GetTermsForTermSet(Microsoft.SharePoint.SPSite,System.String)

 Retrieves all Terms corresponding to a term set in the default term store from the site collection's reserved group 



> Use other overloads and specify a group name to fetch from farm-global term sets instead of being limited to the site collection's associated term group 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
Returns: A list of taxonomy values



---
##### M:GSoft.Dynamite.Taxonomy.ITaxonomyService.GetTermSetFromGroup(Microsoft.SharePoint.Taxonomy.TermStore,Microsoft.SharePoint.Taxonomy.Group,System.String)

 Gets the term set from group. 

|Name | Description |
|-----|------|
|termStore: |The term store.|
|Name | Description |
|-----|------|
|group: |The group.|
|Name | Description |
|-----|------|
|termSetName: |Name of the term set, in the term store's default working language.|
Returns: The term set for the specified store, group and term set name.



---
##### M:GSoft.Dynamite.Taxonomy.ITaxonomyService.GetTermGroupFromStore(Microsoft.SharePoint.Taxonomy.TermStore,System.String)

 Gets the term set group from the term store. 

|Name | Description |
|-----|------|
|termStore: |The term store.|
|Name | Description |
|-----|------|
|groupName: |The term set group name, in the term store's default working language.|
Returns: The term set group



---
##### M:GSoft.Dynamite.Taxonomy.MonitoredTaxonomyService.#ctor(GSoft.Dynamite.Taxonomy.ITaxonomyService,GSoft.Dynamite.Monitoring.IAggregateTimeTracker)

 Monitored taxonomy service implementation 

|Name | Description |
|-----|------|
|decorated: |The decorated object|
|Name | Description |
|-----|------|
|timeTracker: |The time tracking object|


---
##### M:GSoft.Dynamite.Taxonomy.MonitoredTaxonomyService.GetTaxonomyValueForLabel(Microsoft.SharePoint.SPSite,System.String,System.String,System.String,System.String)

 Retrieves a TaxonomyValue corresponding to a term label within a desired term store 



>If many terms are found with the corresponding label, a root term is returned if found.

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termStoreName: |The term store name|
|Name | Description |
|-----|------|
|termStoreGroupName: |The group name|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
|Name | Description |
|-----|------|
|termLabel: |The default label of the term|
Returns: The taxonomy value or null if not found



---
##### M:GSoft.Dynamite.Taxonomy.MonitoredTaxonomyService.GetTaxonomyValueForLabel(Microsoft.SharePoint.SPSite,System.String,System.String,System.String)

 Retrieves a TaxonomyValue corresponding to a term label within the default term store 



>If many terms are found with the corresponding label, a root term is returned if found.

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termStoreGroupName: |The group name|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
|Name | Description |
|-----|------|
|termLabel: |The default label of the term|
Returns: The taxonomy value or null if not found



---
##### M:GSoft.Dynamite.Taxonomy.MonitoredTaxonomyService.GetTaxonomyValueForLabel(Microsoft.SharePoint.SPSite,System.String,System.String)

 Retrieves a TaxonomyValue corresponding to a term label within the default term store in the site collection's reserved group 



> Use other overloads and specify a group name to fetch from farm-global term sets instead of being limited to the site collection's associated term group 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
|Name | Description |
|-----|------|
|termLabel: |The default label of the term|
Returns: The taxonomy value or null if not found



---
##### M:GSoft.Dynamite.Taxonomy.MonitoredTaxonomyService.GetTermForLabel(Microsoft.SharePoint.SPSite,System.String,System.String,System.String,System.String)

 Retrieves a Term corresponding to a term label within a desired term store 



>If many terms are found with the corresponding label, a root term is returned if found.

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termStoreName: |The term store name|
|Name | Description |
|-----|------|
|termStoreGroupName: |The group name|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
|Name | Description |
|-----|------|
|termLabel: |The default label of the term|
Returns: The term or null if not found



---
##### M:GSoft.Dynamite.Taxonomy.MonitoredTaxonomyService.GetTermForLabel(Microsoft.SharePoint.SPSite,System.String,System.String,System.String)

 Retrieves a Term corresponding to a term label within the default term store 



>If many terms are found with the corresponding label, a root term is returned if found.

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termStoreGroupName: |The group name|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
|Name | Description |
|-----|------|
|termLabel: |The default label of the term|
Returns: The term or null if not found



---
##### M:GSoft.Dynamite.Taxonomy.MonitoredTaxonomyService.GetTermForLabel(Microsoft.SharePoint.SPSite,System.String,System.String)

 Retrieves a Term corresponding to a term label within the default term store in the site collection's reserved group 



> Use other overloads and specify a group name to fetch from farm-global term sets instead of being limited to the site collection's associated term group 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
|Name | Description |
|-----|------|
|termLabel: |The default label of the term|
Returns: The term or null if not found



---
##### M:GSoft.Dynamite.Taxonomy.MonitoredTaxonomyService.GetTermForId(Microsoft.SharePoint.SPSite,System.Guid)

 Gets the term for identifier. 

|Name | Description |
|-----|------|
|site: |The site.|
|Name | Description |
|-----|------|
|id: |The identifier.|
Returns: The term



---
##### M:GSoft.Dynamite.Taxonomy.MonitoredTaxonomyService.GetTermForId(Microsoft.SharePoint.SPSite,System.String,System.Guid)

 Gets the term for identifier. 

|Name | Description |
|-----|------|
|site: |The site.|
|Name | Description |
|-----|------|
|termStoreName: |Name of the term store.|
|Name | Description |
|-----|------|
|id: |The identifier.|
Returns: The specific term



---
##### M:GSoft.Dynamite.Taxonomy.MonitoredTaxonomyService.GetTaxonomyValuesForLabel(Microsoft.SharePoint.SPSite,System.String,System.String,System.String,System.String)

 Retrieves all TaxonomyValues corresponding to a term label within a desired term store 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termStoreName: |The term store name|
|Name | Description |
|-----|------|
|termStoreGroupName: |The group name|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
|Name | Description |
|-----|------|
|termLabel: |The default label of the term|
Returns: A list of taxonomy values



---
##### M:GSoft.Dynamite.Taxonomy.MonitoredTaxonomyService.GetTaxonomyValuesForLabel(Microsoft.SharePoint.SPSite,System.String,System.String,System.String)

 Retrieves all TaxonomyValues corresponding to a term label within the default term store 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termStoreGroupName: |The group name|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
|Name | Description |
|-----|------|
|termLabel: |The default label of the term|
Returns: A list of taxonomy values



---
##### M:GSoft.Dynamite.Taxonomy.MonitoredTaxonomyService.GetTaxonomyValuesForLabel(Microsoft.SharePoint.SPSite,System.String,System.String)

 Retrieves all TaxonomyValues corresponding to a term label within the default term store in the site collection's reserved group 



> Use other overloads and specify a group name to fetch from farm-global term sets instead of being limited to the site collection's associated term group 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
|Name | Description |
|-----|------|
|termLabel: |The default label of the term|
Returns: A list of taxonomy values



---
##### M:GSoft.Dynamite.Taxonomy.MonitoredTaxonomyService.GetTermsForLabel(Microsoft.SharePoint.SPSite,System.String,System.String,System.String,System.String)

 Retrieves all terms corresponding to a term label within a desired term store 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termStoreName: |The term store name|
|Name | Description |
|-----|------|
|termStoreGroupName: |The group name|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
|Name | Description |
|-----|------|
|termLabel: |The default label of the term|
Returns: A list of terms



---
##### M:GSoft.Dynamite.Taxonomy.MonitoredTaxonomyService.GetTermsForLabel(Microsoft.SharePoint.SPSite,System.String,System.String,System.String)

 Retrieves a Term corresponding to a term label within the default term store 



>If many terms are found with the corresponding label, a root term is returned if found.

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termStoreGroupName: |The group name|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
|Name | Description |
|-----|------|
|termLabel: |The default label of the term|
Returns: A list of terms



---
##### M:GSoft.Dynamite.Taxonomy.MonitoredTaxonomyService.GetTermsForLabel(Microsoft.SharePoint.SPSite,System.String,System.String)

 Retrieves a Term corresponding to a term label within the default term store in the site collection's reserved group 



> Use other overloads and specify a group name to fetch from farm-global term sets instead of being limited to the site collection's associated term group 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
|Name | Description |
|-----|------|
|termLabel: |The default label of the term|
Returns: A list of terms



---
##### M:GSoft.Dynamite.Taxonomy.MonitoredTaxonomyService.GetTaxonomyValuesForTermSet(Microsoft.SharePoint.SPSite,System.String,System.String,System.String)

 Retrieves all TaxonomyValues corresponding to a term store term set 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termStoreName: |The term store name|
|Name | Description |
|-----|------|
|termStoreGroupName: |The group name|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
Returns: A list of taxonomy values



---
##### M:GSoft.Dynamite.Taxonomy.MonitoredTaxonomyService.GetTaxonomyValuesForTermSet(Microsoft.SharePoint.SPSite,System.String,System.String)

 Retrieves all TaxonomyValues corresponding to a term set in the default term store 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termStoreGroupName: |The group name|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
Returns: A list of taxonomy values



---
##### M:GSoft.Dynamite.Taxonomy.MonitoredTaxonomyService.GetTaxonomyValuesForTermSet(Microsoft.SharePoint.SPSite,System.String)

 Retrieves all TaxonomyValues corresponding to a term set in the default term store from the site collection's reserved group 



> Use other overloads and specify a group name to fetch from farm-global term sets instead of being limited to the site collection's associated term group 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
Returns: A list of taxonomy values



---
##### M:GSoft.Dynamite.Taxonomy.MonitoredTaxonomyService.GetTermsForTermSet(Microsoft.SharePoint.SPSite,System.String,System.String,System.String)

 Retrieves all Terms corresponding to a term store term set 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termStoreName: |The term store name|
|Name | Description |
|-----|------|
|termStoreGroupName: |The group name|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
Returns: A list of taxonomy values



---
##### M:GSoft.Dynamite.Taxonomy.MonitoredTaxonomyService.GetTermsForTermSet(Microsoft.SharePoint.SPSite,System.String,System.String)

 Retrieves all Terms corresponding to a term set in the default term store 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termStoreGroupName: |The group name|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
Returns: A list of taxonomy values



---
##### M:GSoft.Dynamite.Taxonomy.MonitoredTaxonomyService.GetTermsForTermSet(Microsoft.SharePoint.SPSite,System.String)

 Retrieves all Terms corresponding to a term set in the default term store 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
Returns: A list of taxonomy values



---
##### M:GSoft.Dynamite.Taxonomy.MonitoredTaxonomyService.GetTermSetFromGroup(Microsoft.SharePoint.Taxonomy.TermStore,Microsoft.SharePoint.Taxonomy.Group,System.String)

 Gets the term set from group. 

|Name | Description |
|-----|------|
|termStore: |The term store.|
|Name | Description |
|-----|------|
|group: |The group.|
|Name | Description |
|-----|------|
|termSetName: |Name of the term set.|
Returns: The term set for the specified store, group and term set name.



---
##### M:GSoft.Dynamite.Taxonomy.MonitoredTaxonomyService.GetTermForIdInTermSet(Microsoft.SharePoint.SPSite,System.String,System.Guid)

 Gets the term for identifier within site collection specific term store group. 

|Name | Description |
|-----|------|
|site: |The Site.|
|Name | Description |
|-----|------|
|termSetName: |The name of the term set containing the term|
|Name | Description |
|-----|------|
|id: |The GUID of the term to get.|
Returns: The term found



---
##### M:GSoft.Dynamite.Taxonomy.MonitoredTaxonomyService.GetTermForIdInTermSet(Microsoft.SharePoint.SPSite,System.String,System.String,System.Guid)

 Gets the term for identifier 

|Name | Description |
|-----|------|
|site: |The Site.|
|Name | Description |
|-----|------|
|termStoreGroupName: |The Group Name in the term store|
|Name | Description |
|-----|------|
|termSetName: |The name of the term set containing the term|
|Name | Description |
|-----|------|
|id: |The GUID of the term to get.|
Returns: The term



---
##### M:GSoft.Dynamite.Taxonomy.MonitoredTaxonomyService.GetTermPathFromRootToTerm(Microsoft.SharePoint.SPSite,System.Guid,System.Guid,System.Boolean)

 Get all parent terms from source term to root term in the term set 

|Name | Description |
|-----|------|
|site: |The current site collection.|
|Name | Description |
|-----|------|
|termSetId: |The term set id.|
|Name | Description |
|-----|------|
|termId: |The term.|
|Name | Description |
|-----|------|
|parentFirst: |if set to `true`, includes the [parent first].|
Returns:  List of terms. 



---
##### M:GSoft.Dynamite.Taxonomy.MonitoredTaxonomyService.GetTermGroupFromStore(Microsoft.SharePoint.Taxonomy.TermStore,System.String)

 Gets the term set group from the term store. 

|Name | Description |
|-----|------|
|termStore: |The term store.|
|Name | Description |
|-----|------|
|groupName: |The term set group name, in the term store's default working language.|
Returns: The term set group



---
# T:GSoft.Dynamite.Taxonomy.SiteTaxonomyCache

 The site taxonomy cache. 



---
##### M:GSoft.Dynamite.Taxonomy.SiteTaxonomyCache.#ctor(Microsoft.SharePoint.SPSite)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Taxonomy.SiteTaxonomyCache]] class. 

|Name | Description |
|-----|------|
|site: | The site. |


---
##### M:GSoft.Dynamite.Taxonomy.SiteTaxonomyCache.#ctor(Microsoft.SharePoint.SPSite,System.String)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Taxonomy.SiteTaxonomyCache]] class. 

|Name | Description |
|-----|------|
|site: | The site. |
|Name | Description |
|-----|------|
|termStoreName: | The term store name. |


---
##### P:GSoft.Dynamite.Taxonomy.SiteTaxonomyCache.SiteId

 Gets or sets the site id. 



---
##### P:GSoft.Dynamite.Taxonomy.SiteTaxonomyCache.TaxonomySession

 Gets or sets the taxonomy session. 



---
##### P:GSoft.Dynamite.Taxonomy.SiteTaxonomyCache.SiteCollectionGroup

 Gets or sets the site collection group. 



---
# T:GSoft.Dynamite.Taxonomy.TaxonomyHelper

 Helper class for managing Taxonomy. 



---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyHelper.#ctor(GSoft.Dynamite.Events.IEventReceiverHelper)

 Creates a taxonomy helper. 

|Name | Description |
|-----|------|
|eventReceiverHelper: |An event receiver helper.|


---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyHelper.AssignTermStoreMappingToField(Microsoft.SharePoint.SPSite,Microsoft.SharePoint.SPField,GSoft.Dynamite.Taxonomy.TaxonomyContext)

 Applies a term store mapping to a SharePoint field 

|Name | Description |
|-----|------|
|site: |The current site collection|
|Name | Description |
|-----|------|
|field: |The site or list column to map to the term store|
|Name | Description |
|-----|------|
|columnTermStoreMapping: | The term set or sub-term-specific anchor which will determine what's available in the field's taxonomy picker |


---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyHelper.AssignTermSetToSiteColumn(Microsoft.SharePoint.SPWeb,System.Guid,System.String,System.String,System.String,System.String)

 Assigns a term set to a site column. 

|Name | Description |
|-----|------|
|web: |The web containing the field.|
|Name | Description |
|-----|------|
|fieldId: |The field to associate with the term set.|
|Name | Description |
|-----|------|
|termStoreName: |The name of the term store.|
|Name | Description |
|-----|------|
|termStoreGroupName: |The name of the term store group.|
|Name | Description |
|-----|------|
|termSetName: |The name of the term set to assign to the column.|
|Name | Description |
|-----|------|
|termSubsetName: |The name of the term sub set the term is attached to. This parameter can be null.|


---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyHelper.AssignTermSetToSiteColumn(Microsoft.SharePoint.SPWeb,System.Guid,System.String,System.String,System.String)

 Assigns a term set to a site column in the default site collection term store. 

|Name | Description |
|-----|------|
|web: |The web containing the field.|
|Name | Description |
|-----|------|
|fieldId: |The field to associate with the term set.|
|Name | Description |
|-----|------|
|termStoreGroupName: |The name of the term store group.|
|Name | Description |
|-----|------|
|termSetName: |The name of the term set to assign to the column.|
|Name | Description |
|-----|------|
|termSubsetName: |The name of the term sub set the term is attached to. This parameter can be null.|


---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyHelper.AssignTermSetToSiteColumn(Microsoft.SharePoint.SPWeb,System.Guid,System.String,System.String)

 Assigns a term set to a site column in the default term store from the site collection's reserved group term store. 

|Name | Description |
|-----|------|
|web: |The web containing the field.|
|Name | Description |
|-----|------|
|fieldId: |The field to associate with the term set.|
|Name | Description |
|-----|------|
|termSetName: |The name of the term set to assign to the column.|
|Name | Description |
|-----|------|
|termSubsetName: |The name of the term sub set the term is attached to. This parameter can be null.|


---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyHelper.AssignTermSetToSiteColumn(Microsoft.SharePoint.SPWeb,System.Guid,System.Guid,System.Guid,System.Guid)

 Assigns a term set to a site column in the default site collection term store. 

|Name | Description |
|-----|------|
|web: |The web containing the field.|
|Name | Description |
|-----|------|
|fieldId: |The field to associate with the term set.|
|Name | Description |
|-----|------|
|termStoreGroupId: |The term store group identifier.|
|Name | Description |
|-----|------|
|termSetId: |The term set identifier.|
|Name | Description |
|-----|------|
|termSubsetId: |The ID of the term sub set the term is attached to.|


---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyHelper.AssignTermSetToListColumn(Microsoft.SharePoint.SPList,System.Guid,System.String,System.String,System.String,System.String)

 Assigns a term set to a list column. 

|Name | Description |
|-----|------|
|list: |The list containing the field.|
|Name | Description |
|-----|------|
|fieldId: |The field to associate with the term set.|
|Name | Description |
|-----|------|
|termStoreName: |The name of the term store.|
|Name | Description |
|-----|------|
|termStoreGroupName: |The name of the term store group.|
|Name | Description |
|-----|------|
|termSetName: |The name of the term set to assign to the column.|
|Name | Description |
|-----|------|
|termSubsetName: |The name of the term sub set the term is attached to. This parameter can be null.|


---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyHelper.AssignTermSetToListColumn(Microsoft.SharePoint.SPList,System.Guid,System.Guid,System.Guid,System.Guid)

 Assigns a term set to a list column in the default site collection term store. 

|Name | Description |
|-----|------|
|list: |The list containing the field.|
|Name | Description |
|-----|------|
|fieldId: |The field to associate with the term set.|
|Name | Description |
|-----|------|
|termStoreGroupId: |The term store group identifier.|
|Name | Description |
|-----|------|
|termSetId: |The term set identifier.|
|Name | Description |
|-----|------|
|termSubsetId: |The ID of the term sub set the term is attached to.|


---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyHelper.AssignTermSetToListColumn(Microsoft.SharePoint.SPList,System.Guid,System.String,System.String,System.String)

 Assigns a global farm-wide term set to a list column term store. 

|Name | Description |
|-----|------|
|list: |The list containing the field.|
|Name | Description |
|-----|------|
|fieldId: |The field to associate with the term set.|
|Name | Description |
|-----|------|
|termStoreGroupName: |The name of the term store group.|
|Name | Description |
|-----|------|
|termSetName: |The name of the term set to assign to the column.|
|Name | Description |
|-----|------|
|termSubsetName: |The name of the term sub set the term is attached to. This parameter can be null.|


---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyHelper.AssignTermSetToListColumn(Microsoft.SharePoint.SPList,System.Guid,System.String,System.String)

 Assigns a local site-collection-specific term set to a list column term store. 

|Name | Description |
|-----|------|
|list: |The list containing the field.|
|Name | Description |
|-----|------|
|fieldId: |The field to associate with the term set.|
|Name | Description |
|-----|------|
|termSetName: |The name of the term set to assign to the column.|
|Name | Description |
|-----|------|
|termSubsetName: |The name of the term sub set the term is attached to. This parameter can be null.|


---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyHelper.EnsureTaxonomyEventReceivers(Microsoft.SharePoint.SPEventReceiverDefinitionCollection)

 Ensures the taxonomy event receivers. 

|Name | Description |
|-----|------|
|eventReceivers: |The event receivers definition collection.|
[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: All null parameters.



---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyHelper.EnableListEnterpriseKeywordsSetting(Microsoft.SharePoint.SPList,System.Boolean)

 Changes the Enterprise Keywords setting on a list 



>To disable Enterprise Keywords, delete the field from the list manually.

|Name | Description |
|-----|------|
|list: |The list|
|Name | Description |
|-----|------|
|keywordsAsSocialTags: |Whether the list's keywords should be used as MySite social tags|


---
# T:GSoft.Dynamite.Taxonomy.TaxonomyContext

 Represents a SharePoint taxonomy field binding context. I.e. defines the term set or sub-term of a term set that will serve to limit in the choices of a taxonomy value picker dialog for a particular taxonomy field. 



---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyContext.#ctor

 Default empty constructor for serialization purposes. 



---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyContext.#ctor(GSoft.Dynamite.Taxonomy.TermSetInfo)

 Initializes a new instance of [[|T:GSoft.Dynamite.Taxonomy.TaxonomyContext]] using a term set metadata object. Users' choices will be limited to all terms in the term set in the taxonomy picker dialog. 

|Name | Description |
|-----|------|
|termSetInfo: |The taxonomy field's limiting term set|


---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyContext.#ctor(GSoft.Dynamite.Taxonomy.TermInfo)

 Initializes a new instance of [[|T:GSoft.Dynamite.Taxonomy.TaxonomyContext]] using a taxonomy term metadata object. Users' choices will be limited to sub-terms of the specified term. 

|Name | Description |
|-----|------|
|limitingSubTermInfo: |The term by which the choices of the users will be limited in the taxonomy pickers|


---
##### P:GSoft.Dynamite.Taxonomy.TaxonomyContext.TermStore

 Context's term group. Assume Default Farm Term Store if this property is null. 



---
##### P:GSoft.Dynamite.Taxonomy.TaxonomyContext.Group

 Context's term group. Assume Default Site Collection Term Group if this property is null. 



---
##### P:GSoft.Dynamite.Taxonomy.TaxonomyContext.TermSet

 Context's term set. 



---
##### P:GSoft.Dynamite.Taxonomy.TaxonomyContext.TermSubset

 Terms that limits the choices of term options further. Assume that field is bound to term set if this property is null. 



---
# T:GSoft.Dynamite.Taxonomy.TaxonomyService

 Helper class for interacting with the Managed Metadata Service 



> For all methods: if a term or a term set is not found by its default label in the term store's default working language, the other alternate available languages should be attempted. 



---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyService.#ctor(GSoft.Dynamite.Taxonomy.ISiteTaxonomyCacheManager)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Taxonomy.TaxonomyService]] class. 

|Name | Description |
|-----|------|
|taxonomyCacheManager: |The taxonomy cache manager|


---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyService.GetTaxonomyValueForLabel(Microsoft.SharePoint.SPSite,System.String,System.String,System.String,System.String)

 Retrieves a TaxonomyValue corresponding to a term label within a desired term store 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termStoreName: |The term store name|
|Name | Description |
|-----|------|
|termStoreGroupName: |The group name|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
|Name | Description |
|-----|------|
|termLabel: |The default label of the term|
Returns: The taxonomy value or null if not found



---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyService.GetTaxonomyValueForLabel(Microsoft.SharePoint.SPSite,System.String,System.String,System.String)

 Retrieves a TaxonomyValue corresponding to a term label within the default term store 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termStoreGroupName: |The group name|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
|Name | Description |
|-----|------|
|termLabel: |The default label of the term|
Returns: The taxonomy value or null if not found



---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyService.GetTaxonomyValueForLabel(Microsoft.SharePoint.SPSite,System.String,System.String)

 Retrieves a TaxonomyValue corresponding to a term label within the default term store in the site collection's reserved group 



> Use other overloads and specify a group name to fetch from farm-global term sets instead of being limited to the site collection's associated term group 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
|Name | Description |
|-----|------|
|termLabel: |The default label of the term|
Returns: The taxonomy value or null if not found



---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyService.GetTermForLabel(Microsoft.SharePoint.SPSite,System.String,System.String,System.String,System.String)

 Retrieves a Term corresponding to a term label within a desired term store 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termStoreName: |The term store name|
|Name | Description |
|-----|------|
|termStoreGroupName: |The group name|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
|Name | Description |
|-----|------|
|termLabel: |The default label of the term|
Returns: The term or null if not found



---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyService.GetTermForLabel(Microsoft.SharePoint.SPSite,System.String,System.String,System.String)

 Retrieves a Term corresponding to a term label within the default term store 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termStoreGroupName: |The group name|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
|Name | Description |
|-----|------|
|termLabel: |The default label of the term|
Returns: The term or null if not found



---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyService.GetTermForLabel(Microsoft.SharePoint.SPSite,System.String,System.String)

 Retrieves a Term corresponding to a term label within the default term store in the site collection's reserved group 



> Use other overloads and specify a group name to fetch from farm-global term sets instead of being limited to the site collection's associated term group 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
|Name | Description |
|-----|------|
|termLabel: |The default label of the term|
Returns: The term or null if not found



---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyService.GetTermForId(Microsoft.SharePoint.SPSite,System.Guid)

 Gets the term for identifier. 

|Name | Description |
|-----|------|
|site: |The site.|
|Name | Description |
|-----|------|
|id: |The identifier.|
Returns: The term



---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyService.GetTermForId(Microsoft.SharePoint.SPSite,System.String,System.Guid)

 Gets the term for identifier. 

|Name | Description |
|-----|------|
|site: |The site.|
|Name | Description |
|-----|------|
|termStoreName: |Name of the term store.|
|Name | Description |
|-----|------|
|id: |The identifier.|
Returns: The specific term.



---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyService.GetTermForIdInTermSet(Microsoft.SharePoint.SPSite,System.String,System.Guid)

 Gets the term for identifier within site collection specific term store group. 

|Name | Description |
|-----|------|
|site: |The Site.|
|Name | Description |
|-----|------|
|termSetName: |The name of the term set containing the term|
|Name | Description |
|-----|------|
|id: |The GUID of the term to get.|
Returns: The term



---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyService.GetTermForIdInTermSet(Microsoft.SharePoint.SPSite,System.String,System.String,System.Guid)

 Gets the term for identifier 

|Name | Description |
|-----|------|
|site: |The Site.|
|Name | Description |
|-----|------|
|termStoreGroupName: |The Group Name in the term store|
|Name | Description |
|-----|------|
|termSetName: |The name of the term set containing the term|
|Name | Description |
|-----|------|
|id: |The GUID of the term to get.|
Returns: The term



---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyService.GetTaxonomyValuesForLabel(Microsoft.SharePoint.SPSite,System.String,System.String,System.String,System.String)

 Retrieves all TaxonomyValues corresponding to a term label within a desired term store 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termStoreName: |The term store name|
|Name | Description |
|-----|------|
|termStoreGroupName: |The group name|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
|Name | Description |
|-----|------|
|termLabel: |The default label of the term|
Returns: A list of taxonomy values



---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyService.GetTaxonomyValuesForLabel(Microsoft.SharePoint.SPSite,System.String,System.String,System.String)

 Retrieves all TaxonomyValues corresponding to a term label within the default term store 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termStoreGroupName: |The group name|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
|Name | Description |
|-----|------|
|termLabel: |The default label of the term|
Returns: A list of taxonomy values



---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyService.GetTaxonomyValuesForLabel(Microsoft.SharePoint.SPSite,System.String,System.String)

 Retrieves all TaxonomyValues corresponding to a term label within the default term store in the site collection's reserved group 



> Use other overloads and specify a group name to fetch from farm-global term sets instead of being limited to the site collection's associated term group 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
|Name | Description |
|-----|------|
|termLabel: |The default label of the term|
Returns: A list of taxonomy values



---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyService.GetTaxonomyValuesForTermSet(Microsoft.SharePoint.SPSite,System.String,System.String,System.String)

 Retrieves all TaxonomyValues corresponding to a term store term set 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termStoreName: |The term store name|
|Name | Description |
|-----|------|
|termStoreGroupName: |The group name|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
Returns: A list of taxonomy values



---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyService.GetTaxonomyValuesForTermSet(Microsoft.SharePoint.SPSite,System.String,System.String)

 Retrieves all TaxonomyValues corresponding to a term store term set 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termStoreGroupName: |The group name|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
Returns: A list of taxonomy values



---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyService.GetTaxonomyValuesForTermSet(Microsoft.SharePoint.SPSite,System.String)

 Retrieves all TaxonomyValues corresponding to a term set in the default term store from the site collection's reserved group 



> Use other overloads and specify a group name to fetch from farm-global term sets instead of being limited to the site collection's associated term group 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
Returns: A list of taxonomy values



---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyService.GetTermsForLabel(Microsoft.SharePoint.SPSite,System.String,System.String,System.String,System.String)

 Retrieves all terms corresponding to a term label within a desired term store 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termStoreName: |The term store name|
|Name | Description |
|-----|------|
|termStoreGroupName: |The group name|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
|Name | Description |
|-----|------|
|termLabel: |The default label of the term|
Returns: A list of terms



---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyService.GetTermsForLabel(Microsoft.SharePoint.SPSite,System.String,System.String,System.String)

 Retrieves a Term corresponding to a term label within the default term store 



>If many terms are found with the corresponding label, a root term is returned if found.

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termStoreGroupName: |The group name|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
|Name | Description |
|-----|------|
|termLabel: |The default label of the term|
Returns: A list of terms



---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyService.GetTermsForLabel(Microsoft.SharePoint.SPSite,System.String,System.String)

 Retrieves a Term corresponding to a term label within the default term store in the site collection's reserved group 



> Use other overloads and specify a group name to fetch from farm-global term sets instead of being limited to the site collection's associated term group 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
|Name | Description |
|-----|------|
|termLabel: |The default label of the term|
Returns: A list of terms



---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyService.GetTermsForTermSet(Microsoft.SharePoint.SPSite,System.String,System.String,System.String)

 Retrieves all terms corresponding to a term label within a desired term store 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termStoreName: |The term store name|
|Name | Description |
|-----|------|
|termStoreGroupName: |The group name|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
Returns: A list of terms



---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyService.GetTermsForTermSet(Microsoft.SharePoint.SPSite,System.String,System.String)

 Retrieves all terms corresponding to a term label within a desired term store 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termStoreGroupName: |The group name|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
Returns: A list of terms



---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyService.GetTermsForTermSet(Microsoft.SharePoint.SPSite,System.String)

 Retrieves all Terms corresponding to a term set in the default term store from the site collection's reserved group 



> Use other overloads and specify a group name to fetch from farm-global term sets instead of being limited to the site collection's associated term group 

|Name | Description |
|-----|------|
|site: |The current site|
|Name | Description |
|-----|------|
|termSetName: |The term set name|
Returns: A list of taxonomy values



---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyService.GetTermSetFromGroup(Microsoft.SharePoint.Taxonomy.TermStore,Microsoft.SharePoint.Taxonomy.Group,System.String)

 Gets the term set from group. 

|Name | Description |
|-----|------|
|termStore: |The term store.|
|Name | Description |
|-----|------|
|group: |The group.|
|Name | Description |
|-----|------|
|termSetName: |Name of the term set.|
Returns: The term set for the specified store, group and term set name.

[[T:System.ArgumentException|T:System.ArgumentException]]: Could not find term set with name + termSetName + in group + group.Name



---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyService.GetTermGroupFromStore(Microsoft.SharePoint.Taxonomy.TermStore,System.String)

 Gets the term set group from the term store. 

|Name | Description |
|-----|------|
|termStore: |The term store.|
|Name | Description |
|-----|------|
|groupName: |The term set group name, in the term store's default working language.|
Returns: The term set group



---
##### M:GSoft.Dynamite.Taxonomy.TaxonomyService.GetTermPathFromRootToTerm(Microsoft.SharePoint.SPSite,System.Guid,System.Guid,System.Boolean)

 Get all parent terms from a source term to root term in the term set. 

|Name | Description |
|-----|------|
|site: |The current site collection.|
|Name | Description |
|-----|------|
|termSetId: |The term set id.|
|Name | Description |
|-----|------|
|termId: |The term.|
|Name | Description |
|-----|------|
|parentFirst: |if set to `true`, includes the [parent first].|
Returns:  List of terms. 



---
# T:GSoft.Dynamite.Catalogs.CatalogHelper

 Helper class for Cross Site Publishing operations 



---
# T:GSoft.Dynamite.Catalogs.ICatalogHelper

 Helper class for Cross Site Publishing operations 



---
##### M:GSoft.Dynamite.Catalogs.ICatalogHelper.EnsureCatalog(Microsoft.SharePoint.SPWeb,GSoft.Dynamite.Catalogs.CatalogInfo)

 Ensure a catalog 

|Name | Description |
|-----|------|
|web: |The web object|
|Name | Description |
|-----|------|
|catalog: |The catalog|
Returns: The list object



---
##### M:GSoft.Dynamite.Catalogs.ICatalogHelper.EnsureCatalog(Microsoft.SharePoint.SPWeb,System.Collections.Generic.ICollection{GSoft.Dynamite.Catalogs.CatalogInfo})

 Ensure catalogs in the web 

|Name | Description |
|-----|------|
|web: |The web|
|Name | Description |
|-----|------|
|catalogs: |The catalogs|
Returns: The catalogs list



---
##### M:GSoft.Dynamite.Catalogs.ICatalogHelper.GetCatalogConnectionSettings(Microsoft.SharePoint.SPSite,System.String,System.String)

 Method to get a CatalogConnectionSettings from the site 

|Name | Description |
|-----|------|
|site: |The SPSite to get the connection from|
|Name | Description |
|-----|------|
|webAbsoluteUrl: |The server relative url where the catalog belong|
|Name | Description |
|-----|------|
|catalogWebRelativeUrl: |The root url of the catalog.|
Returns: A catalogConnectionSettings object



---
##### M:GSoft.Dynamite.Catalogs.ICatalogHelper.GetCatalogConnectionSettings(Microsoft.SharePoint.SPSite,System.Uri,System.Uri)

 Method to get a CatalogConnectionSettings from the site 

|Name | Description |
|-----|------|
|site: |The SPSite to get the connection from|
|Name | Description |
|-----|------|
|webAbsoluteUrl: |The full absolute url of the catalog|
|Name | Description |
|-----|------|
|catalogWebRelativeUrl: |The root url of the catalog.|
Returns: A catalogConnectionSettings object



---
##### M:GSoft.Dynamite.Catalogs.ICatalogHelper.EnsureCatalogConnection(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Catalogs.CatalogConnectionInfo)

 Creates a new catalog connection 

|Name | Description |
|-----|------|
|site: |The target site|
|Name | Description |
|-----|------|
|catalogConnectionInfo: |The catalog connection information|


---
##### M:GSoft.Dynamite.Catalogs.ICatalogHelper.DeleteCatalogConnection(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Catalogs.CatalogConnectionInfo)

 Delete a catalog connection 

|Name | Description |
|-----|------|
|site: |The target site|
|Name | Description |
|-----|------|
|catalogConnectionInfo: |The catalog connection information|


---
##### M:GSoft.Dynamite.Catalogs.ICatalogHelper.CreateCatalogConnection(Microsoft.SharePoint.SPSite,Microsoft.SharePoint.Publishing.CatalogConnectionSettings,System.Boolean)

 Method to create a catalog connection 

|Name | Description |
|-----|------|
|site: |The site where to create the connection|
|Name | Description |
|-----|------|
|catalogConnectionSettings: |The catalog connection settings to create|
|Name | Description |
|-----|------|
|overwriteIfExist: |if true and existing, the connection will be deleted then recreated|


---
##### M:GSoft.Dynamite.Catalogs.ICatalogHelper.DeleteCatalogConnection(Microsoft.SharePoint.SPSite,Microsoft.SharePoint.Publishing.CatalogConnectionSettings)

 Delete a catalog connection 

|Name | Description |
|-----|------|
|site: |The site where to delete the connection|
|Name | Description |
|-----|------|
|catalogConnectionSettings: |The catalog connection settings to create|


---
##### M:GSoft.Dynamite.Catalogs.CatalogHelper.#ctor(GSoft.Dynamite.Logging.ILogger,GSoft.Dynamite.Lists.IListHelper,GSoft.Dynamite.Globalization.IResourceLocator)

 Default constructor with dependency injection 

|Name | Description |
|-----|------|
|logger: |The logger|
|Name | Description |
|-----|------|
|listHelper: |The list helper|
|Name | Description |
|-----|------|
|resourceLocator: |The resource locator|


---
##### M:GSoft.Dynamite.Catalogs.CatalogHelper.EnsureCatalog(Microsoft.SharePoint.SPWeb,GSoft.Dynamite.Catalogs.CatalogInfo)

 Ensure a catalog 

|Name | Description |
|-----|------|
|web: |The web object|
|Name | Description |
|-----|------|
|catalog: |The catalog|
Returns: The list object



---
##### M:GSoft.Dynamite.Catalogs.CatalogHelper.EnsureCatalog(Microsoft.SharePoint.SPWeb,System.Collections.Generic.ICollection{GSoft.Dynamite.Catalogs.CatalogInfo})

 Ensure catalogs in the web 

|Name | Description |
|-----|------|
|web: |The web|
|Name | Description |
|-----|------|
|catalogs: |The catalogs|
Returns: The catalogs list



---
##### M:GSoft.Dynamite.Catalogs.CatalogHelper.GetCatalogConnectionSettings(Microsoft.SharePoint.SPSite,System.String,System.String)

 Method to get a CatalogConnectionSettings from the site 

|Name | Description |
|-----|------|
|site: |The SPSite to get the connection from|
|Name | Description |
|-----|------|
|webAbsoluteUrl: |The full absolute url of the catalog|
|Name | Description |
|-----|------|
|catalogWebRelativeUrl: |The root url of the catalog.|
Returns: A catalogConnectionSettings object



---
##### M:GSoft.Dynamite.Catalogs.CatalogHelper.GetCatalogConnectionSettings(Microsoft.SharePoint.SPSite,System.Uri,System.Uri)

 Method to get a CatalogConnectionSettings from the site 

|Name | Description |
|-----|------|
|site: |The SPSite to get the connection from|
|Name | Description |
|-----|------|
|webAbsoluteUrl: |The full absolute url of the catalog|
|Name | Description |
|-----|------|
|catalogWebRelativeUrl: |The root url of the catalog.|
Returns: A catalogConnectionSettings object



---
##### M:GSoft.Dynamite.Catalogs.CatalogHelper.DeleteCatalogConnection(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Catalogs.CatalogConnectionInfo)

 Delete a catalog connection 

|Name | Description |
|-----|------|
|site: |The target site|
|Name | Description |
|-----|------|
|catalogConnectionInfo: |The catalog connection information|


---
##### M:GSoft.Dynamite.Catalogs.CatalogHelper.EnsureCatalogConnection(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Catalogs.CatalogConnectionInfo)

 Creates a new catalog connection 

|Name | Description |
|-----|------|
|site: |The target site|
|Name | Description |
|-----|------|
|catalogConnectionInfo: |The catalog connection information|


---
##### M:GSoft.Dynamite.Catalogs.CatalogHelper.CreateCatalogConnection(Microsoft.SharePoint.SPSite,Microsoft.SharePoint.Publishing.CatalogConnectionSettings,System.Boolean)

 Method to create a catalog connection 

|Name | Description |
|-----|------|
|site: |The site where to create the connection|
|Name | Description |
|-----|------|
|catalogConnectionSettings: |The catalog connection settings to create|
|Name | Description |
|-----|------|
|overwriteIfExist: |if true and existing, the connection will be deleted then recreated|


---
##### M:GSoft.Dynamite.Catalogs.CatalogHelper.DeleteCatalogConnection(Microsoft.SharePoint.SPSite,Microsoft.SharePoint.Publishing.CatalogConnectionSettings)

 Delete a catalog connection 

|Name | Description |
|-----|------|
|site: |The site where to delete the connection|
|Name | Description |
|-----|------|
|catalogConnectionSettings: |The catalog connection settings to create|


---
##### M:GSoft.Dynamite.Catalogs.CatalogHelper.SetListAsCatalog(Microsoft.SharePoint.SPList,System.Collections.Generic.IEnumerable{System.String})

 Set a SharePoint as a product catalog without navigation term associated Note: For more information, see PublishingCatalogUtility in Microsoft.SharePoint.Publishing 

|Name | Description |
|-----|------|
|list: |The SharePoint list.|
|Name | Description |
|-----|------|
|availableFields: |List of internal field names that are available through the catalog.|
Returns:  The SharePoint list configured as a catalog. 



---
##### M:GSoft.Dynamite.Catalogs.CatalogHelper.SetListAsCatalog(Microsoft.SharePoint.SPList,System.Collections.Generic.IEnumerable{System.String},System.Boolean)

 Set a SharePoint as a product catalog without navigation term associated Note: For more information, see PublishingCatalogUtility in Microsoft.SharePoint.Publishing 

|Name | Description |
|-----|------|
|list: |The SharePoint list.|
|Name | Description |
|-----|------|
|availableFields: |List of internal field names that are available through the catalog.|
|Name | Description |
|-----|------|
|activateAnonymousAccess: |if set to `true` [activate anonymous access].|
Returns:  The SharePoint list configured as a catalog. 



---
##### M:GSoft.Dynamite.Catalogs.CatalogHelper.SetListAsCatalog(Microsoft.SharePoint.SPList,System.Collections.Generic.IEnumerable{System.String},System.String)

 Set a SharePoint as a product catalog with a taxonomy term for navigation. 

|Name | Description |
|-----|------|
|list: |The SharePoint list.|
|Name | Description |
|-----|------|
|availableFields: |List of internal field names that are available through the catalog.|
|Name | Description |
|-----|------|
|taxonomyFieldMap: |The taxonomy field that will be used for navigation.|
Returns: The SharePoint list configured as a catalog.



---
##### M:GSoft.Dynamite.Catalogs.CatalogHelper.SetListAsCatalog(Microsoft.SharePoint.SPList,System.Collections.Generic.IEnumerable{System.String},System.String,System.Boolean)

 Set a SharePoint as a product catalog with a taxonomy term for navigation. 

|Name | Description |
|-----|------|
|list: |The SharePoint list.|
|Name | Description |
|-----|------|
|availableFields: |List of internal field names that are available through the catalog.|
|Name | Description |
|-----|------|
|taxonomyFieldMap: |The taxonomy field that will be used for navigation.|
|Name | Description |
|-----|------|
|activateAnonymousAccess: |if set to `true` [activate anonymous access].|
Returns:  The SharePoint list configured as a catalog. 



---
# T:GSoft.Dynamite.Utils.Cloner

 A utility class for creating clones. 



---
##### M:GSoft.Dynamite.Utils.Cloner.BinaryClone``1(``0)

 Performs a binary clone using a binary formatter. 

# T

The type of object being cloned.

---
|Name | Description |
|-----|------|
|source: |The source.|
Returns: The clone.



---
##### M:GSoft.Dynamite.Utils.Cloner.XmlClone``1(``0)

 Creates a clone by using XML serialization and deserialization. 

# T

The type of object being cloned.

---
|Name | Description |
|-----|------|
|source: |The source.|
Returns: The clone.



---
# T:GSoft.Dynamite.Documents.ContentOrganizerHelper

 SharePoint Content Organizer Helper 



---
# T:GSoft.Dynamite.Documents.IContentOrganizerHelper

 SharePoint Content Organizer Helper 



---
##### M:GSoft.Dynamite.Documents.IContentOrganizerHelper.CreateCustomRule(Microsoft.SharePoint.SPWeb,System.String,System.String,System.String,System.String,System.Int32,System.Boolean,System.String,System.String)

 Create a custom rule for the content organizer (Without folder auto creation) 

|Name | Description |
|-----|------|
|web: |The web|
|Name | Description |
|-----|------|
|ruleName: |The rule name|
|Name | Description |
|-----|------|
|ruleDescription: |The rule description|
|Name | Description |
|-----|------|
|contentType: |The content type name|
|Name | Description |
|-----|------|
|conditionXml: |Conditions in XML|
|Name | Description |
|-----|------|
|priority: |Rule priority|
|Name | Description |
|-----|------|
|routeToExternalLocation: |Route to external location|
|Name | Description |
|-----|------|
|targetPath: |The target path|
|Name | Description |
|-----|------|
|customerRouterName: |Custom router name|


---
##### M:GSoft.Dynamite.Documents.IContentOrganizerHelper.DeleteCustomRule(Microsoft.SharePoint.SPWeb,System.String)

 Delete a custom rule 

|Name | Description |
|-----|------|
|web: |the web|
|Name | Description |
|-----|------|
|ruleName: |The rule name|


---
##### M:GSoft.Dynamite.Documents.IContentOrganizerHelper.DeleteCustomRouter(Microsoft.SharePoint.SPWeb,System.String)

 Delete a custom router 

|Name | Description |
|-----|------|
|web: |The web|
|Name | Description |
|-----|------|
|routerName: |The router name|


---
##### M:GSoft.Dynamite.Documents.IContentOrganizerHelper.CreateCustomRouter(Microsoft.SharePoint.SPWeb,System.String,System.String,System.String)

 Create a custom router for a web content organizer 

|Name | Description |
|-----|------|
|web: |The web|
|Name | Description |
|-----|------|
|routerName: |Router name|
|Name | Description |
|-----|------|
|routerAssemblyName: |Router assembly name|
|Name | Description |
|-----|------|
|routerClassName: |Router class name in the assembly|


---
##### M:GSoft.Dynamite.Documents.IContentOrganizerHelper.GetDropOffLibrary(Microsoft.SharePoint.SPWeb)

 Get the content organizer Drop Off Library for a SPWeb 

|Name | Description |
|-----|------|
|web: |The web|
Returns: The Drop Off Library list



---
##### M:GSoft.Dynamite.Documents.IContentOrganizerHelper.ForceContentOrganizerTimerJobProcessing(Microsoft.SharePoint.SPSite)

 Force content organizer timer job to run 

|Name | Description |
|-----|------|
|site: | The site. |


---
##### M:GSoft.Dynamite.Documents.ContentOrganizerHelper.CreateCustomRule(Microsoft.SharePoint.SPWeb,System.String,System.String,System.String,System.String,System.Int32,System.Boolean,System.String,System.String)

 Create a custom rule for the content organizer (Without folder auto creation) 

|Name | Description |
|-----|------|
|web: |The web|
|Name | Description |
|-----|------|
|ruleName: |The rule name|
|Name | Description |
|-----|------|
|ruleDescription: |The rule description|
|Name | Description |
|-----|------|
|contentType: |The content type name|
|Name | Description |
|-----|------|
|conditionXml: |Conditions in XML|
|Name | Description |
|-----|------|
|priority: |Rule priority|
|Name | Description |
|-----|------|
|routeToExternalLocation: |Route to external location|
|Name | Description |
|-----|------|
|targetPath: |The target path|
|Name | Description |
|-----|------|
|customerRouterName: |Custom router name|


---
##### M:GSoft.Dynamite.Documents.ContentOrganizerHelper.DeleteCustomRule(Microsoft.SharePoint.SPWeb,System.String)

 Delete a custom rule 

|Name | Description |
|-----|------|
|web: |the web|
|Name | Description |
|-----|------|
|ruleName: |The rule name|


---
##### M:GSoft.Dynamite.Documents.ContentOrganizerHelper.DeleteCustomRouter(Microsoft.SharePoint.SPWeb,System.String)

 Delete a custom router 

|Name | Description |
|-----|------|
|web: |The web|
|Name | Description |
|-----|------|
|routerName: |The router name|


---
##### M:GSoft.Dynamite.Documents.ContentOrganizerHelper.CreateCustomRouter(Microsoft.SharePoint.SPWeb,System.String,System.String,System.String)

 Create a custom router for a web content organizer 

|Name | Description |
|-----|------|
|web: |The web|
|Name | Description |
|-----|------|
|routerName: |Router name|
|Name | Description |
|-----|------|
|routerAssemblyName: |Router assembly name|
|Name | Description |
|-----|------|
|routerClassName: |Router class name in the assembly|


---
##### M:GSoft.Dynamite.Documents.ContentOrganizerHelper.GetDropOffLibrary(Microsoft.SharePoint.SPWeb)

 Get the content organizer Drop Off Library for a SPWeb 

|Name | Description |
|-----|------|
|web: |The web|
Returns: The Drop Off Library list



---
##### M:GSoft.Dynamite.Documents.ContentOrganizerHelper.ForceContentOrganizerTimerJobProcessing(Microsoft.SharePoint.SPSite)

 Force content organizer timer job to run 

|Name | Description |
|-----|------|
|site: | The site. |


---
# T:GSoft.Dynamite.ContentTypes.ContentTypeHelper

 Helper class for managing content types. 



---
##### M:GSoft.Dynamite.ContentTypes.ContentTypeHelper.#ctor(GSoft.Dynamite.Globalization.Variations.IVariationHelper,GSoft.Dynamite.Fields.IFieldHelper,GSoft.Dynamite.Globalization.IResourceLocator,GSoft.Dynamite.Logging.ILogger)

 Initializes a new [[|T:GSoft.Dynamite.ContentTypes.ContentTypeHelper]] instance 

|Name | Description |
|-----|------|
|variationHelper: |Variations helper|
|Name | Description |
|-----|------|
|fieldHelper: |Field helper|
|Name | Description |
|-----|------|
|resourceLocator: |The resource locator|
|Name | Description |
|-----|------|
|log: |Logging utility|


---
##### M:GSoft.Dynamite.ContentTypes.ContentTypeHelper.EnsureContentType(Microsoft.SharePoint.SPContentTypeCollection,GSoft.Dynamite.ContentTypes.ContentTypeInfo)

 Ensure the content type based on its content type info. Sets the description and Groups resource, adds the fields and calls update. 

|Name | Description |
|-----|------|
|contentTypeCollection: |The content type collection.|
|Name | Description |
|-----|------|
|contentTypeInfo: |The content type information.|
Returns:  The created and configured content type. 



---
##### M:GSoft.Dynamite.ContentTypes.ContentTypeHelper.EnsureContentType(Microsoft.SharePoint.SPContentTypeCollection,System.Collections.Generic.ICollection{GSoft.Dynamite.ContentTypes.ContentTypeInfo})

 Ensure a list of content type 

|Name | Description |
|-----|------|
|contentTypeCollection: |The content type collection|
|Name | Description |
|-----|------|
|contentTypeInfos: |The content types information|
Returns: The content types list



---
##### M:GSoft.Dynamite.ContentTypes.ContentTypeHelper.DeleteContentTypeIfNotUsed(Microsoft.SharePoint.SPContentType)

 Deletes the content type if it has no SPContentTypeUsages. If it does, the content type will be deleted from the usages that are lists where it has no items. 

|Name | Description |
|-----|------|
|contentType: |The content type.|
[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: For any null parameter.



---
##### M:GSoft.Dynamite.ContentTypes.ContentTypeHelper.ReorderFieldsInContentType(Microsoft.SharePoint.SPContentType,System.Collections.Generic.ICollection{GSoft.Dynamite.Fields.BaseFieldInfo})

 Reorders fields in the content type according to index position. 

|Name | Description |
|-----|------|
|contentType: |Type of the content.|
|Name | Description |
|-----|------|
|orderedFields: |A collection of indexes (0 based) and their corresponding field information.|


---
##### M:GSoft.Dynamite.ContentTypes.ContentTypeHelper.InnerEnsureFieldInContentType(Microsoft.SharePoint.SPContentType,System.Collections.Generic.ICollection{GSoft.Dynamite.Fields.BaseFieldInfo})

 Ensures the SPFields are in the content type. If not, they will be added and the content type updated. 

|Name | Description |
|-----|------|
|contentType: |Type of the content.|
|Name | Description |
|-----|------|
|fieldInfos: |The field information.|
Returns:  IEnumerable of SPFields that where found. 



---
# T:GSoft.Dynamite.Utils.CryptoHelper

 Helper class to encrypt and decrypt data using share secret 



---
##### M:GSoft.Dynamite.Utils.CryptoHelper.EncryptStringAES(System.String,System.String)

 Encrypt the given string using AES. The string can be decrypted using DecryptStringAES(). The sharedSecret parameters must match. 

|Name | Description |
|-----|------|
|plaintext: |The text to encrypt.|
|Name | Description |
|-----|------|
|sharedSecret: |A password used to generate a key for encryption.|
Returns: The Encrypted version of the string



---
##### M:GSoft.Dynamite.Utils.CryptoHelper.DecryptStringAES(System.String,System.String)

 Decrypt the given string. Assumes the string was encrypted using EncryptStringAES(), using an identical sharedSecret. 

|Name | Description |
|-----|------|
|cipherText: |The text to decrypt.|
|Name | Description |
|-----|------|
|sharedSecret: |A password used to generate a key for decryption.|
Returns: The Decrypted version of the cipher



---
# T:GSoft.Dynamite.Utils.CustomActionHelper

 Utilities to manipulate a web's UserCustomActions collection 



---
# T:GSoft.Dynamite.Utils.ICustomActionHelper

 Custom Actions helper 



---
##### M:GSoft.Dynamite.Utils.ICustomActionHelper.GetCustomActionIdForName(Microsoft.SharePoint.SPWeb,System.String)

 Checks if the custom action is contained in the SPUserCustomActionCollection and if so, returns the id in the customActionId parameter 

|Name | Description |
|-----|------|
|web: |The SharePoint web|
|Name | Description |
|-----|------|
|customActionName: |Name property given to the CustomAction element in the definition|
Returns: The custom action Id or an empty string if not found



---
##### M:GSoft.Dynamite.Utils.ICustomActionHelper.DeleteCustomAction(Microsoft.SharePoint.SPWeb,System.String)

 Removes a custom action from a web 

|Name | Description |
|-----|------|
|web: |The SharePoint web|
|Name | Description |
|-----|------|
|actionName: |The ID for the custom action|


---
##### M:GSoft.Dynamite.Utils.CustomActionHelper.GetCustomActionIdForName(Microsoft.SharePoint.SPWeb,System.String)

 Checks if the custom action is contained in the SPUserCustomActionCollection and if so, returns the id in the customActionId parameter 

|Name | Description |
|-----|------|
|web: |The SharePoint web|
|Name | Description |
|-----|------|
|customActionName: |Name property given to the CustomAction element in the definition|
Returns: The custom action Id or an empty string if not found



---
##### M:GSoft.Dynamite.Utils.CustomActionHelper.DeleteCustomAction(Microsoft.SharePoint.SPWeb,System.String)

 Removes a custom action from a web 

|Name | Description |
|-----|------|
|web: |The SharePoint web|
|Name | Description |
|-----|------|
|actionName: |The ID for the custom action|


---
# T:GSoft.Dynamite.Documents.CustomDocumentSetFeatureReceiver

 Used to solve the problem of issues with document types deploying without the usage of the document set welcome page. 



---
##### M:GSoft.Dynamite.Documents.CustomDocumentSetFeatureReceiver.AddEventHandler(Microsoft.SharePoint.SPContentType,System.String,System.Type,Microsoft.SharePoint.SPEventReceiverType,System.Int32,Microsoft.SharePoint.SPEventReceiverSynchronization)

 Adds the event handler to the content type. 

|Name | Description |
|-----|------|
|contentType: |The content type.|
|Name | Description |
|-----|------|
|name: |The name of the event.|
|Name | Description |
|-----|------|
|receiver: |The type reference of the event receiver class.|
|Name | Description |
|-----|------|
|type: |The event receiver type.|
|Name | Description |
|-----|------|
|sequence: |The sequence.|
|Name | Description |
|-----|------|
|sync: |The synchronization type.|


---
##### M:GSoft.Dynamite.Documents.CustomDocumentSetFeatureReceiver.AddEventHandler(Microsoft.SharePoint.SPContentType,System.String,System.String,System.String,Microsoft.SharePoint.SPEventReceiverType,System.Int32,Microsoft.SharePoint.SPEventReceiverSynchronization)

 Adds the event handler to the content type. 

|Name | Description |
|-----|------|
|contentType: |The content type.|
|Name | Description |
|-----|------|
|name: |The name of the event.|
|Name | Description |
|-----|------|
|assembly: |The assembly containing the event receiver.|
|Name | Description |
|-----|------|
|className: |Name of the event receiver class.|
|Name | Description |
|-----|------|
|type: |The event receiver type.|
|Name | Description |
|-----|------|
|sequence: |The sequence.|
|Name | Description |
|-----|------|
|sync: |The synchronization type.|


---
##### M:GSoft.Dynamite.Documents.CustomDocumentSetFeatureReceiver.FeatureActivated(Microsoft.SharePoint.SPFeatureReceiverProperties)

 Occurs on feature activation. 

|Name | Description |
|-----|------|
|properties: | An [[|T:Microsoft.SharePoint.SPFeatureReceiverProperties]] object that represents the properties of the event. |


---
##### M:GSoft.Dynamite.Documents.CustomDocumentSetFeatureReceiver.GetWelcomePageWebPartmanager(Microsoft.SharePoint.SPFile)

 Gets the welcome page web part manager. 

|Name | Description |
|-----|------|
|file: |The file to return a [[|T:Microsoft.SharePoint.WebPartPages.SPLimitedWebPartManager]] instance for.|
Returns: The web part manager of the welcome page.



---
##### M:GSoft.Dynamite.Documents.CustomDocumentSetFeatureReceiver.AddWebPart(Microsoft.SharePoint.WebPartPages.SPLimitedWebPartManager,System.String,System.String,System.Int32)

 Adds the web part to the page from a definition. 

|Name | Description |
|-----|------|
|manager: |The web part manager.|
|Name | Description |
|-----|------|
|definition: |The web part definition.|
|Name | Description |
|-----|------|
|zone: |The web part zone.|
|Name | Description |
|-----|------|
|index: |The zone index.|


---
##### M:GSoft.Dynamite.Documents.CustomDocumentSetFeatureReceiver.ProvisionWebParts(Microsoft.SharePoint.WebPartPages.SPLimitedWebPartManager)

 Provisions the web parts. 

|Name | Description |
|-----|------|
|manager: |The manager.|


---
##### M:GSoft.Dynamite.Documents.CustomDocumentSetFeatureReceiver.ProvisionEventHandler(Microsoft.SharePoint.SPContentType)

 Provisions the event handler. 

|Name | Description |
|-----|------|
|contentType: |The content type.|


---
##### M:GSoft.Dynamite.Documents.CustomDocumentSetFeatureReceiver.GetEventHandler(Microsoft.SharePoint.SPEventReceiverDefinitionCollection,System.String,Microsoft.SharePoint.SPEventReceiverType)

 Gets a specific event handler. 

|Name | Description |
|-----|------|
|sperdcol: |The event receiver definitions.|
|Name | Description |
|-----|------|
|className: |The event receiver class name.|
|Name | Description |
|-----|------|
|type: |The event type.|
Returns: The existing event handler or `null` if the event handler was not found.



---
##### M:GSoft.Dynamite.Documents.CustomDocumentSetFeatureReceiver.GetWelcomePage(Microsoft.SharePoint.SPContentType)

 Gets the document set welcome page for the specified content type. 

|Name | Description |
|-----|------|
|contentType: |The content type.|
Returns: An [[|T:Microsoft.SharePoint.SPFile]] object representing the document set welcome page.



---
##### M:GSoft.Dynamite.Documents.CustomDocumentSetFeatureReceiver.ProvisionWelcomePage(Microsoft.SharePoint.SPContentType)

 Provisions the welcome page. 

|Name | Description |
|-----|------|
|contentType: |The content type.|
Returns: The welcome page.



---
##### M:GSoft.Dynamite.Documents.CustomDocumentSetFeatureReceiver.Deployed(Microsoft.SharePoint.SPContentType)

 Gets a value indicating whether the document sets are fully deployed. 

|Name | Description |
|-----|------|
|contentType: |The content type.|
Returns: `true` if deployed; otherwise, `false`.



---
##### M:GSoft.Dynamite.Documents.CustomDocumentSetFeatureReceiver.EnsureContext(Microsoft.SharePoint.SPFeatureReceiverProperties)

 Sets the [[|P:GSoft.Dynamite.Documents.CustomDocumentSetFeatureReceiver.Web]] and [[|P:GSoft.Dynamite.Documents.CustomDocumentSetFeatureReceiver.Site]] objects using the # properties



---
 object. 

|Name | Description |
|-----|------|
|properties: |Represents the properties of a Feature installation, un-installation, activation or deactivation event.|


---
##### M:GSoft.Dynamite.Documents.CustomDocumentSetFeatureReceiver.ProvisionDocumentSet(Microsoft.SharePoint.SPContentTypeId)

 Provisions the document set. 

|Name | Description |
|-----|------|
|contentTypeId: |The content type id.|


---
##### M:GSoft.Dynamite.Documents.CustomDocumentSetFeatureReceiver.ProvisionDocumentSet(Microsoft.SharePoint.SPContentType)

 Provisions the document set. 

|Name | Description |
|-----|------|
|contentType: |Type of the content.|


---
##### M:GSoft.Dynamite.Documents.CustomDocumentSetFeatureReceiver.SetContextSite(Microsoft.SharePoint.SPSite)

 Sets the [[|P:GSoft.Dynamite.Documents.CustomDocumentSetFeatureReceiver.Web]] and [[|P:GSoft.Dynamite.Documents.CustomDocumentSetFeatureReceiver.Site]] objects. 

|Name | Description |
|-----|------|
|site: |The [[|T:Microsoft.SharePoint.SPSite]] that is the current site collection of the context.|


---
##### M:GSoft.Dynamite.Documents.CustomDocumentSetFeatureReceiver.SetContextWeb(Microsoft.SharePoint.SPWeb)

 Sets the [[|P:GSoft.Dynamite.Documents.CustomDocumentSetFeatureReceiver.Web]] and [[|P:GSoft.Dynamite.Documents.CustomDocumentSetFeatureReceiver.Site]] objects. 

|Name | Description |
|-----|------|
|web: |The [[|T:Microsoft.SharePoint.SPWeb]] that is the current site of the context.|


---
##### P:GSoft.Dynamite.Documents.CustomDocumentSetFeatureReceiver.Scope

 Gets the feature scope of the calling feature. 

The scope.



---
##### P:GSoft.Dynamite.Documents.CustomDocumentSetFeatureReceiver.Site

 Gets the [[|T:Microsoft.SharePoint.SPSite]] that contains the feature. 



---
##### P:GSoft.Dynamite.Documents.CustomDocumentSetFeatureReceiver.Web

 Gets the [[|T:Microsoft.SharePoint.SPWeb]] that contains the feature. 



---
##### P:GSoft.Dynamite.Documents.CustomDocumentSetFeatureReceiver.DocumentSetWelcomePage

 Gets the document set welcome page. 

 The document set welcome page. 



---
##### P:GSoft.Dynamite.Documents.CustomDocumentSetFeatureReceiver.ContentTypeIds

 Gets the content types to provision. 



---
##### P:GSoft.Dynamite.Documents.CustomDocumentSetFeatureReceiver.EnsureWebParts

 Gets or sets a value indicating whether to ensure web parts by removing and adding them on each location. 

`true` to ensure web parts; otherwise, `false`. 



---
##### P:GSoft.Dynamite.Documents.CustomDocumentSetFeatureReceiver.Properties

 Gets the feature receiver properties. 

 The feature receiver properties. 



---
# T:GSoft.Dynamite.Utils.DelegateComparer`1

 A comparer class that uses a delegate. 

# T

The type for the comparer.

---


---
##### M:GSoft.Dynamite.Utils.DelegateComparer`1.#ctor(System.Func{`0,`0,System.Int32})

 Initializes a new instance of the [[|T:GSoft.Dynamite.Utils.DelegateComparer`1]] class. 

|Name | Description |
|-----|------|
|comparerFunction: |The comparer function.|


---
##### M:GSoft.Dynamite.Utils.DelegateComparer`1.Compare(`0,`0)

 Compares two objects and returns a value indicating whether one is less than, equal to, or greater than the other. 

|Name | Description |
|-----|------|
|x: |The first object to compare.|
|Name | Description |
|-----|------|
|y: |The second object to compare.|
Returns:  Value Condition Less than zero # x



---
 is less than # y



---
. Zero # x



---
 equals # y



---
. Greater than zero # x



---
 is greater than # y



---
. 



---
##### M:GSoft.Dynamite.Utils.DelegateComparer`1.Compare(System.Object,System.Object)

 Compares two objects and returns a value indicating whether one is less than, equal to, or greater than the other. 

|Name | Description |
|-----|------|
|x: |The first object to compare.|
|Name | Description |
|-----|------|
|y: |The second object to compare.|
Returns:  A signed integer that indicates the relative values of # x



---
 and # y



---
, as shown in the following table.Value Meaning Less than zero # x



---
 is less than # y



---
. Zero # x



---
 equals # y



---
. Greater than zero # x



---
 is greater than # y



---
. 

[[T:System.ArgumentException|T:System.ArgumentException]]: Neither # x



---
 nor # y



---
 implements the [[|T:System.IComparable]] interface.-or- # x



---
 and # y



---
 are of different types and neither one can handle comparisons with the other. 



---
# T:GSoft.Dynamite.Pages.DialogLayoutsPageBase

 Base page for dialog layout pages. 



---
##### F:GSoft.Dynamite.Pages.DialogLayoutsPageBase.KeyCancelSource

 The key cancel source 



---
##### M:GSoft.Dynamite.Pages.DialogLayoutsPageBase.OnLoad(System.EventArgs)

 Represents that method that handles the [[|E:System.Web.UI.Control.Load]] event of the page. 

|Name | Description |
|-----|------|
|e: |A [[|T:System.EventArgs]] that contains the event data.|
[[T:System.IO.FileNotFoundException|T:System.IO.FileNotFoundException]]: File not found.



---
##### M:GSoft.Dynamite.Pages.DialogLayoutsPageBase.CancelButtonClick(System.Object,System.EventArgs)

 Cancels the button click. 

|Name | Description |
|-----|------|
|sender: |The sender.|
|Name | Description |
|-----|------|
|e: |The [[|T:System.EventArgs]] instance containing the event data.|


---
##### M:GSoft.Dynamite.Pages.DialogLayoutsPageBase.CloseDialog

 Closes the dialog. 



---
##### M:GSoft.Dynamite.Pages.DialogLayoutsPageBase.CloseDialog(System.Int32)

 Closes the dialog. 

|Name | Description |
|-----|------|
|result: |Result code to pass. Available codes are: -1 = invalid; 0 = cancel; 1 = OK|


---
##### M:GSoft.Dynamite.Pages.DialogLayoutsPageBase.CloseDialog(System.Int32,System.String)

 Closes the dialog. 

|Name | Description |
|-----|------|
|result: |The result.|
|Name | Description |
|-----|------|
|returnValue: |The return value.|


---
##### P:GSoft.Dynamite.Pages.DialogLayoutsPageBase.IsReadOnly

 Gets a value indicating whether [is read only]. 

`true` if [is read only]; otherwise, `false`. 



---
##### P:GSoft.Dynamite.Pages.DialogLayoutsPageBase.RedirectionPageUrl

 Gets or sets the redirection page URL. 

 The redirection page URL. 



---
##### P:GSoft.Dynamite.Pages.DialogLayoutsPageBase.IsDialog

 Gets a value indicating whether [is dialog]. 

`true` if [is dialog]; otherwise, `false`. 



---
# T:GSoft.Dynamite.Events.DisabledItemEventsScope

 Scope in which the item events are disabled. 



---
##### M:GSoft.Dynamite.Events.DisabledItemEventsScope.#ctor

 Initializes a new instance of the [[|T:GSoft.Dynamite.Events.DisabledItemEventsScope]] class. 



---
##### M:GSoft.Dynamite.Events.DisabledItemEventsScope.Dispose

 Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources. 



---
##### M:GSoft.Dynamite.Events.DisabledItemEventsScope.Dispose(System.Boolean)

 Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources. 

|Name | Description |
|-----|------|
|cleanUpBothNativeAndManaged: |This parameter is ignored. EventFiringEnabled is always set back to is preceding value.|


---
# T:GSoft.Dynamite.Search.ISearchHelper

 Search service utilities 



---
##### M:GSoft.Dynamite.Search.ISearchHelper.GetDefaultSearchServiceApplication(Microsoft.SharePoint.SPSite)

 Gets the default search service application from a site. 

|Name | Description |
|-----|------|
|site: |The site.|
Returns: The search service application.



---
##### M:GSoft.Dynamite.Search.ISearchHelper.GetSearchServiceApplicationByName(System.String)

 Get the service application by its name 

|Name | Description |
|-----|------|
|appName: |Name of the application.|
Returns:  The search service application. 



---
##### M:GSoft.Dynamite.Search.ISearchHelper.EnsureSiteScope(Microsoft.SharePoint.SPSite,System.String,System.String,System.String)

 Creates a site search scope if it doesn't exist yet 

|Name | Description |
|-----|------|
|site: |The site collection|
|Name | Description |
|-----|------|
|scopeName: |The name of the search scope|
|Name | Description |
|-----|------|
|displayGroupName: |The scope's display group|
|Name | Description |
|-----|------|
|searchPagePath: |The scope's custom search page url (cannot be empty)|
Returns: The search scope



---
##### M:GSoft.Dynamite.Search.ISearchHelper.EnsureSharedScope(Microsoft.SharePoint.SPSite,System.String,System.String,System.String)

 Creates a farm-wide shared search scope 

|Name | Description |
|-----|------|
|site: |The site collection of the context|
|Name | Description |
|-----|------|
|scopeName: |The name of the shared scope to create|
|Name | Description |
|-----|------|
|displayGroupName: |The search scope display group name|
|Name | Description |
|-----|------|
|searchPagePath: |Path to scope-specific search page|
Returns: The newly created scope



---
##### M:GSoft.Dynamite.Search.ISearchHelper.EnsureManagedProperty(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Search.ManagedPropertyInfo)

 Ensure a managed property in the search service application schema 

|Name | Description |
|-----|------|
|site: |The context site|
|Name | Description |
|-----|------|
|managedPropertyInfo: |The managed property info|
Returns: The managed property



---
##### M:GSoft.Dynamite.Search.ISearchHelper.DeleteManagedProperty(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Search.ManagedPropertyInfo)

The delete managed property.

|Name | Description |
|-----|------|
|site: |The site.|
|Name | Description |
|-----|------|
|managedPropertyInfo: |The managed property info.|


---
##### M:GSoft.Dynamite.Search.ISearchHelper.EnsureResultType(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Search.ResultTypeInfo)

The ensure result type.

|Name | Description |
|-----|------|
|site: |The site.|
|Name | Description |
|-----|------|
|resultType: |The result type.|
Returns: The [[|T:Microsoft.Office.Server.Search.Administration.ResultItemType]].



---
##### M:GSoft.Dynamite.Search.ISearchHelper.DeleteResultType(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Search.ResultTypeInfo)

The delete result type.

|Name | Description |
|-----|------|
|site: |The site.|
|Name | Description |
|-----|------|
|resultType: |The result type.|


---
##### M:GSoft.Dynamite.Search.ISearchHelper.GetResultSourceByName(Microsoft.SharePoint.SPSite,System.String,Microsoft.Office.Server.Search.Administration.SearchObjectLevel)

 Gets the result source by name using the default search service application 

|Name | Description |
|-----|------|
|site: |The site collection.|
|Name | Description |
|-----|------|
|resultSourceName: |Name of the result source.|
|Name | Description |
|-----|------|
|scopeOwnerLevel: |The level of the scope's owner.|
Returns:  The corresponding result source. 



---
##### M:GSoft.Dynamite.Search.ISearchHelper.EnsureResultSource(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Search.ResultSourceInfo)

The ensure result source.

|Name | Description |
|-----|------|
|contextSite: |The context site.|
|Name | Description |
|-----|------|
|resultSourceInfo: |The result source info.|
Returns: The [[|T:Microsoft.Office.Server.Search.Administration.Query.Source]].



---
##### M:GSoft.Dynamite.Search.ISearchHelper.DeleteResultSource(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Search.ResultSourceInfo)

The delete result source.

|Name | Description |
|-----|------|
|contextSite: |The context site.|
|Name | Description |
|-----|------|
|resultSourceInfo: |The result source info.|


---
##### M:GSoft.Dynamite.Search.ISearchHelper.DeleteResultSource(Microsoft.SharePoint.SPSite,System.String,Microsoft.Office.Server.Search.Administration.SearchObjectLevel)

 Deletes the result source. 

|Name | Description |
|-----|------|
|contextSite: |Current site collection.|
|Name | Description |
|-----|------|
|resultSourceName: |Name of the result source.|
|Name | Description |
|-----|------|
|level: |The level.|


---
##### M:GSoft.Dynamite.Search.ISearchHelper.CreateCustomPropertyRule(GSoft.Dynamite.Search.ResultTypeRuleInfo)

 Creates a custom property rule 

|Name | Description |
|-----|------|
|resultTypeRule: |The result type rule metadata|
Returns: The created property rule



---
##### M:GSoft.Dynamite.Search.ISearchHelper.AddFacetedRefinersForTerm(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Search.FacetedNavigationInfo)

 Add faceted navigation refiners for a taxonomy term and its reuses 

|Name | Description |
|-----|------|
|site: |The site|
|Name | Description |
|-----|------|
|navigationInfo: |The faceted navigation configuration object|


---
##### M:GSoft.Dynamite.Search.ISearchHelper.RemoveFacetedRefinersForTerm(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Taxonomy.TermInfo)

 Deletes all refiners for the specified term and its reuses regardless previous configuration 

|Name | Description |
|-----|------|
|site: |The site|
|Name | Description |
|-----|------|
|term: |The term info object|


---
# T:GSoft.Dynamite.Branding.ExtraMasterPageBodyCssClasses

 Used to add CSS classes to the body of the document 



---
# T:GSoft.Dynamite.Branding.IExtraMasterPageBodyCssClasses

 Used to add CSS classes to the body of the document 



---
##### P:GSoft.Dynamite.Branding.IExtraMasterPageBodyCssClasses.AllExtraCssClasses

 Detects the user's culture, browser agent and current group/permissions and returns a string with their abbreviation 

Returns: Returns a combination of useful classes to do browser sniffing and other context-dependent rendering in our CSS.



---
##### P:GSoft.Dynamite.Branding.IExtraMasterPageBodyCssClasses.CultureDetection

 Detects the current UI culture 



---
##### P:GSoft.Dynamite.Branding.IExtraMasterPageBodyCssClasses.BrowserDetection

 Browser sniffing 



---
##### P:GSoft.Dynamite.Branding.IExtraMasterPageBodyCssClasses.PageModeDetection

 Edit-mode detection 



---
##### P:GSoft.Dynamite.Branding.IExtraMasterPageBodyCssClasses.PermissionsDetection

 Access/permissions detection 



---
##### M:GSoft.Dynamite.Branding.ExtraMasterPageBodyCssClasses.#ctor(GSoft.Dynamite.Security.ISecurityHelper)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Branding.ExtraMasterPageBodyCssClasses]] class. 

|Name | Description |
|-----|------|
|securityHelper: |The security helper.|


---
##### P:GSoft.Dynamite.Branding.ExtraMasterPageBodyCssClasses.AllExtraCssClasses

 Detects the user's culture, browser agent and current group/permissions and returns a string with their abbreviation 

Returns: Returns a combination of useful classes to do browser sniffing and other context-dependent rendering in our CSS.



---
##### P:GSoft.Dynamite.Branding.ExtraMasterPageBodyCssClasses.CultureDetection

 Gets the culture detection. 

 The culture detection. 



---
##### P:GSoft.Dynamite.Branding.ExtraMasterPageBodyCssClasses.BrowserDetection

 Gets the browser detection. 

 The browser detection. 



---
##### P:GSoft.Dynamite.Branding.ExtraMasterPageBodyCssClasses.PageModeDetection

 Gets the page mode detection. 

 The page mode detection. 



---
##### P:GSoft.Dynamite.Branding.ExtraMasterPageBodyCssClasses.PermissionsDetection

 Gets the permissions detection. 

 The permissions detection. 



---
# T:GSoft.Dynamite.Fields.FieldHelper

 Helper class for managing SP Fields. 



---
##### M:GSoft.Dynamite.Fields.FieldHelper.#ctor(GSoft.Dynamite.Taxonomy.ITaxonomyHelper,GSoft.Dynamite.Fields.IFieldSchemaHelper,GSoft.Dynamite.ValueTypes.Writers.IFieldValueWriter,GSoft.Dynamite.Logging.ILogger)

 Default constructor with dependency injection 

|Name | Description |
|-----|------|
|taxonomyHelper: |The taxonomy helper|
|Name | Description |
|-----|------|
|fieldSchemaHelper: |Field schema builder|
|Name | Description |
|-----|------|
|fieldValueWriter: |Field value wirter|
|Name | Description |
|-----|------|
|log: |Logging utility|


---
##### M:GSoft.Dynamite.Fields.FieldHelper.EnsureField(Microsoft.SharePoint.SPFieldCollection,GSoft.Dynamite.Fields.BaseFieldInfo)

 Ensure a field 

|Name | Description |
|-----|------|
|fieldCollection: |The field collection|
|Name | Description |
|-----|------|
|fieldInfo: |The field info configuration|
Returns: The internal name of the field



---
##### M:GSoft.Dynamite.Fields.FieldHelper.EnsureField(Microsoft.SharePoint.SPFieldCollection,System.Collections.Generic.ICollection{GSoft.Dynamite.Fields.BaseFieldInfo})

 Ensure a collection of fields 

|Name | Description |
|-----|------|
|fieldCollection: |The field collection|
|Name | Description |
|-----|------|
|fieldInfos: |The field info configuration|
Returns: The internal names of the field



---
# T:GSoft.Dynamite.Utils.GacAssemblyLocator

 The Gac assembly locator. 



---
##### M:GSoft.Dynamite.Utils.GacAssemblyLocator.GetAssemblies(System.Collections.Generic.IList{System.String},System.Func{System.String,System.Boolean})

 Returns assemblies found in the c:\windows\assembly directory 



> This method will match Assemblies from any version 

|Name | Description |
|-----|------|
|gacFolders: | The gac Folders. |
|Name | Description |
|-----|------|
|assemblyNameCondition: | A function to filter assembly names with (as string comparison) |
Returns:  The [[|!:IList]]. 



---
##### M:GSoft.Dynamite.Utils.GacAssemblyLocator.GetAssemblies(System.Collections.Generic.IList{System.String},System.Func{System.String,System.Boolean},System.Func{System.String,System.Boolean})

 Returns assemblies found in the c:\windows\assembly directory 

|Name | Description |
|-----|------|
|gacFolders: | The gac Folders. |
|Name | Description |
|-----|------|
|assemblyNameCondition: | A function to filter assembly names with (as string comparison) |
|Name | Description |
|-----|------|
|assemblyVersionCondition: | A function to filter assembly version with (as string comparison) |
Returns:  The [[|!:IList]]. 



---
# T:GSoft.Dynamite.Globalization.IResourceLocator

 Abstraction for localization service 



---
##### M:GSoft.Dynamite.Globalization.IResourceLocator.Find(System.String)

 Retrieves the resource object specified by the key 

|Name | Description |
|-----|------|
|resourceKey: |The resource key|
Returns: The resource in the current UI language



---
##### M:GSoft.Dynamite.Globalization.IResourceLocator.Find(System.String,System.Int32)

 Retrieves the resource object specified by the key and language 

|Name | Description |
|-----|------|
|resourceKey: |The resource key|
|Name | Description |
|-----|------|
|lcid: |The LCID of the desired culture|
Returns: The resource in the specified language



---
##### M:GSoft.Dynamite.Globalization.IResourceLocator.Find(System.String,System.String)

 Retrieves the resource object specified by the key and language 

|Name | Description |
|-----|------|
|resourceFileName: |The name of to the resource file where the resource is located|
|Name | Description |
|-----|------|
|resourceKey: |The resource key|
Returns: The resource in the specified language



---
##### M:GSoft.Dynamite.Globalization.IResourceLocator.Find(System.String,System.String,System.Int32)

 Retrieves the resource object specified by the key and language 

|Name | Description |
|-----|------|
|resourceFileName: |The name of to the resource file where the resource is located|
|Name | Description |
|-----|------|
|resourceKey: |The resource key|
|Name | Description |
|-----|------|
|lcid: |The LCID of the desired culture|
Returns: The resource in the specified language



---
##### M:GSoft.Dynamite.Globalization.IResourceLocator.Find(System.String,System.String,System.Globalization.CultureInfo)

 Retrieves the resource object specified by the key and culture 

|Name | Description |
|-----|------|
|resourceFileName: |The name of to the resource file where the resource is located|
|Name | Description |
|-----|------|
|resourceKey: |The resource key|
|Name | Description |
|-----|------|
|culture: |The desired culture|
Returns: The resource in the specified language



---
##### M:GSoft.Dynamite.Globalization.IResourceLocator.GetResourceString(System.String,System.String)

 Get the resource string with dollar format 

|Name | Description |
|-----|------|
|resourceFileName: |The resource file name|
|Name | Description |
|-----|------|
|resourceKey: |The resource key|
Returns: The resource string for the key and filename



---
##### M:GSoft.Dynamite.Globalization.IResourceLocator.GetResourceString(System.String)

 Get the resource string with dollar format 

|Name | Description |
|-----|------|
|resourceKey: |The resource key|
Returns: The resource string for the key and filename



---
# T:GSoft.Dynamite.Lists.ListHelper

 Helper class to manage lists. 



---
##### M:GSoft.Dynamite.Lists.ListHelper.#ctor(GSoft.Dynamite.ContentTypes.IContentTypeHelper,GSoft.Dynamite.Fields.IFieldHelper,GSoft.Dynamite.Globalization.IResourceLocator,GSoft.Dynamite.Logging.ILogger,GSoft.Dynamite.Lists.IListLocator,GSoft.Dynamite.Configuration.IPropertyBagHelper)

Creates a list helper

|Name | Description |
|-----|------|
|contentTypeBuilder: |The content Type Builder.|
|Name | Description |
|-----|------|
|fieldHelper: |Field creator utility|
|Name | Description |
|-----|------|
|resourceLocator: |The resource locator|
|Name | Description |
|-----|------|
|logger: |The logger|
|Name | Description |
|-----|------|
|listLocator: |List locator|
|Name | Description |
|-----|------|
|propertyBagHelper: |Property bag helper|


---
##### M:GSoft.Dynamite.Lists.ListHelper.GetListTemplate(Microsoft.SharePoint.SPWeb,System.String)

 Finds the list template corresponding to the specified name 

[[T:System.ArgumentOutOfRangeException|T:System.ArgumentOutOfRangeException]]: If the template does not exist

|Name | Description |
|-----|------|
|web: |The current web|
|Name | Description |
|-----|------|
|templateName: |The list template name|
Returns: The list template



---
##### M:GSoft.Dynamite.Lists.ListHelper.EnsureList(Microsoft.SharePoint.SPWeb,GSoft.Dynamite.Lists.ListInfo)

 Creates the list or returns the existing one. 



>The list name and description will not be translated

[[T:Microsoft.SharePoint.SPException|T:Microsoft.SharePoint.SPException]]: If the list already exists but doesn't have the specified list template.

|Name | Description |
|-----|------|
|web: |The current web|
|Name | Description |
|-----|------|
|listInfo: |The list to create|
Returns: The new list or the existing list



---
##### M:GSoft.Dynamite.Lists.ListHelper.EnsureList(Microsoft.SharePoint.SPWeb,System.Collections.Generic.ICollection{GSoft.Dynamite.Lists.ListInfo})

 Ensure a list of lists in the web 

|Name | Description |
|-----|------|
|web: |The web|
|Name | Description |
|-----|------|
|listInfos: |The list information|
Returns: List of lists



---
##### M:GSoft.Dynamite.Lists.ListHelper.SetRatings(Microsoft.SharePoint.SPList,System.String,System.Boolean)

 Enable or disable ratings on a SPList. This method does not call SPList.Update(). Your code should handle this. 

|Name | Description |
|-----|------|
|list: |The list.|
|Name | Description |
|-----|------|
|ratingType: |The rating type. Can be "Likes" or "Ratings" |
|Name | Description |
|-----|------|
|ratingStatus: |True to enable. False to disable.|


---
##### M:GSoft.Dynamite.Lists.ListHelper.AddtoQuickLaunch(Microsoft.SharePoint.SPList)

 Add the list to the quick launch bar 

|Name | Description |
|-----|------|
|list: |The list|


---
##### M:GSoft.Dynamite.Lists.ListHelper.SetWriteSecurity(Microsoft.SharePoint.SPList,GSoft.Dynamite.Lists.WriteSecurityOptions)

 Set WriteSecurity on a SPList. This method does not call SPList.Update(). Your code should handle this. 

|Name | Description |
|-----|------|
|list: |The list.|
|Name | Description |
|-----|------|
|writeSecurityOptions: |The Write Security option|


---
##### M:GSoft.Dynamite.Lists.ListHelper.RemoveItemContentType(Microsoft.SharePoint.SPList)

 Method to remove the Item Content Type from the List 

|Name | Description |
|-----|------|
|list: |The current List|


---
##### M:GSoft.Dynamite.Lists.ListHelper.SetMetadataNavigation(Microsoft.SharePoint.SPWeb,GSoft.Dynamite.Lists.MetadataNavigationSettingsInfo)

 Set the metadata navigation settings for the current list 

|Name | Description |
|-----|------|
|web: |The web that store the list|
|Name | Description |
|-----|------|
|settings: |The metadata settings|


---
##### M:GSoft.Dynamite.Lists.ListHelper.AddFieldsToDefaultView(Microsoft.SharePoint.SPList,System.Collections.Generic.ICollection{GSoft.Dynamite.Fields.BaseFieldInfo})

 Add fields in the default view of the list 

|Name | Description |
|-----|------|
|list: |the current list|
|Name | Description |
|-----|------|
|fields: |the collection of fields|


---
##### M:GSoft.Dynamite.Lists.ListHelper.AddFieldsToDefaultView(Microsoft.SharePoint.SPList,System.Collections.Generic.ICollection{GSoft.Dynamite.Fields.BaseFieldInfo},System.Boolean)

 Add fields in the default view of the list 

|Name | Description |
|-----|------|
|list: |the current list|
|Name | Description |
|-----|------|
|fields: |the collection of fields|
|Name | Description |
|-----|------|
|removeExistingViewFields: |if set to `true` [remove existing view fields].|


---
##### M:GSoft.Dynamite.Lists.ListHelper.EnsureFieldInView(Microsoft.SharePoint.SPViewFieldCollection,System.String)

 Ensure the field in the view 

|Name | Description |
|-----|------|
|fieldCollection: |the collection of fields|
|Name | Description |
|-----|------|
|fieldInternalName: |the current field internal name|


---
##### M:GSoft.Dynamite.Lists.ListHelper.CreateList(Microsoft.SharePoint.SPWeb,GSoft.Dynamite.Lists.ListInfo)

 Actually creates a list in SharePoint. For internal use in this class only. 

|Name | Description |
|-----|------|
|web: |The current web|
|Name | Description |
|-----|------|
|listInfo: |The list information contains all the necessary data to create the list|
Returns: The created List



---
##### M:GSoft.Dynamite.Lists.ListHelper.SetPropertyBagKeyForListId(Microsoft.SharePoint.SPWeb,System.String,System.String)

 Creates or overwrites a pair in the property bag with the new created list ID 

|Name | Description |
|-----|------|
|web: |The current web|
|Name | Description |
|-----|------|
|key: |The property key|
|Name | Description |
|-----|------|
|id: |The list GUID|


---
# T:GSoft.Dynamite.Lists.ListSecurityHelper

 Utility to change lists' permissions 



---
##### M:GSoft.Dynamite.Lists.ListSecurityHelper.SetListToReadOnlyExceptAdmin(Microsoft.SharePoint.SPSecurableObject)

 Method to remove the collaboration rights to all members excepts administrator 

|Name | Description |
|-----|------|
|list: |The list to affect the change|


---
##### M:GSoft.Dynamite.Lists.ListSecurityHelper.SetListHiddenExceptAdmin(Microsoft.SharePoint.SPSecurableObject)

 Method to remove the collaboration rights to all members excepts administrator 

|Name | Description |
|-----|------|
|list: |The list to affect the change|


---
# T:GSoft.Dynamite.Branding.MasterPageHelper

 Provides utility methods for creating a setup for a custom master page within SharePoint. 



---
##### M:GSoft.Dynamite.Branding.MasterPageHelper.#ctor(GSoft.Dynamite.Logging.ILogger)

 Constructor for dependencies injection 

|Name | Description |
|-----|------|
|logger: |The Logger|


---
##### M:GSoft.Dynamite.Branding.MasterPageHelper.ApplyMasterPage(Microsoft.SharePoint.SPWeb,System.String,System.String)

 Applies the master page url on a web. 

|Name | Description |
|-----|------|
|currentWeb: |The web to update.|
|Name | Description |
|-----|------|
|systemMasterPageWebRelativeUrl: |Web relative Url to the default master page|
|Name | Description |
|-----|------|
|publishingMasterPageWebRelativeUrl: |Web relative Url to the custom master page|


---
##### M:GSoft.Dynamite.Branding.MasterPageHelper.ApplyMasterPage(Microsoft.SharePoint.SPWeb,System.Uri,System.Uri)

 Applies the master page url on a web. 

|Name | Description |
|-----|------|
|currentWeb: |The web to update.|
|Name | Description |
|-----|------|
|systemMasterPageWebRelativeUrl: |Web relative Url to the default master page|
|Name | Description |
|-----|------|
|publishingMasterPageWebRelativeUrl: |Web relative Url to the custom master page|


---
##### M:GSoft.Dynamite.Branding.MasterPageHelper.ApplyMasterPage(Microsoft.SharePoint.SPSite,System.String,System.String)

 Applies the master page url on a web. 

|Name | Description |
|-----|------|
|site: |The web to update.|
|Name | Description |
|-----|------|
|systemMasterPageWebRelativeUrl: |Path to the default master page|
|Name | Description |
|-----|------|
|publishingMasterPageWebRelativeUrl: |Path to the custom master page|


---
##### M:GSoft.Dynamite.Branding.MasterPageHelper.ApplyMasterPage(Microsoft.SharePoint.SPSite,System.Uri,System.Uri)

 Applies the master page url on a web. 

|Name | Description |
|-----|------|
|site: |The web to update.|
|Name | Description |
|-----|------|
|systemMasterPageWebRelativeUrl: |Path to the default master page|
|Name | Description |
|-----|------|
|publishingMasterPageWebRelativeUrl: |Path to the custom master page|


---
##### M:GSoft.Dynamite.Branding.MasterPageHelper.ApplyRootMasterPage(Microsoft.SharePoint.SPSite,System.String,System.String)

 Applies the master page url on all the web of a site. 

|Name | Description |
|-----|------|
|site: |The web to update.|
|Name | Description |
|-----|------|
|systemMasterPageFileName: |System MasterPage filename|
|Name | Description |
|-----|------|
|publishingMasterPageFileName: |Publishing MasterPage filename|


---
##### M:GSoft.Dynamite.Branding.MasterPageHelper.RevertToSeattle(Microsoft.SharePoint.SPWeb)

 Reverts the master page url of a web to Seattle. 

|Name | Description |
|-----|------|
|web: |The web to update.|


---
##### M:GSoft.Dynamite.Branding.MasterPageHelper.RevertToSeattle(Microsoft.SharePoint.SPSite)

 Reverts the master page url of all the web in a site to Seattle. 

|Name | Description |
|-----|------|
|site: |The site containing all the web to update.|


---
##### M:GSoft.Dynamite.Branding.MasterPageHelper.GenerateMasterPage(Microsoft.SharePoint.SPSite,System.String)

 Generates the master page file corresponding to the HTML file. 

|Name | Description |
|-----|------|
|site: |The site.|
|Name | Description |
|-----|------|
|htmlFileName: |The filename of the HTML file. This file is supposed to be on the MasterPage gallery root.|


---
##### M:GSoft.Dynamite.Branding.MasterPageHelper.GetSiteRelativeMasterPageUrl(Microsoft.SharePoint.SPSite,System.String)

 Method to get the MasterPage SPFile from a fileName and the SPSite RootFolder.Files is a SPFileCollection and the indexer [] throws an ArgumentException if the fileName is not found. We can't use web.GetFile() for a catalog file. Log the error and return null. 

|Name | Description |
|-----|------|
|site: |The current Site Collection where the MasterPage Gallery lives|
|Name | Description |
|-----|------|
|fileName: |The filename of the MasterPage we are looking for. With the extension. Ex: seattle.master|
Returns: A SPFile if found, null if not found.



---
# T:GSoft.Dynamite.Globalization.MuiHelper

 A helper class for dealing with the Multilanguage UI. 



---
##### M:GSoft.Dynamite.Globalization.MuiHelper.EnsureLanguageSupport(Microsoft.SharePoint.SPWeb,System.Globalization.CultureInfo)

 Ensures the language support for the specified language. 

|Name | Description |
|-----|------|
|web: |The web|
|Name | Description |
|-----|------|
|language: |The UI language you wish to ensure support for (language pack must be installed)|


---
# T:GSoft.Dynamite.Globalization.ResourceLocator

 Locates resource objects from either AppGlobalResources or from 14/Resources 



---
##### M:GSoft.Dynamite.Globalization.ResourceLocator.#ctor(System.Collections.Generic.IEnumerable{GSoft.Dynamite.Globalization.IResourceLocatorConfig})

 Creates a new resource locator which will default to the provided resource file name. 

|Name | Description |
|-----|------|
|resourceFileConfigs: |All registered implementations for IResourceLocatorConfig|


---
##### M:GSoft.Dynamite.Globalization.ResourceLocator.Find(System.String)

 Retrieves the resource object specified by the key 

|Name | Description |
|-----|------|
|resourceKey: |The resource key|
Returns: The resource in the current UI language



---
##### M:GSoft.Dynamite.Globalization.ResourceLocator.Find(System.String,System.Int32)

 Retrieves the resource object specified by the key and language 

|Name | Description |
|-----|------|
|resourceKey: |The resource key|
|Name | Description |
|-----|------|
|lcid: |The LCID of the desired culture|
Returns: The resource in the specified language



---
##### M:GSoft.Dynamite.Globalization.ResourceLocator.Find(System.String,System.String)

 Retrieves the resource object specified by the key and language 

|Name | Description |
|-----|------|
|resourceFileName: |The name of to the resource file where the resource is located|
|Name | Description |
|-----|------|
|resourceKey: |The resource key|
Returns: The resource in the specified language



---
##### M:GSoft.Dynamite.Globalization.ResourceLocator.Find(System.String,System.String,System.Int32)

 Retrieves the resource object specified by the key and language 

|Name | Description |
|-----|------|
|resourceFileName: |The name of to the resource file where the resource is located|
|Name | Description |
|-----|------|
|resourceKey: |The resource key|
|Name | Description |
|-----|------|
|lcid: |The LCID of the desired culture|
Returns: The resource in the specified language



---
##### M:GSoft.Dynamite.Globalization.ResourceLocator.Find(System.String,System.String,System.Globalization.CultureInfo)

 Retrieves the resource object specified by the key and culture 

|Name | Description |
|-----|------|
|resourceFileName: |The name of to the resource file where the resource is located|
|Name | Description |
|-----|------|
|resourceKey: |The resource key|
|Name | Description |
|-----|------|
|culture: |The desired culture|
Returns: The resource in the specified language



---
##### M:GSoft.Dynamite.Globalization.ResourceLocator.GetResourceString(System.String,System.String)

 Get the resource string with dollar format 

|Name | Description |
|-----|------|
|resourceFileName: |The resource file name|
|Name | Description |
|-----|------|
|resourceKey: |The resource key|
Returns: The resource string for the key and filename



---
##### M:GSoft.Dynamite.Globalization.ResourceLocator.GetResourceString(System.String)

 Get the resource string with dollar format 

|Name | Description |
|-----|------|
|resourceKey: |The resource key|
Returns: The resource string for the key and filename



---
# T:GSoft.Dynamite.Utils.NamedReaderWriterLocker`1

 The named reader writer locker. 

# T

T is the Key type

---


---
##### M:GSoft.Dynamite.Utils.NamedReaderWriterLocker`1.GetLock(`0)

 The get lock. 

|Name | Description |
|-----|------|
|key: |The key.|
Returns:  The [[|T:System.Threading.ReaderWriterLockSlim]]. 



---
##### M:GSoft.Dynamite.Utils.NamedReaderWriterLocker`1.RunWithReadLock``1(`0,System.Func{``0})

 The run with read lock. 

|Name | Description |
|-----|------|
|key: |The key.|
|Name | Description |
|-----|------|
|body: |The body.|
# TResult

The result to lock

---
Returns:  The [[|!:TResult]]. 



---
##### M:GSoft.Dynamite.Utils.NamedReaderWriterLocker`1.RunWithReadLock(`0,System.Action)

 The run with read lock. 

|Name | Description |
|-----|------|
|key: | The key. |
|Name | Description |
|-----|------|
|body: | The body. |


---
##### M:GSoft.Dynamite.Utils.NamedReaderWriterLocker`1.RunWithWriteLock``1(`0,System.Func{``0})

 The run with write lock. 

|Name | Description |
|-----|------|
|key: |The key.|
|Name | Description |
|-----|------|
|body: |The body.|
# TResult

The type to lock

---
Returns:  The [[|!:TResult]]. 



---
##### M:GSoft.Dynamite.Utils.NamedReaderWriterLocker`1.RunWithUpgradeableReadLock``1(`0,System.Func{``0})

 Runs the with upgradeable read lock. 

# TResult

The type of the result.

---
|Name | Description |
|-----|------|
|key: |The key.|
|Name | Description |
|-----|------|
|body: |The body.|
Returns: The result of the lock



---
##### M:GSoft.Dynamite.Utils.NamedReaderWriterLocker`1.RunWithWriteLock(`0,System.Action)

 The run with write lock. 

|Name | Description |
|-----|------|
|key: |The key.|
|Name | Description |
|-----|------|
|body: |The body.|


---
##### M:GSoft.Dynamite.Utils.NamedReaderWriterLocker`1.RemoveLock(`0)

 The remove lock. 

|Name | Description |
|-----|------|
|key: |The key.|


---
# T:GSoft.Dynamite.Search.SearchHelper

 Search service utilities 



---
##### M:GSoft.Dynamite.Search.SearchHelper.#ctor(GSoft.Dynamite.Logging.ILogger,GSoft.Dynamite.Taxonomy.ITaxonomyService)

 Default constructor 

|Name | Description |
|-----|------|
|logger: |The logger|
|Name | Description |
|-----|------|
|taxonomyService: |The taxonomy service instance|


---
##### M:GSoft.Dynamite.Search.SearchHelper.GetDefaultSearchServiceApplication(Microsoft.SharePoint.SPSite)

 Gets the default search service application from a site. 

|Name | Description |
|-----|------|
|site: |The site.|
Returns: The search service application.



---
##### M:GSoft.Dynamite.Search.SearchHelper.GetSearchServiceApplicationByName(System.String)

 Get the service application by its name 

|Name | Description |
|-----|------|
|appName: |Name of the application.|
Returns:  The search service application. 



---
##### M:GSoft.Dynamite.Search.SearchHelper.EnsureSiteScope(Microsoft.SharePoint.SPSite,System.String,System.String,System.String)

 Creates a site search scope if it doesn't exist yet 

|Name | Description |
|-----|------|
|site: |The site collection|
|Name | Description |
|-----|------|
|scopeName: |The name of the search scope|
|Name | Description |
|-----|------|
|displayGroupName: |The scope\"s display group|
|Name | Description |
|-----|------|
|searchPagePath: |The scope\"s custom search page url (cannot be empty)|
Returns: The search scope



---
##### M:GSoft.Dynamite.Search.SearchHelper.EnsureSharedScope(Microsoft.SharePoint.SPSite,System.String,System.String,System.String)

 Creates a farm-wide shared search scope 

|Name | Description |
|-----|------|
|site: |The site collection of the context|
|Name | Description |
|-----|------|
|scopeName: |The name of the shared scope to create|
|Name | Description |
|-----|------|
|displayGroupName: |The search scope display group name|
|Name | Description |
|-----|------|
|searchPagePath: |Path to scope-specific search page|
Returns: The newly created scope



---
##### M:GSoft.Dynamite.Search.SearchHelper.EnsureManagedProperty(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Search.ManagedPropertyInfo)

 Ensure a managed property in the search service application schema 

|Name | Description |
|-----|------|
|site: |The context site|
|Name | Description |
|-----|------|
|managedPropertyInfo: |The managed property info|
Returns: The managed property



---
##### M:GSoft.Dynamite.Search.SearchHelper.DeleteManagedProperty(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Search.ManagedPropertyInfo)

 Delete a managed property from the search schema 

|Name | Description |
|-----|------|
|site: |The context site|
|Name | Description |
|-----|------|
|managedPropertyInfo: |The managed property info|


---
##### M:GSoft.Dynamite.Search.SearchHelper.GetResultSourceByName(Microsoft.SharePoint.SPSite,System.String,Microsoft.Office.Server.Search.Administration.SearchObjectLevel)

 Gets the result source by name using the default search service application 

|Name | Description |
|-----|------|
|site: |The site collection.|
|Name | Description |
|-----|------|
|resultSourceName: |Name of the result source.|
|Name | Description |
|-----|------|
|scopeOwnerLevel: |The level of the scope's owner.|
Returns:  The corresponding result source. 



---
##### M:GSoft.Dynamite.Search.SearchHelper.EnsureResultSource(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Search.ResultSourceInfo)

 Ensure a result source 

|Name | Description |
|-----|------|
|contextSite: |The context SPSite object|
|Name | Description |
|-----|------|
|resultSourceInfo: |The result source configuration object|
Returns: The name of the result source



---
##### M:GSoft.Dynamite.Search.SearchHelper.DeleteResultSource(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Search.ResultSourceInfo)

 Delete a result source 

|Name | Description |
|-----|------|
|contextSite: |The context site collection|
|Name | Description |
|-----|------|
|resultSourceInfo: |The result source info object|


---
##### M:GSoft.Dynamite.Search.SearchHelper.DeleteResultSource(Microsoft.SharePoint.SPSite,System.String,Microsoft.Office.Server.Search.Administration.SearchObjectLevel)

 Deletes the result source. 

|Name | Description |
|-----|------|
|contextSite: |Current site collection|
|Name | Description |
|-----|------|
|resultSourceName: |Name of the result source.|
|Name | Description |
|-----|------|
|level: |The level.|


---
##### M:GSoft.Dynamite.Search.SearchHelper.EnsureResultType(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Search.ResultTypeInfo)

 Ensure a Result Type in a site collection 

|Name | Description |
|-----|------|
|site: |The site collection|
|Name | Description |
|-----|------|
|resultType: |The result type info object|
Returns: The result type item



---
##### M:GSoft.Dynamite.Search.SearchHelper.DeleteResultType(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Search.ResultTypeInfo)

 Delete a result type in the site collection 

|Name | Description |
|-----|------|
|site: |The site|
|Name | Description |
|-----|------|
|resultType: |The result type object|


---
##### M:GSoft.Dynamite.Search.SearchHelper.CreateCustomPropertyRule(GSoft.Dynamite.Search.ResultTypeRuleInfo)

 Create a custom result type rule 

|Name | Description |
|-----|------|
|resultTypeRule: |The result type rule info object|
Returns: The property rule



---
##### M:GSoft.Dynamite.Search.SearchHelper.AddFacetedRefinersForTerm(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Search.FacetedNavigationInfo)

 Add faceted navigation refiners for a taxonomy term and its reuses 

|Name | Description |
|-----|------|
|site: |The site|
|Name | Description |
|-----|------|
|navigationInfo: |The faceted navigation configuration object|


---
##### M:GSoft.Dynamite.Search.SearchHelper.RemoveFacetedRefinersForTerm(Microsoft.SharePoint.SPSite,GSoft.Dynamite.Taxonomy.TermInfo)

 Deletes all refiners for the specified term and its reuses regardless previous configuration 

|Name | Description |
|-----|------|
|site: |The site|
|Name | Description |
|-----|------|
|term: |The term info object|


---
##### M:GSoft.Dynamite.Search.SearchHelper.InnerEnsureResultSource(Microsoft.Office.Server.Search.Administration.SearchServiceApplication,System.String,Microsoft.Office.Server.Search.Administration.SearchObjectLevel,System.String,Microsoft.SharePoint.SPWeb,System.String,Microsoft.Office.Server.Search.Query.Rules.QueryTransformProperties,System.Boolean,System.Boolean)

 Ensure a search result source 

|Name | Description |
|-----|------|
|ssa: |The search service application.|
|Name | Description |
|-----|------|
|resultSourceName: |The result source name|
|Name | Description |
|-----|------|
|level: |The search object level.|
|Name | Description |
|-----|------|
|searchProvider: |The search provider for the result source.|
|Name | Description |
|-----|------|
|contextWeb: |The SPWeb to retrieve the search context.|
|Name | Description |
|-----|------|
|query: |The search query in KQL format.|
|Name | Description |
|-----|------|
|properties: |Query properties.|
|Name | Description |
|-----|------|
|overwrite: |if set to `true` [overwrite].|
|Name | Description |
|-----|------|
|isDefaultResultSourceForOwner: |Whether this result source will be flagged as the default for the current search owner|
Returns:  The result source. 



---
##### M:GSoft.Dynamite.Search.SearchHelper.GetCrawledPropertyByName(Microsoft.SharePoint.SPSite,System.String)

 Get a crawled property by name 

|Name | Description |
|-----|------|
|site: |The context site|
|Name | Description |
|-----|------|
|crawledPropertyName: |The crawl property name|
Returns: All crawled properties that match the name



---
# T:GSoft.Dynamite.Security.SecurityHelper

 Helper class for managing Role-based security. 



---
##### M:GSoft.Dynamite.Security.SecurityHelper.AddRole(Microsoft.SharePoint.SPListItem,Microsoft.SharePoint.SPPrincipal,Microsoft.SharePoint.SPRoleType)

 Adds the role. 

|Name | Description |
|-----|------|
|listItem: |The list item.|
|Name | Description |
|-----|------|
|principal: |The principal.|
|Name | Description |
|-----|------|
|roleType: |Type of the role.|


---
##### M:GSoft.Dynamite.Security.SecurityHelper.AddRole(Microsoft.SharePoint.SPList,Microsoft.SharePoint.SPPrincipal,Microsoft.SharePoint.SPRoleType)

 Adds the role. 

|Name | Description |
|-----|------|
|list: |The list to add the role to.|
|Name | Description |
|-----|------|
|principal: |The principal.|
|Name | Description |
|-----|------|
|roleType: |Type of the role.|


---
##### M:GSoft.Dynamite.Security.SecurityHelper.AddRole(Microsoft.SharePoint.SPWeb,Microsoft.SharePoint.SPPrincipal,Microsoft.SharePoint.SPRoleType)

 Adds the role. 

|Name | Description |
|-----|------|
|web: |The web to add the role to.|
|Name | Description |
|-----|------|
|principal: |The principal.|
|Name | Description |
|-----|------|
|roleType: |Type of the role.|


---
##### M:GSoft.Dynamite.Security.SecurityHelper.AddRole(Microsoft.SharePoint.SPListItem,Microsoft.SharePoint.SPPrincipal,System.String)

 Adds the role. 

|Name | Description |
|-----|------|
|listItem: |The list item.|
|Name | Description |
|-----|------|
|principal: |The principal.|
|Name | Description |
|-----|------|
|roleDefinitionName: |Name of the role.|


---
##### M:GSoft.Dynamite.Security.SecurityHelper.AddRole(Microsoft.SharePoint.SPList,Microsoft.SharePoint.SPPrincipal,System.String)

 Adds the role. 

|Name | Description |
|-----|------|
|list: |The list to add the role to.|
|Name | Description |
|-----|------|
|principal: |The principal.|
|Name | Description |
|-----|------|
|roleDefinitionName: |Name of the role.|


---
##### M:GSoft.Dynamite.Security.SecurityHelper.AddRole(Microsoft.SharePoint.SPWeb,Microsoft.SharePoint.SPPrincipal,System.String)

 Adds the role. 

|Name | Description |
|-----|------|
|web: |The web to add the role to.|
|Name | Description |
|-----|------|
|principal: |The principal.|
|Name | Description |
|-----|------|
|roleDefinitionName: |Name of the role.|


---
##### M:GSoft.Dynamite.Security.SecurityHelper.RemoveRole(Microsoft.SharePoint.SPSecurableObject,Microsoft.SharePoint.SPPrincipal,Microsoft.SharePoint.SPRoleType)

 Removes the role. 

|Name | Description |
|-----|------|
|target: |The target.|
|Name | Description |
|-----|------|
|principal: |The principal.|
|Name | Description |
|-----|------|
|roleType: |Type of the role.|


---
##### M:GSoft.Dynamite.Security.SecurityHelper.RemoveAllRoles(Microsoft.SharePoint.SPSecurableObject,Microsoft.SharePoint.SPPrincipal)

 Remove all roles the principal has on the target 

|Name | Description |
|-----|------|
|target: |The securable object|
|Name | Description |
|-----|------|
|principal: |The security principal|


---
##### M:GSoft.Dynamite.Security.SecurityHelper.GetRoleDefinitionByRoleType(Microsoft.SharePoint.SPWeb,Microsoft.SharePoint.SPRoleType)

 Find a role definition by its role type 

|Name | Description |
|-----|------|
|web: |The web|
|Name | Description |
|-----|------|
|roleType: |The role type|
Returns: The role definition



---
##### M:GSoft.Dynamite.Security.SecurityHelper.CopyRoleToItem(Microsoft.SharePoint.SPSecurableObject,Microsoft.SharePoint.SPListItem)

 Method to copy all roleAssignment from one item to the other. It completely override all permission in the target. 

|Name | Description |
|-----|------|
|source: |The reference ListItem or other securable object|
|Name | Description |
|-----|------|
|target: |The destination ListItem to modify exactly like the source|


---
##### M:GSoft.Dynamite.Security.SecurityHelper.IsCurrentUserVisitor

 Checks if the user is member of the visitors group and also makes sure the user can't edit the current list item. 

Returns: True is member of visitor's group and can't edit current list item, false otherwise.



---
##### M:GSoft.Dynamite.Security.SecurityHelper.CanCurrentUserContribute

 Checks if the user is member of the members group. 

Returns: True of part of site's associated member group, false otherwise.



---
##### M:GSoft.Dynamite.Security.SecurityHelper.CanCurrentUserApprove

 Checks if the user is member of the approvers group 

Returns: True of part of site's associated owners group, false otherwise.



---
##### M:GSoft.Dynamite.Security.SecurityHelper.DoesCurrentUserHaveFullControl

 Checks if the user is member of the members group. 

Returns: True is member of visitor's group and can't edit current list item, false otherwise.



---
##### M:GSoft.Dynamite.Security.SecurityHelper.AddRole(Microsoft.SharePoint.SPWeb,Microsoft.SharePoint.SPSecurableObject,Microsoft.SharePoint.SPPrincipal,Microsoft.SharePoint.SPRoleType)

 Adds the role. 

|Name | Description |
|-----|------|
|web: |The web containing the role definitions.|
|Name | Description |
|-----|------|
|target: |The target.|
|Name | Description |
|-----|------|
|principal: |The principal.|
|Name | Description |
|-----|------|
|roleType: |Type of the role.|


---
##### M:GSoft.Dynamite.Security.SecurityHelper.AddRole(Microsoft.SharePoint.SPWeb,Microsoft.SharePoint.SPSecurableObject,Microsoft.SharePoint.SPPrincipal,System.String)

 Adds the role. 

|Name | Description |
|-----|------|
|web: |The web containing the role definitions.|
|Name | Description |
|-----|------|
|target: |The target.|
|Name | Description |
|-----|------|
|principal: |The principal.|
|Name | Description |
|-----|------|
|roleDefinitionName: |Name of the role.|


---
# T:GSoft.Dynamite.Security.Unsafe

 Class to be able to automatically allow unsafe update and reset the value with using(new Unsafe(web)){} 



---
##### M:GSoft.Dynamite.Security.Unsafe.#ctor(Microsoft.SharePoint.SPWeb)

 Constructor where we store the original value of AllowUnsafeUpdates 

|Name | Description |
|-----|------|
|originalWeb: |The WebSite to make unsafe updates|


---
##### M:GSoft.Dynamite.Security.Unsafe.Dispose

 Destructor where we reset to original value of the AllowUnsafeUpdates 



---
# T:GSoft.Dynamite.Security.UserHelper

 SharePoint User Helper Class 



---
##### M:GSoft.Dynamite.Security.UserHelper.GetUserSharePointGroups(Microsoft.SharePoint.SPWeb,System.String)

 Get user SharePoint groups membership (bypass AD groups in SharePoint groups) 

|Name | Description |
|-----|------|
|web: |The web.|
|Name | Description |
|-----|------|
|userName: |The user name.|
Returns: List of groups.



---
##### M:GSoft.Dynamite.Security.UserHelper.FetchUserFromGroup(Microsoft.SharePoint.SPWeb,System.String,System.String)

 Determines if the user is in the specified group 

|Name | Description |
|-----|------|
|web: |Current web.|
|Name | Description |
|-----|------|
|grpName: |The group name.|
|Name | Description |
|-----|------|
|userName: |The user name.|
Returns: True if the user is in the group, false otherwise.



---
# T:GSoft.Dynamite.Utils.VersionContext

 Small utility to return a version string to append to files. In debug, we want a new version every time, in release, we use the assembly version. 



---
##### P:GSoft.Dynamite.Utils.VersionContext.CurrentVersionTag

 In RELEASE mode: the current assembly's AssemblyFileVersion as a string. In DEBUG mode: a random GUID as a string. 



---
# T:GSoft.Dynamite.ValueTypes.TaxonomyValue

 A taxonomy value. 



---
##### M:GSoft.Dynamite.ValueTypes.TaxonomyValue.#ctor

 Initializes a new instance of the [[|T:GSoft.Dynamite.ValueTypes.TaxonomyValue]] class. 



---
##### M:GSoft.Dynamite.ValueTypes.TaxonomyValue.#ctor(GSoft.Dynamite.Taxonomy.TermInfo)

 Initializes a new instance of [[|T:GSoft.Dynamite.ValueTypes.TaxonomyValue]] with a default TaxonomyContext determined by the parent term set of the TermInfo 

|Name | Description |
|-----|------|
|termInfo: |The term metadata corresponding to the taxonomy value|


---
##### M:GSoft.Dynamite.ValueTypes.TaxonomyValue.#ctor(Microsoft.SharePoint.Taxonomy.TaxonomyFieldValue)

 Initializes a new instance of the [[|T:GSoft.Dynamite.ValueTypes.TaxonomyValue]] class. 



>This constructor will not ensure the label respect the CurrentUICulture

|Name | Description |
|-----|------|
|fieldValue: |The actual taxonomy field value.|


---
##### M:GSoft.Dynamite.ValueTypes.TaxonomyValue.#ctor(Microsoft.SharePoint.Taxonomy.Term)

 Initializes a new instance of the [[|T:GSoft.Dynamite.ValueTypes.TaxonomyValue]] class. 

|Name | Description |
|-----|------|
|term: |The term.|


---
##### P:GSoft.Dynamite.ValueTypes.TaxonomyValue.Term

 Gets or sets the Term definition 



---
##### P:GSoft.Dynamite.ValueTypes.TaxonomyValue.Context

 Gets or sets the Term's parent context objects. 



---
##### P:GSoft.Dynamite.ValueTypes.TaxonomyValue.Id

 Gets the Term's unique Id 



---
##### P:GSoft.Dynamite.ValueTypes.TaxonomyValue.Label

 Gets the Term's label in the current UI culture 



---
# T:GSoft.Dynamite.ValueTypes.LookupValueCollection

 Multiple lookup values. 



---
##### M:GSoft.Dynamite.ValueTypes.LookupValueCollection.#ctor

 Initializes a new instance of the [[|T:GSoft.Dynamite.ValueTypes.LookupValueCollection]] class. 



---
##### M:GSoft.Dynamite.ValueTypes.LookupValueCollection.#ctor(System.Collections.Generic.IList{GSoft.Dynamite.ValueTypes.LookupValue})

 Initializes a new instance of the [[|T:GSoft.Dynamite.ValueTypes.LookupValueCollection]] class. 

|Name | Description |
|-----|------|
|userValues: |The user values.|


---
##### M:GSoft.Dynamite.ValueTypes.LookupValueCollection.#ctor(System.Collections.Generic.IList{Microsoft.SharePoint.SPFieldLookupValue})

 Initializes a new instance of the [[|T:GSoft.Dynamite.ValueTypes.LookupValueCollection]] class. 

|Name | Description |
|-----|------|
|lookupFieldList: |The taxonomy values.|


---
##### M:GSoft.Dynamite.ValueTypes.LookupValueCollection.#ctor(Microsoft.SharePoint.SPFieldLookupValueCollection)

 Initializes a new instance of the [[|T:GSoft.Dynamite.ValueTypes.LookupValueCollection]] class. 



>This constructor will not ensure that the labels respect the CurrentUICulture

|Name | Description |
|-----|------|
|lookupFieldCollection: |The taxonomy values.|


---
# T:GSoft.Dynamite.ValueTypes.UserValueCollection

 An entity type for a user collection. 



---
##### M:GSoft.Dynamite.ValueTypes.UserValueCollection.#ctor

 Initializes a new instance of the [[|T:GSoft.Dynamite.ValueTypes.UserValueCollection]] class. 



---
##### M:GSoft.Dynamite.ValueTypes.UserValueCollection.#ctor(System.Collections.Generic.IList{GSoft.Dynamite.ValueTypes.UserValue})

 Initializes a new instance of the [[|T:GSoft.Dynamite.ValueTypes.UserValueCollection]] class. 

|Name | Description |
|-----|------|
|userValues: |The user values.|


---
##### M:GSoft.Dynamite.ValueTypes.UserValueCollection.#ctor(Microsoft.SharePoint.SPFieldUserValueCollection)

 Initializes a new instance of the [[|T:GSoft.Dynamite.ValueTypes.UserValueCollection]] class. 

|Name | Description |
|-----|------|
|userFieldValueCollection: |The user values.|


---
# T:GSoft.Dynamite.Configuration.IWebConfigModificationHelper

 Helper to add, clean, remove WebConfig modifications programmatically 



---
##### M:GSoft.Dynamite.Configuration.IWebConfigModificationHelper.AddAndCleanWebConfigModification(Microsoft.SharePoint.Administration.SPWebApplication,System.Collections.ObjectModel.Collection{Microsoft.SharePoint.Administration.SPWebConfigModification})

 Method to add one or multiple WebConfig modifications NOTE: There should not have 2 modifications with the same Owner. 

|Name | Description |
|-----|------|
|webApp: |The current Web Application|
|Name | Description |
|-----|------|
|webConfigModificationCollection: |The collection of WebConfig modifications to remove-and-add|


>All SPWebConfigModification Owner should be UNIQUE !



---
##### M:GSoft.Dynamite.Configuration.IWebConfigModificationHelper.RemoveExistingModificationsFromOwner(Microsoft.SharePoint.Administration.SPWebApplication,System.String)

 Method to remove all existing WebConfig Modifications by the same owner. By Design, owner should be unique so we can remove duplicates. 

|Name | Description |
|-----|------|
|webApplication: |The current Web Application|
|Name | Description |
|-----|------|
|owner: |The Owner key. Only one modification should have that owner|


>All SPWebConfigModification Owner should be UNIQUE !



---
# T:GSoft.Dynamite.Configuration.WebConfigModificationHelper

 Helper class to add, clean, remove WebConfig modifications programmatically 



---
##### M:GSoft.Dynamite.Configuration.WebConfigModificationHelper.AddAndCleanWebConfigModification(Microsoft.SharePoint.Administration.SPWebApplication,System.Collections.ObjectModel.Collection{Microsoft.SharePoint.Administration.SPWebConfigModification})

 Method to add one or multiple WebConfig modifications NOTE: There should not have 2 modifications with the same Owner. 

|Name | Description |
|-----|------|
|webApp: |The current Web Application|
|Name | Description |
|-----|------|
|webConfigModificationCollection: |The collection of WebConfig modifications to remove-and-add|


>All SPWebConfigModification Owner should be UNIQUE !



---
##### M:GSoft.Dynamite.Configuration.WebConfigModificationHelper.RemoveExistingModificationsFromOwner(Microsoft.SharePoint.Administration.SPWebApplication,System.String)

 Method to remove all existing WebConfig Modifications by the same owner. By Design, owner should be unique so we can remove duplicates. 

|Name | Description |
|-----|------|
|webApplication: |The current Web Application|
|Name | Description |
|-----|------|
|owner: |The Owner key. Only one modification should have that owner|


>All SPWebConfigModification Owner should be UNIQUE !



---
##### M:GSoft.Dynamite.Configuration.WebConfigModificationHelper.IsJobRunning(Microsoft.SharePoint.Administration.SPFarm,System.String)

 Determines whether the specified timer job is currently running (or scheduled to run). 

|Name | Description |
|-----|------|
|farm: |The farm to check if the job is running on.|
|Name | Description |
|-----|------|
|jobTitle: |The title of the timer job.|
Returns: `true` if the specified timer job is currently running (or scheduled to run); otherwise `false`.



---
##### M:GSoft.Dynamite.Configuration.WebConfigModificationHelper.WaitForOnetimeJobToFinish(Microsoft.SharePoint.Administration.SPFarm,System.String,System.Int32)

 Waits for a one-time SharePoint timer job to finish. 

|Name | Description |
|-----|------|
|farm: |The farm on which the timer job runs.|
|Name | Description |
|-----|------|
|jobTitle: |The title of the timer job (e.g. "Windows SharePoint Services Web.Config Update").|
|Name | Description |
|-----|------|
|maximumWaitTimeInSeconds: |The maximum wait time in seconds.|
[[T:System.ArgumentNullException|T:System.ArgumentNullException]]:  farm or jobTitle 

[[T:System.ArgumentException|T:System.ArgumentException]]: The job title must be specified.;jobTitle



---
# T:GSoft.Dynamite.ServiceLocator.AutofacDynamiteRegistrationModule

 Container registrations for GSoft.Dynamite core components 



---
##### M:GSoft.Dynamite.ServiceLocator.AutofacDynamiteRegistrationModule.#ctor(System.String)

 Creates a new registration module to prepare dependency injection for GSoft.Dynamite components 

|Name | Description |
|-----|------|
|logCategoryName: |The ULS category in use when interacting with ILogger|


---
##### M:GSoft.Dynamite.ServiceLocator.AutofacDynamiteRegistrationModule.Load(Autofac.ContainerBuilder)

 Registers the modules type bindings 

|Name | Description |
|-----|------|
|builder: | The builder. |


---
# T:GSoft.Dynamite.WebParts.WebPartHelper

 Class to manage WebParts, add WebPart to WebPartZone and other stuff 



---
# T:GSoft.Dynamite.WebParts.IWebPartHelper

 Web Part helper 



---
##### M:GSoft.Dynamite.WebParts.IWebPartHelper.GenerateWebPartHtmlByName(Microsoft.SharePoint.SPWeb,Microsoft.SharePoint.SPListItem,System.String)

 Method to generate the html code to embed a web part in a Publishing Page Content, when you don't have access to the WebPart object. This will create a web part with all its properties set to default values. This method adds the web part to the "wpz" web part zone. 

|Name | Description |
|-----|------|
|web: |the SPWeb|
|Name | Description |
|-----|------|
|item: |The item to set the web part to|
|Name | Description |
|-----|------|
|webPartName: |the name of the web part|
Returns: The html code that embed a web part



---
##### M:GSoft.Dynamite.WebParts.IWebPartHelper.GenerateWebPartHtml(Microsoft.SharePoint.SPListItem,System.Web.UI.WebControls.WebParts.WebPart)

 Method to generate the html code to embed a web part in a Publishing Page Content when you can create the WebPart object yourself. This method adds the web part to the "wpz" web part zone. 

|Name | Description |
|-----|------|
|item: |The item of the page to set the web part to|
|Name | Description |
|-----|------|
|webPart: |the name of the web part|
Returns: The html code that embed a web part



---
##### M:GSoft.Dynamite.WebParts.IWebPartHelper.EnsureWebPartByName(Microsoft.SharePoint.SPWeb,Microsoft.SharePoint.SPListItem,System.String,System.String,System.Int32)

 Method to add a Web Part to a Web Part Zone when you don't have access to the WebPart object. This will create a web part with all its properties set to default values as defined in the Web Part gallery. 

|Name | Description |
|-----|------|
|web: |The web|
|Name | Description |
|-----|------|
|item: |The item of the page to add the web part to|
|Name | Description |
|-----|------|
|webPartName: |The filename of web part name to instanciate (name of the file in the Web Part gallery)|
|Name | Description |
|-----|------|
|webPartZoneName: |the web part zone to add the web part to|
|Name | Description |
|-----|------|
|webPartZoneIndex: |the web part zone index for ordering. (first = 0)|
Returns: Return the Storage key of the web part



---
##### M:GSoft.Dynamite.WebParts.IWebPartHelper.EnsureWebPart(Microsoft.SharePoint.SPListItem,GSoft.Dynamite.WebParts.WebPartInfo)

 Method to add a Web Part to a Web Part Zone when you have the fully-constructed WebPart instance available 

|Name | Description |
|-----|------|
|item: |The item of the page to add the web part to|
|Name | Description |
|-----|------|
|webPartInfo: |The web part instance and its zone metadata|
Returns: Return the Storage key of the web part



---
##### M:GSoft.Dynamite.WebParts.IWebPartHelper.CreatePlaceholderWebPart(System.Int32,System.Int32)

 Method to create a Content Editor Web Part containing a place holder image 

|Name | Description |
|-----|------|
|x: |x axis dimension in pixel|
|Name | Description |
|-----|------|
|y: |y axis dimension in pixel|
Returns: A ContentEditorWebPart containing a PlaceHolder image



---
##### M:GSoft.Dynamite.WebParts.IWebPartHelper.CreatePlaceholderWebPart(System.Int32,System.Int32,System.String)

 Method to create a Content Editor Web Part containing a place holder image 

|Name | Description |
|-----|------|
|x: |x axis dimension in pixel|
|Name | Description |
|-----|------|
|y: |y axis dimension in pixel|
|Name | Description |
|-----|------|
|backgroundColor: |Background hexadecimal color ex: `"ffffff"` or `"e3b489"`|
Returns: A ContentEditorWebPart containing a PlaceHolder image



---
##### M:GSoft.Dynamite.WebParts.IWebPartHelper.CreatePlaceholderWebPart(System.Int32,System.Int32,System.String,System.String)

 Method to create a Content Editor Web Part containing a place holder image 

|Name | Description |
|-----|------|
|x: |x axis dimension in pixel|
|Name | Description |
|-----|------|
|y: |y axis dimension in pixel|
|Name | Description |
|-----|------|
|backgroundColor: |Background hexadecimal color ex: `"ffffff"` or `"e3b489"`|
|Name | Description |
|-----|------|
|fontColor: |Font hexadecimal color ex: `"ffffff"` or `"e3b489"`|
Returns: A ContentEditorWebPart containing a PlaceHolder image



---
##### M:GSoft.Dynamite.WebParts.IWebPartHelper.CreatePlaceholderWebPart(System.Int32,System.Int32,System.String,System.String,System.String)

 Method to create a Content Editor Web Part containing a place holder image 

|Name | Description |
|-----|------|
|x: |x axis dimension in pixel|
|Name | Description |
|-----|------|
|y: |y axis dimension in pixel|
|Name | Description |
|-----|------|
|backgroundColor: |Background hexadecimal color ex: `"ffffff"` or `"e3b489"`|
|Name | Description |
|-----|------|
|fontColor: |Font hexadecimal color ex: `"ffffff"` or `"e3b489"`|
|Name | Description |
|-----|------|
|text: |Custom text to show instead of the resolution.|
Returns:  A ContentEditorWebPart containing a PlaceHolder image 



---
##### M:GSoft.Dynamite.WebParts.IWebPartHelper.CreateResponsivePlaceholderWebPart(System.Int32,System.String,System.String,System.String)

 Creates a responsive placeholder web part. 

|Name | Description |
|-----|------|
|height: |The height of the placeholder in pixels.|
|Name | Description |
|-----|------|
|backgroundColor: |Color of the background (ex: #abc).|
|Name | Description |
|-----|------|
|fontColor: |Color of the font (ex: #fff).|
|Name | Description |
|-----|------|
|text: |The placeholder text.|
Returns: A content editor Web Part containing a responsive placeholder.



---
##### M:GSoft.Dynamite.WebParts.IWebPartHelper.CreateResponsivePlaceholderWebPart(System.Int32,System.String,System.String,System.String,System.Collections.Generic.ICollection{System.String})

 Creates a responsive placeholder web part. 

|Name | Description |
|-----|------|
|height: |The height of the placeholder in pixels.|
|Name | Description |
|-----|------|
|backgroundColor: |Color of the background (ex: #abc).|
|Name | Description |
|-----|------|
|fontColor: |Color of the font (ex: #fff).|
|Name | Description |
|-----|------|
|text: |The placeholder text.|
|Name | Description |
|-----|------|
|extraCssClasses: |Css classes to be added to the webpart.|
Returns: A content editor Web Part containing a responsive placeholder.



---
##### M:GSoft.Dynamite.WebParts.WebPartHelper.#ctor(GSoft.Dynamite.Serializers.IXmlHelper,GSoft.Dynamite.Logging.ILogger)

 Default constructor 

|Name | Description |
|-----|------|
|xmlHelper: |Helper for Xml work|
|Name | Description |
|-----|------|
|logger: |Logging utility|


---
##### M:GSoft.Dynamite.WebParts.WebPartHelper.GenerateWebPartHtmlByName(Microsoft.SharePoint.SPWeb,Microsoft.SharePoint.SPListItem,System.String)

 Method to generate the html code to embed a web part in a Publishing Page Content, when you don't have access to the WebPart object. This will create a web part with all its properties set to default values. This method adds the web part to the "wpz" web part zone. 

|Name | Description |
|-----|------|
|web: |the SPWeb|
|Name | Description |
|-----|------|
|item: |The item to set the web part to|
|Name | Description |
|-----|------|
|webPartName: |the name of the web part|
Returns: The html code that embed a web part



---
##### M:GSoft.Dynamite.WebParts.WebPartHelper.GenerateWebPartHtml(Microsoft.SharePoint.SPListItem,System.Web.UI.WebControls.WebParts.WebPart)

 Method to generate the html code to embed a web part in a Publishing Page Content when you can create the WebPart object yourself. This method adds the web part to the "wpz" web part zone. 

|Name | Description |
|-----|------|
|item: |The item of the page to set the web part to|
|Name | Description |
|-----|------|
|webPart: |the name of the web part|
Returns: The html code that embed a web part



---
##### M:GSoft.Dynamite.WebParts.WebPartHelper.EnsureWebPartByName(Microsoft.SharePoint.SPWeb,Microsoft.SharePoint.SPListItem,System.String,System.String,System.Int32)

 Method to add a Web Part to a Web Part Zone when you don't have access to the WebPart object. This will create a web part with all its properties set to default values as defined in the Web Part gallery. 

|Name | Description |
|-----|------|
|web: |The web|
|Name | Description |
|-----|------|
|item: |The item of the page to add the web part to|
|Name | Description |
|-----|------|
|webPartName: |The filename of web part name to instanciate (name of the file in the Web Part gallery)|
|Name | Description |
|-----|------|
|webPartZoneName: |the web part zone to add the web part to|
|Name | Description |
|-----|------|
|webPartZoneIndex: |the web part zone index for ordering. (first = 0)|
Returns: Return the Storage key of the web part



---
##### M:GSoft.Dynamite.WebParts.WebPartHelper.EnsureWebPart(Microsoft.SharePoint.SPListItem,GSoft.Dynamite.WebParts.WebPartInfo)

 Method to add a Web Part to a Web Part Zone when you have the fully-constructed WebPart instance available 

|Name | Description |
|-----|------|
|item: |The item of the page to add the web part to|
|Name | Description |
|-----|------|
|webPartInfo: |The web part instance and its zone metadata|
Returns: Return the Storage key of the web part



---
##### M:GSoft.Dynamite.WebParts.WebPartHelper.CreatePlaceholderWebPart(System.Int32,System.Int32)

 Method to create a Content Editor Web Part containing a place holder image 

|Name | Description |
|-----|------|
|x: |x axis dimension in pixel|
|Name | Description |
|-----|------|
|y: |y axis dimension in pixel|
Returns: A ContentEditorWebPart containing a PlaceHolder image



---
##### M:GSoft.Dynamite.WebParts.WebPartHelper.CreatePlaceholderWebPart(System.Int32,System.Int32,System.String)

 Method to create a Content Editor Web Part containing a place holder image 

|Name | Description |
|-----|------|
|x: |x axis dimension in pixel|
|Name | Description |
|-----|------|
|y: |y axis dimension in pixel|
|Name | Description |
|-----|------|
|backgroundColor: |Background hexadecimal color ex: `"ffffff"` or `"e3b489"`|
Returns: A ContentEditorWebPart containing a PlaceHolder image



---
##### M:GSoft.Dynamite.WebParts.WebPartHelper.CreatePlaceholderWebPart(System.Int32,System.Int32,System.String,System.String)

 Method to create a Content Editor Web Part containing a place holder image 

|Name | Description |
|-----|------|
|x: |x axis dimension in pixel|
|Name | Description |
|-----|------|
|y: |y axis dimension in pixel|
|Name | Description |
|-----|------|
|backgroundColor: |Background hexadecimal color ex: `"ffffff"` or `"e3b489"`|
|Name | Description |
|-----|------|
|fontColor: |Font hexadecimal color ex: `"ffffff"` or `"e3b489"`|
Returns:  A ContentEditorWebPart containing a PlaceHolder image 



---
##### M:GSoft.Dynamite.WebParts.WebPartHelper.CreatePlaceholderWebPart(System.Int32,System.Int32,System.String,System.String,System.String)

 Method to create a Content Editor Web Part containing a place holder image 

|Name | Description |
|-----|------|
|x: |x axis dimension in pixel|
|Name | Description |
|-----|------|
|y: |y axis dimension in pixel|
|Name | Description |
|-----|------|
|backgroundColor: |Background hexadecimal color ex: `"ffffff"` or `"e3b489"`|
|Name | Description |
|-----|------|
|fontColor: |Font hexadecimal color ex: `"ffffff"` or `"e3b489"`|
|Name | Description |
|-----|------|
|text: |Custom text to show instead of the resolution.|
Returns:  A ContentEditorWebPart containing a PlaceHolder image 



---
##### M:GSoft.Dynamite.WebParts.WebPartHelper.CreateResponsivePlaceholderWebPart(System.Int32,System.String,System.String,System.String)

 Creates a responsive placeholder web part. 

|Name | Description |
|-----|------|
|height: |The height of the placeholder in pixels.|
|Name | Description |
|-----|------|
|backgroundColor: |Color of the background (ex: #abc).|
|Name | Description |
|-----|------|
|fontColor: |Color of the font (ex: #fff).|
|Name | Description |
|-----|------|
|text: |The placeholder text.|
Returns: A content editor Web Part containing a responsive placeholder.



---
##### M:GSoft.Dynamite.WebParts.WebPartHelper.CreateResponsivePlaceholderWebPart(System.Int32,System.String,System.String,System.String,System.Collections.Generic.ICollection{System.String})

 Creates a responsive placeholder web part. 

|Name | Description |
|-----|------|
|height: |The height of the placeholder in pixels.|
|Name | Description |
|-----|------|
|backgroundColor: |Color of the background (ex: #abc).|
|Name | Description |
|-----|------|
|fontColor: |Color of the font (ex: #fff).|
|Name | Description |
|-----|------|
|text: |The placeholder text.|
|Name | Description |
|-----|------|
|extraCssClasses: |Css classes to be added to the webpart.|
Returns: A content editor Web Part containing a responsive placeholder.



---
##### M:GSoft.Dynamite.WebParts.WebPartHelper.CreateWebPartByFileName(Microsoft.SharePoint.SPWeb,System.String,Microsoft.SharePoint.WebPartPages.SPLimitedWebPartManager)

 Method to create a web part with its default properties by matching with its file name from the Web Part gallery at the root of the site collection. 

|Name | Description |
|-----|------|
|web: |The SPWeb where to create the web part|
|Name | Description |
|-----|------|
|webPartName: |The name of the web part to add|
|Name | Description |
|-----|------|
|manager: |The Web Part manager|
Returns: The web part object



---
# T:GSoft.Dynamite.ValueTypes.ImageValue

 An image value entity. 



---
##### M:GSoft.Dynamite.ValueTypes.ImageValue.#ctor

 Initializes a new instance of the [[|T:GSoft.Dynamite.ValueTypes.ImageValue]] class. 



---
##### M:GSoft.Dynamite.ValueTypes.ImageValue.#ctor(Microsoft.SharePoint.Publishing.Fields.ImageFieldValue)

 Initializes a new instance of the [[|T:GSoft.Dynamite.ValueTypes.ImageValue]] class. 

|Name | Description |
|-----|------|
|fieldImageValue: |The field image value.|


---
##### P:GSoft.Dynamite.ValueTypes.ImageValue.Alignment

 Gets or sets the alignment 



---
##### P:GSoft.Dynamite.ValueTypes.ImageValue.AlternateText

 Gets or sets alt text 



---
##### P:GSoft.Dynamite.ValueTypes.ImageValue.BorderWidth

 Gets or sets border width 



---
##### P:GSoft.Dynamite.ValueTypes.ImageValue.Height

 Gets or sets height 



---
##### P:GSoft.Dynamite.ValueTypes.ImageValue.HorizontalSpacing

 Gets or sets horizontal spacing 



---
##### P:GSoft.Dynamite.ValueTypes.ImageValue.Hyperlink

 Gets or sets image hyperlink 



---
##### P:GSoft.Dynamite.ValueTypes.ImageValue.ImageUrl

 Gets or sets image url 



---
##### P:GSoft.Dynamite.ValueTypes.ImageValue.OpenHyperlinkInNewWindow

 Gets or sets whether hyperlink should open in new window 



---
##### P:GSoft.Dynamite.ValueTypes.ImageValue.VerticalSpacing

 Gets or sets vertical spacing 



---
##### P:GSoft.Dynamite.ValueTypes.ImageValue.Width

 Gets or sets width 



---
# T:GSoft.Dynamite.ValueTypes.LookupValue

 The lookup value. 



---
##### M:GSoft.Dynamite.ValueTypes.LookupValue.#ctor

 Default constructor for serialization purposes 



---
##### M:GSoft.Dynamite.ValueTypes.LookupValue.#ctor(System.Int32,System.String)

 Initializes a new instance of the [[|T:GSoft.Dynamite.ValueTypes.LookupValue]] class. 

|Name | Description |
|-----|------|
|lookupId: |The lookup id.|
|Name | Description |
|-----|------|
|value: |The value of the looked-up item for the ShowField/LookupField field|


---
##### M:GSoft.Dynamite.ValueTypes.LookupValue.#ctor(Microsoft.SharePoint.SPFieldLookupValue)

 Initializes a new instance of the [[|T:GSoft.Dynamite.ValueTypes.LookupValue]] class. 

|Name | Description |
|-----|------|
|fieldLookupValue: |The field lookup value.|


---
##### P:GSoft.Dynamite.ValueTypes.LookupValue.Id

 Gets the id. 



---
##### P:GSoft.Dynamite.ValueTypes.LookupValue.Value

 Gets the value. 



---
# T:GSoft.Dynamite.ValueTypes.PrincipalValue

 A SharePoint principal. 



---
##### M:GSoft.Dynamite.ValueTypes.PrincipalValue.#ctor

 Default constructor for serialization purposes 



---
##### M:GSoft.Dynamite.ValueTypes.PrincipalValue.#ctor(System.Int32)

 Initializes a new instance of the [[|T:GSoft.Dynamite.ValueTypes.PrincipalValue]] class. 

|Name | Description |
|-----|------|
|principalId: |The principal id.|


---
##### M:GSoft.Dynamite.ValueTypes.PrincipalValue.#ctor(Microsoft.SharePoint.SPPrincipal)

 Initializes a new instance of the [[|T:GSoft.Dynamite.ValueTypes.PrincipalValue]] class. 

|Name | Description |
|-----|------|
|principal: |The principal.|


---
##### P:GSoft.Dynamite.ValueTypes.PrincipalValue.DisplayName

 Gets or sets the display name. 



---
##### P:GSoft.Dynamite.ValueTypes.PrincipalValue.Id

 Gets or sets the id. 



---
##### P:GSoft.Dynamite.ValueTypes.PrincipalValue.LoginName

 Gets or sets the name of the login. 



---
# T:GSoft.Dynamite.Globalization.RegionalSettings

 Regional settings entity. 



---
##### M:GSoft.Dynamite.Globalization.RegionalSettings.#ctor

 Default constructor for serialization purposes 



---
##### M:GSoft.Dynamite.Globalization.RegionalSettings.#ctor(Microsoft.SharePoint.SPRegionalSettings)

 Initializes a new instance of the [[|T:GSoft.Dynamite.Globalization.RegionalSettings]] class. 

|Name | Description |
|-----|------|
|regionalSettings: |The regional settings.|


---
##### P:GSoft.Dynamite.Globalization.RegionalSettings.LocaleId

 Gets the locale id. 



---
##### P:GSoft.Dynamite.Globalization.RegionalSettings.TimeZoneId

 Gets the time zone id. 



---
# T:GSoft.Dynamite.ValueTypes.UrlValue

 A URL value entity. 



---
##### M:GSoft.Dynamite.ValueTypes.UrlValue.#ctor

 Initializes a new instance of the [[|T:GSoft.Dynamite.ValueTypes.UrlValue]] class. 



---
##### M:GSoft.Dynamite.ValueTypes.UrlValue.#ctor(Microsoft.SharePoint.SPFieldUrlValue)

 Initializes a new instance of the [[|T:GSoft.Dynamite.ValueTypes.UrlValue]] class. 

|Name | Description |
|-----|------|
|fieldUrlValue: |The field URL value.|


---
##### P:GSoft.Dynamite.ValueTypes.UrlValue.Description

 Gets or sets the description. 



---
##### P:GSoft.Dynamite.ValueTypes.UrlValue.Url

 Gets or sets the URL. 



---
# T:GSoft.Dynamite.ValueTypes.UserValue

 An entity type for a user. 



---
##### M:GSoft.Dynamite.ValueTypes.UserValue.#ctor

 Default constructor for serialization purposes 



---
##### M:GSoft.Dynamite.ValueTypes.UserValue.#ctor(System.Int32)

 Initializes a new instance of the [[|T:GSoft.Dynamite.ValueTypes.UserValue]] class. 

|Name | Description |
|-----|------|
|principalId: |The principal id.|


---
##### M:GSoft.Dynamite.ValueTypes.UserValue.#ctor(Microsoft.SharePoint.SPUser)

 Initializes a new instance of the [[|T:GSoft.Dynamite.ValueTypes.UserValue]] class. 

|Name | Description |
|-----|------|
|user: |The user.|


---
##### P:GSoft.Dynamite.ValueTypes.UserValue.Email

 Gets or sets the email. 



---
##### P:GSoft.Dynamite.ValueTypes.UserValue.IsDomainGroup

 Gets or sets a value indicating whether this instance is domain group. 



---
##### P:GSoft.Dynamite.ValueTypes.UserValue.IsSiteAdmin

 Gets or sets a value indicating whether this instance is site admin. 



---
##### P:GSoft.Dynamite.ValueTypes.UserValue.IsSiteAuditor

 Gets or sets a value indicating whether this instance is site auditor. 



---
##### P:GSoft.Dynamite.ValueTypes.UserValue.Notes

 Gets or sets the notes. 



---
##### P:GSoft.Dynamite.ValueTypes.UserValue.RegionalSettings

 Gets or sets the regional settings. 



---
##### P:GSoft.Dynamite.ValueTypes.UserValue.Sid

 Gets or sets the sid. 



---
# T:GSoft.Dynamite.Globalization.Variations.IVariationExpert

 The VariationExpert interface. 



---
##### M:GSoft.Dynamite.Globalization.Variations.IVariationExpert.GetVariationRootUri(Microsoft.SharePoint.SPSite)

 The get variation url. 

|Name | Description |
|-----|------|
|site: | The site. |
Returns:  The [[|T:GSoft.Dynamite.SPUrl]]. 



---
# T:GSoft.Dynamite.Globalization.Variations.VariationExpert

 The variation expert. 



---
##### M:GSoft.Dynamite.Globalization.Variations.VariationExpert.GetVariationRootUri(Microsoft.SharePoint.SPSite)

 The get variation url. 

|Name | Description |
|-----|------|
|site: | The site. |
Returns:  The [[|T:GSoft.Dynamite.SPUrl]]. 



---
# T:GSoft.Dynamite.Globalization.Variations.CreationMode

 The creation mode. 



---
##### F:GSoft.Dynamite.Globalization.Variations.CreationMode.PublishingSitesAndAllPages

 The publishing sites and all pages creation mode. 



---
# T:GSoft.Dynamite.Globalization.Variations.VariationLabelInfo

 A simple POCO that represent a variation label 



---
##### M:GSoft.Dynamite.Globalization.Variations.VariationLabelInfo.#ctor

 Empty constructor for serialization purposes 



---
##### M:GSoft.Dynamite.Globalization.Variations.VariationLabelInfo.#ctor(Microsoft.SharePoint.Publishing.VariationLabel)

 Initializes a new instance of the [[|!:CacheVariationLabel]] class. 

|Name | Description |
|-----|------|
|variationLabel: |The variation label.|


---
##### P:GSoft.Dynamite.Globalization.Variations.VariationLabelInfo.Title

 Gets or sets the title. 



---
##### P:GSoft.Dynamite.Globalization.Variations.VariationLabelInfo.FlagControlDisplayName

 Gets or sets the flag control display name. 



---
##### P:GSoft.Dynamite.Globalization.Variations.VariationLabelInfo.Language

 Gets or sets the language. 



---
##### P:GSoft.Dynamite.Globalization.Variations.VariationLabelInfo.Locale

 Gets or sets the locale. 



---
##### P:GSoft.Dynamite.Globalization.Variations.VariationLabelInfo.HierarchyCreationMode

 Gets or sets the hierarchy creation mode. 



---
##### P:GSoft.Dynamite.Globalization.Variations.VariationLabelInfo.IsSource

 Gets or sets a value indicating whether is source. 



---
##### P:GSoft.Dynamite.Globalization.Variations.VariationLabelInfo.Description

 Gets or sets the description. 



---
##### P:GSoft.Dynamite.Globalization.Variations.VariationLabelInfo.TopWebUrl

 URL of the top PublishingWeb in the variations hierarchy 



---
##### P:GSoft.Dynamite.Globalization.Variations.VariationLabelInfo.CustomTitleValue

 Gets or sets the custom title value. This value will be displayed instead of the default title value of the variation label. If the property is not set, the default value of the variation label is displayed. 



---
##### P:GSoft.Dynamite.Globalization.Variations.VariationLabelInfo.CssClass

 Gets or Sets the CssClass property. Add a css class to the label. 



---
# T:GSoft.Dynamite.WebParts.IBaseWebPart

 Basic web part properties, mirroring the contents of a [[|T:System.Web.UI.WebControls.WebParts.WebPart]]



---
##### P:GSoft.Dynamite.WebParts.IBaseWebPart.Title

 Web part title 



---
##### P:GSoft.Dynamite.WebParts.IBaseWebPart.ID

 We part storage key string 



---
##### P:GSoft.Dynamite.WebParts.IBaseWebPart.ChromeType

 Chrome type 



---
##### P:GSoft.Dynamite.WebParts.IBaseWebPart.AuthorizationFilter

 Security trimming (e.g. audience targeting) filter string 



> See formatting here: http://msdn.microsoft.com/en-us/library/office/ee906649(v=office.14).aspx 



---
# T:GSoft.Dynamite.WebParts.IDefaultPageWebPartIndex

 The DefaultPageWebPartIndex interface. 



---
##### M:GSoft.Dynamite.WebParts.IDefaultPageWebPartIndex.GetDefaultWebPartsForPageUrl(System.String)

 Gets the default web parts that should be inserted on the page at the specified URL 

|Name | Description |
|-----|------|
|path: |The publishing page URL path|
Returns: The default web parts information



---
# T:GSoft.Dynamite.WebParts.IDefaultPageWebParts

 The DefaultPageWebParts interface. 



---
##### M:GSoft.Dynamite.WebParts.IDefaultPageWebParts.AddWebPartsToPage(Microsoft.SharePoint.Publishing.PublishingPage)

 Add the right web parts to the page 

|Name | Description |
|-----|------|
|publishingPage: |the page|


---
# T:GSoft.Dynamite.WebServices.INavigationWebService

 Interface to define a navigation WCF REST web service. 



---
##### M:GSoft.Dynamite.WebServices.INavigationWebService.GetAllNavigationNodes(GSoft.Dynamite.Navigation.NavigationQueryParameters)

 Gets all navigation nodes based on the navigation query parameters. 

|Name | Description |
|-----|------|
|queryParameters: |The query parameters.|
Returns: A hierarchy of navigation nodes.



---


