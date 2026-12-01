# KoreaTelcoMatchProviderOutput

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**FullName** | Pointer to **NullableString** | The full legal name submitted for the successful carrier match. | [optional] 
**DateOfBirth** | Pointer to **NullableString** | The date of birth submitted for the successful carrier match, in YYYY-MM-DD format. | [optional] 
**Sex** | Pointer to **NullableString** | The sex submitted for the successful carrier match.              Known values: Male, Female. | [optional] 
**PhoneNumber** | Pointer to **NullableString** | The phone number submitted for the carrier match. | [optional] 
**TeleType** | Pointer to **NullableString** | The mobile carrier used for the match.              Supported values: Lgu, Skt, Kt. | [optional] 
**ResultCode** | Pointer to **NullableString** | The carrier match result code.              Common result codes: - \&quot;0000\&quot;: Successful match - \&quot;0001\&quot;: Failed - Verification Information Mismatch (General) - \&quot;0002\&quot;: Failed - Unable to Verify Phone Number - \&quot;0004\&quot;: Failed - Date of Birth Verification Error - \&quot;0005\&quot;: Failed - Gender Verification Error - \&quot;0006\&quot;: Failed - Name Verification Error - \&quot;0009\&quot;: Failed - Device OS Mismatch | [optional] 

## Methods

### Named construction

Use a keyed struct literal (`KoreaTelcoMatchProviderOutput{FieldName: value}`), or call
`NewKoreaTelcoMatchProviderOutputWithDefaults()` and set fields by name. Positional field
factories and unkeyed struct literals are not supported.

### NewKoreaTelcoMatchProviderOutputWithDefaults

`func NewKoreaTelcoMatchProviderOutputWithDefaults() *KoreaTelcoMatchProviderOutput`

NewKoreaTelcoMatchProviderOutputWithDefaults instantiates a new KoreaTelcoMatchProviderOutput object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFullName

`func (o *KoreaTelcoMatchProviderOutput) GetFullName() string`

GetFullName returns the FullName field if non-nil, zero value otherwise.

### GetFullNameOk

`func (o *KoreaTelcoMatchProviderOutput) GetFullNameOk() (*string, bool)`

GetFullNameOk returns a tuple with the FullName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFullName

`func (o *KoreaTelcoMatchProviderOutput) SetFullName(v string)`

SetFullName sets FullName field to given value.

### HasFullName

`func (o *KoreaTelcoMatchProviderOutput) HasFullName() bool`

HasFullName returns a boolean if a field has been set.

### SetFullNameNil

`func (o *KoreaTelcoMatchProviderOutput) SetFullNameNil(b bool)`

 SetFullNameNil sets the value for FullName to be an explicit nil

### UnsetFullName
`func (o *KoreaTelcoMatchProviderOutput) UnsetFullName()`

UnsetFullName ensures that no value is present for FullName, not even an explicit nil
### GetDateOfBirth

`func (o *KoreaTelcoMatchProviderOutput) GetDateOfBirth() string`

GetDateOfBirth returns the DateOfBirth field if non-nil, zero value otherwise.

### GetDateOfBirthOk

`func (o *KoreaTelcoMatchProviderOutput) GetDateOfBirthOk() (*string, bool)`

GetDateOfBirthOk returns a tuple with the DateOfBirth field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDateOfBirth

`func (o *KoreaTelcoMatchProviderOutput) SetDateOfBirth(v string)`

SetDateOfBirth sets DateOfBirth field to given value.

### HasDateOfBirth

`func (o *KoreaTelcoMatchProviderOutput) HasDateOfBirth() bool`

HasDateOfBirth returns a boolean if a field has been set.

### SetDateOfBirthNil

`func (o *KoreaTelcoMatchProviderOutput) SetDateOfBirthNil(b bool)`

 SetDateOfBirthNil sets the value for DateOfBirth to be an explicit nil

### UnsetDateOfBirth
`func (o *KoreaTelcoMatchProviderOutput) UnsetDateOfBirth()`

UnsetDateOfBirth ensures that no value is present for DateOfBirth, not even an explicit nil
### GetSex

`func (o *KoreaTelcoMatchProviderOutput) GetSex() string`

