# AadhaarDocumentOutput

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AadhaarNumberLastFour** | Pointer to **NullableString** | The last four digits of the Aadhaar number on the document. | [optional] 
**Name** | Pointer to **NullableString** | The full name on the Aadhaar document. | [optional] 
**DateOfBirth** | Pointer to **NullableString** | The date of birth on the Aadhaar document, in YYYY-MM-DD format. | [optional] 
**Gender** | Pointer to **NullableString** | The gender value on the Aadhaar document. | [optional] 
**Address** | Pointer to [**NullableAadhaarAddress**](AadhaarAddress.md) | The address on the Aadhaar document. | [optional] 
**FullAddress** | Pointer to **NullableString** | The complete address returned with the Aadhaar details. | [optional] 

## Methods

### Named construction

Use a keyed struct literal (`AadhaarDocumentOutput{FieldName: value}`), or call
`NewAadhaarDocumentOutputWithDefaults()` and set fields by name. Positional field
factories and unkeyed struct literals are not supported.

### NewAadhaarDocumentOutputWithDefaults

`func NewAadhaarDocumentOutputWithDefaults() *AadhaarDocumentOutput`

NewAadhaarDocumentOutputWithDefaults instantiates a new AadhaarDocumentOutput object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAadhaarNumberLastFour

`func (o *AadhaarDocumentOutput) GetAadhaarNumberLastFour() string`

GetAadhaarNumberLastFour returns the AadhaarNumberLastFour field if non-nil, zero value otherwise.

### GetAadhaarNumberLastFourOk

`func (o *AadhaarDocumentOutput) GetAadhaarNumberLastFourOk() (*string, bool)`

GetAadhaarNumberLastFourOk returns a tuple with the AadhaarNumberLastFour field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAadhaarNumberLastFour

`func (o *AadhaarDocumentOutput) SetAadhaarNumberLastFour(v string)`

SetAadhaarNumberLastFour sets AadhaarNumberLastFour field to given value.

### HasAadhaarNumberLastFour

`func (o *AadhaarDocumentOutput) HasAadhaarNumberLastFour() bool`

HasAadhaarNumberLastFour returns a boolean if a field has been set.

### SetAadhaarNumberLastFourNil

`func (o *AadhaarDocumentOutput) SetAadhaarNumberLastFourNil(b bool)`

 SetAadhaarNumberLastFourNil sets the value for AadhaarNumberLastFour to be an explicit nil

### UnsetAadhaarNumberLastFour
`func (o *AadhaarDocumentOutput) UnsetAadhaarNumberLastFour()`

UnsetAadhaarNumberLastFour ensures that no value is present for AadhaarNumberLastFour, not even an explicit nil
### GetName

`func (o *AadhaarDocumentOutput) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *AadhaarDocumentOutput) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *AadhaarDocumentOutput) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *AadhaarDocumentOutput) HasName() bool`

HasName returns a boolean if a field has been set.

### SetNameNil

`func (o *AadhaarDocumentOutput) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *AadhaarDocumentOutput) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetDateOfBirth

`func (o *AadhaarDocumentOutput) GetDateOfBirth() string`

GetDateOfBirth returns the DateOfBirth field if non-nil, zero value otherwise.

### GetDateOfBirthOk

`func (o *AadhaarDocumentOutput) GetDateOfBirthOk() (*string, bool)`

GetDateOfBirthOk returns a tuple with the DateOfBirth field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDateOfBirth

`func (o *AadhaarDocumentOutput) SetDateOfBirth(v string)`

SetDateOfBirth sets DateOfBirth field to given value.

### HasDateOfBirth

`func (o *AadhaarDocumentOutput) HasDateOfBirth() bool`

HasDateOfBirth returns a boolean if a field has been set.

### SetDateOfBirthNil

`func (o *AadhaarDocumentOutput) SetDateOfBirthNil(b bool)`

 SetDateOfBirthNil sets the value for DateOfBirth to be an explicit nil

### UnsetDateOfBirth
`func (o *AadhaarDocumentOutput) UnsetDateOfBirth()`

UnsetDateOfBirth ensures that no value is present for DateOfBirth, not even an explicit nil
### GetGender

`func (o *AadhaarDocumentOutput) GetGender() string`

GetGender returns the Gender field if non-nil, zero value otherwise.

### GetGenderOk

`func (o *AadhaarDocumentOutput) GetGenderOk() (*string, bool)`

GetGenderOk returns a tuple with the Gender field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGender

`func (o *AadhaarDocumentOutput) SetGender(v string)`

SetGender sets Gender field to given value.

### HasGender

`func (o *AadhaarDocumentOutput) HasGender() bool`

HasGender returns a boolean if a field has been set.

### SetGenderNil

`func (o *AadhaarDocumentOutput) SetGenderNil(b bool)`

 SetGenderNil sets the value for Gender to be an explicit nil

### UnsetGender
`func (o *AadhaarDocumentOutput) UnsetGender()`

UnsetGender ensures that no value is present for Gender, not even an explicit nil
### GetAddress

`func (o *AadhaarDocumentOutput) GetAddress() AadhaarAddress`

GetAddress returns the Address field if non-nil, zero value otherwise.

### GetAddressOk

`func (o *AadhaarDocumentOutput) GetAddressOk() (*AadhaarAddress, bool)`

GetAddressOk returns a tuple with the Address field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddress

`func (o *AadhaarDocumentOutput) SetAddress(v AadhaarAddress)`

SetAddress sets Address field to given value.

### HasAddress

`func (o *AadhaarDocumentOutput) HasAddress() bool`

HasAddress returns a boolean if a field has been set.

### SetAddressNil

`func (o *AadhaarDocumentOutput) SetAddressNil(b bool)`

 SetAddressNil sets the value for Address to be an explicit nil

### UnsetAddress
`func (o *AadhaarDocumentOutput) UnsetAddress()`

UnsetAddress ensures that no value is present for Address, not even an explicit nil
### GetFullAddress

`func (o *AadhaarDocumentOutput) GetFullAddress() string`

GetFullAddress returns the FullAddress field if non-nil, zero value otherwise.

### GetFullAddressOk

`func (o *AadhaarDocumentOutput) GetFullAddressOk() (*string, bool)`

GetFullAddressOk returns a tuple with the FullAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFullAddress

`func (o *AadhaarDocumentOutput) SetFullAddress(v string)`

SetFullAddress sets FullAddress field to given value.

### HasFullAddress

`func (o *AadhaarDocumentOutput) HasFullAddress() bool`

HasFullAddress returns a boolean if a field has been set.

### SetFullAddressNil

`func (o *AadhaarDocumentOutput) SetFullAddressNil(b bool)`

 SetFullAddressNil sets the value for FullAddress to be an explicit nil

### UnsetFullAddress
`func (o *AadhaarDocumentOutput) UnsetFullAddress()`

UnsetFullAddress ensures that no value is present for FullAddress, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


