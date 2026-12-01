# SubProviderMetadata

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | The ID of the sub-provider.              This cannot be used as a standalone Provider ID when creating a Session. It must be passed in via the Provider-specific input. | 
**Name** | **string** | The name of the sub-provider | 
**Subtext** | **string** | The Provider&#39;s subtext recommended to be shown next to the name.              This is flavor text, not a full, human-readable description of the provider. | 
**AppLogoUrl** | **string** | The URL of the sub-provider&#39;s app logo. The filename extension identifies the image format. | [readonly] 
**LightLogoUrl** | **string** | The URL of the sub-provider&#39;s logo for light surfaces. The filename extension identifies the image format. | [readonly] 
**DarkLogoUrl** | **string** | The URL of the sub-provider&#39;s logo for dark surfaces. The filename extension identifies the image format. | [readonly] 

## Methods

### Named construction

Use a keyed struct literal (`SubProviderMetadata{FieldName: value}`), or call
`NewSubProviderMetadataWithDefaults()` and set fields by name. Positional field
factories and unkeyed struct literals are not supported.

### NewSubProviderMetadataWithDefaults

`func NewSubProviderMetadataWithDefaults() *SubProviderMetadata`

NewSubProviderMetadataWithDefaults instantiates a new SubProviderMetadata object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *SubProviderMetadata) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *SubProviderMetadata) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *SubProviderMetadata) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *SubProviderMetadata) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *SubProviderMetadata) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *SubProviderMetadata) SetName(v string)`

SetName sets Name field to given value.


### GetSubtext

`func (o *SubProviderMetadata) GetSubtext() string`

GetSubtext returns the Subtext field if non-nil, zero value otherwise.

### GetSubtextOk

`func (o *SubProviderMetadata) GetSubtextOk() (*string, bool)`

GetSubtextOk returns a tuple with the Subtext field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubtext

`func (o *SubProviderMetadata) SetSubtext(v string)`

SetSubtext sets Subtext field to given value.


### GetAppLogoUrl

`func (o *SubProviderMetadata) GetAppLogoUrl() string`

GetAppLogoUrl returns the AppLogoUrl field if non-nil, zero value otherwise.

### GetAppLogoUrlOk

`func (o *SubProviderMetadata) GetAppLogoUrlOk() (*string, bool)`

GetAppLogoUrlOk returns a tuple with the AppLogoUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAppLogoUrl

`func (o *SubProviderMetadata) SetAppLogoUrl(v string)`

SetAppLogoUrl sets AppLogoUrl field to given value.


### GetLightLogoUrl

`func (o *SubProviderMetadata) GetLightLogoUrl() string`

GetLightLogoUrl returns the LightLogoUrl field if non-nil, zero value otherwise.

### GetLightLogoUrlOk

`func (o *SubProviderMetadata) GetLightLogoUrlOk() (*string, bool)`

GetLightLogoUrlOk returns a tuple with the LightLogoUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLightLogoUrl

`func (o *SubProviderMetadata) SetLightLogoUrl(v string)`

SetLightLogoUrl sets LightLogoUrl field to given value.


### GetDarkLogoUrl

`func (o *SubProviderMetadata) GetDarkLogoUrl() string`

GetDarkLogoUrl returns the DarkLogoUrl field if non-nil, zero value otherwise.

### GetDarkLogoUrlOk

`func (o *SubProviderMetadata) GetDarkLogoUrlOk() (*string, bool)`

GetDarkLogoUrlOk returns a tuple with the DarkLogoUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDarkLogoUrl

`func (o *SubProviderMetadata) SetDarkLogoUrl(v string)`

SetDarkLogoUrl sets DarkLogoUrl field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