GetSex returns the Sex field if non-nil, zero value otherwise.

### GetSexOk

`func (o *KoreaTelcoMatchProviderOutput) GetSexOk() (*string, bool)`

GetSexOk returns a tuple with the Sex field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSex

`func (o *KoreaTelcoMatchProviderOutput) SetSex(v string)`

SetSex sets Sex field to given value.

### HasSex

`func (o *KoreaTelcoMatchProviderOutput) HasSex() bool`

HasSex returns a boolean if a field has been set.

### SetSexNil

`func (o *KoreaTelcoMatchProviderOutput) SetSexNil(b bool)`

 SetSexNil sets the value for Sex to be an explicit nil

### UnsetSex
`func (o *KoreaTelcoMatchProviderOutput) UnsetSex()`

UnsetSex ensures that no value is present for Sex, not even an explicit nil
### GetPhoneNumber

`func (o *KoreaTelcoMatchProviderOutput) GetPhoneNumber() string`

GetPhoneNumber returns the PhoneNumber field if non-nil, zero value otherwise.

### GetPhoneNumberOk

`func (o *KoreaTelcoMatchProviderOutput) GetPhoneNumberOk() (*string, bool)`

GetPhoneNumberOk returns a tuple with the PhoneNumber field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPhoneNumber

`func (o *KoreaTelcoMatchProviderOutput) SetPhoneNumber(v string)`

SetPhoneNumber sets PhoneNumber field to given value.

### HasPhoneNumber

`func (o *KoreaTelcoMatchProviderOutput) HasPhoneNumber() bool`

HasPhoneNumber returns a boolean if a field has been set.

### SetPhoneNumberNil

`func (o *KoreaTelcoMatchProviderOutput) SetPhoneNumberNil(b bool)`

 SetPhoneNumberNil sets the value for PhoneNumber to be an explicit nil

### UnsetPhoneNumber
`func (o *KoreaTelcoMatchProviderOutput) UnsetPhoneNumber()`

UnsetPhoneNumber ensures that no value is present for PhoneNumber, not even an explicit nil
### GetTeleType

`func (o *KoreaTelcoMatchProviderOutput) GetTeleType() string`

GetTeleType returns the TeleType field if non-nil, zero value otherwise.

### GetTeleTypeOk

`func (o *KoreaTelcoMatchProviderOutput) GetTeleTypeOk() (*string, bool)`

GetTeleTypeOk returns a tuple with the TeleType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTeleType

`func (o *KoreaTelcoMatchProviderOutput) SetTeleType(v string)`

SetTeleType sets TeleType field to given value.

### HasTeleType

`func (o *KoreaTelcoMatchProviderOutput) HasTeleType() bool`

HasTeleType returns a boolean if a field has been set.

### SetTeleTypeNil

`func (o *KoreaTelcoMatchProviderOutput) SetTeleTypeNil(b bool)`

 SetTeleTypeNil sets the value for TeleType to be an explicit nil

### UnsetTeleType
`func (o *KoreaTelcoMatchProviderOutput) UnsetTeleType()`

UnsetTeleType ensures that no value is present for TeleType, not even an explicit nil
### GetResultCode

`func (o *KoreaTelcoMatchProviderOutput) GetResultCode() string`

GetResultCode returns the ResultCode field if non-nil, zero value otherwise.

### GetResultCodeOk

`func (o *KoreaTelcoMatchProviderOutput) GetResultCodeOk() (*string, bool)`

GetResultCodeOk returns a tuple with the ResultCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResultCode

`func (o *KoreaTelcoMatchProviderOutput) SetResultCode(v string)`

SetResultCode sets ResultCode field to given value.

### HasResultCode

`func (o *KoreaTelcoMatchProviderOutput) HasResultCode() bool`

HasResultCode returns a boolean if a field has been set.

### SetResultCodeNil

`func (o *KoreaTelcoMatchProviderOutput) SetResultCodeNil(b bool)`

 SetResultCodeNil sets the value for ResultCode to be an explicit nil

### UnsetResultCode
`func (o *KoreaTelcoMatchProviderOutput) UnsetResultCode()`

UnsetResultCode ensures that no value is present for ResultCode, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


