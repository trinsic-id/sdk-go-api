# CoteDIvoireNidLookup2ProviderOutput

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**IssuingCountry** | Pointer to **NullableString** | Country of the identity registry, as an ISO 3166-1 alpha-2 code. | [optional] 
**LookupIdNumber** | Pointer to **NullableString** | Primary identifier returned for the lookup; may identify the person or the document. | [optional] 
**FullName** | Pointer to **NullableString** | Full name as returned by ONECI (National Civil Registry and Identification Office). | [optional] 
**GivenName** | Pointer to **NullableString** | Given name of the ID holder as returned by ONECI (National Civil Registry and Identification Office). | [optional] 
**FamilyName** | Pointer to **NullableString** | Family name of the ID holder as returned by ONECI (National Civil Registry and Identification Office). | [optional] 
**DateOfBirth** | Pointer to **NullableString** | Date of birth as returned by ONECI (National Civil Registry and Identification Office). | [optional] 
**Sex** | Pointer to **NullableString** | Sex of the ID holder as returned by ONECI (National Civil Registry and Identification Office). Possible values: - Male - Female | [optional] 
**Nationality** | Pointer to **NullableString** | Nationality as ISO 3166-1 alpha-2 country code (e.g. \&quot;CI\&quot; for Côte d&#39;Ivoire). | [optional] 
**Address** | Pointer to **NullableString** | Address as returned from ONECI (National Civil Registry and Identification Office). Format is LOCALITY,COMMUNE: the locality (village, neighborhood, or sous-quartier) followed by the commune. Not a full street address. | [optional] 
**DocumentNumber** | Pointer to **NullableString** | The document&#39;s own identifier (printed on the card; often labeled \&quot;Immatriculation\&quot; on older cards or \&quot;Numéro CNI\&quot; in post-2020 cards). On older cards this is usually one letter followed by 10 digits. On new cards it appears as 1 or 2 leading letters plus 9 digits. | [optional] 
**NationalIdNumber** | Pointer to **NullableString** | The NNI (Numéro National d&#39;Identification): the person&#39;s 11-digit national ID, printed on the back of the new national id card and assigned by ONECI. It is always exactly 11 digits with no letters, and is semi-random, non-repetitive, and does not encode any extra data, such as date of birth, gender, or other readable attributes. | [optional] 

## Methods

### Named construction

Use a keyed struct literal (`CoteDIvoireNidLookup2ProviderOutput{FieldName: value}`), or call
`NewCoteDIvoireNidLookup2ProviderOutputWithDefaults()` and set fields by name. Positional field
factories and unkeyed struct literals are not supported.

### NewCoteDIvoireNidLookup2ProviderOutputWithDefaults

`func NewCoteDIvoireNidLookup2ProviderOutputWithDefaults() *CoteDIvoireNidLookup2ProviderOutput`

NewCoteDIvoireNidLookup2ProviderOutputWithDefaults instantiates a new CoteDIvoireNidLookup2ProviderOutput object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetIssuingCountry

`func (o *CoteDIvoireNidLookup2ProviderOutput) GetIssuingCountry() string`

GetIssuingCountry returns the IssuingCountry field if non-nil, zero value otherwise.

### GetIssuingCountryOk

`func (o *CoteDIvoireNidLookup2ProviderOutput) GetIssuingCountryOk() (*string, bool)`

GetIssuingCountryOk returns a tuple with the IssuingCountry field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIssuingCountry

`func (o *CoteDIvoireNidLookup2ProviderOutput) SetIssuingCountry(v string)`

SetIssuingCountry sets IssuingCountry field to given value.

### HasIssuingCountry

`func (o *CoteDIvoireNidLookup2ProviderOutput) HasIssuingCountry() bool`

HasIssuingCountry returns a boolean if a field has been set.

### SetIssuingCountryNil

`func (o *CoteDIvoireNidLookup2ProviderOutput) SetIssuingCountryNil(b bool)`

 SetIssuingCountryNil sets the value for IssuingCountry to be an explicit nil

### UnsetIssuingCountry
`func (o *CoteDIvoireNidLookup2ProviderOutput) UnsetIssuingCountry()`

UnsetIssuingCountry ensures that no value is present for IssuingCountry, not even an explicit nil
### GetLookupIdNumber

`func (o *CoteDIvoireNidLookup2ProviderOutput) GetLookupIdNumber() string`

GetLookupIdNumber returns the LookupIdNumber field if non-nil, zero value otherwise.

### GetLookupIdNumberOk

`func (o *CoteDIvoireNidLookup2ProviderOutput) GetLookupIdNumberOk() (*string, bool)`

GetLookupIdNumberOk returns a tuple with the LookupIdNumber field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLookupIdNumber

`func (o *CoteDIvoireNidLookup2ProviderOutput) SetLookupIdNumber(v string)`

SetLookupIdNumber sets LookupIdNumber field to given value.

### HasLookupIdNumber

`func (o *CoteDIvoireNidLookup2ProviderOutput) HasLookupIdNumber() bool`

HasLookupIdNumber returns a boolean if a field has been set.

### SetLookupIdNumberNil

`func (o *CoteDIvoireNidLookup2ProviderOutput) SetLookupIdNumberNil(b bool)`

 SetLookupIdNumberNil sets the value for LookupIdNumber to be an explicit nil

### UnsetLookupIdNumber
`func (o *CoteDIvoireNidLookup2ProviderOutput) UnsetLookupIdNumber()`

UnsetLookupIdNumber ensures that no value is present for LookupIdNumber, not even an explicit nil
### GetFullName

`func (o *CoteDIvoireNidLookup2ProviderOutput) GetFullName() string`

GetFullName returns the FullName field if non-nil, zero value otherwise.

### GetFullNameOk

`func (o *CoteDIvoireNidLookup2ProviderOutput) GetFullNameOk() (*string, bool)`

GetFullNameOk returns a tuple with the FullName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFullName

`func (o *CoteDIvoireNidLookup2ProviderOutput) SetFullName(v string)`

SetFullName sets FullName field to given value.

### HasFullName

`func (o *CoteDIvoireNidLookup2ProviderOutput) HasFullName() bool`

HasFullName returns a boolean if a field has been set.

### SetFullNameNil

`func (o *CoteDIvoireNidLookup2ProviderOutput) SetFullNameNil(b bool)`

 SetFullNameNil sets the value for FullName to be an explicit nil

### UnsetFullName
`func (o *CoteDIvoireNidLookup2ProviderOutput) UnsetFullName()`

UnsetFullName ensures that no value is present for FullName, not even an explicit nil
### GetGivenName

`func (o *CoteDIvoireNidLookup2ProviderOutput) GetGivenName() string`

GetGivenName returns the GivenName field if non-nil, zero value otherwise.

### GetGivenNameOk

`func (o *CoteDIvoireNidLookup2ProviderOutput) GetGivenNameOk() (*string, bool)`

GetGivenNameOk returns a tuple with the GivenName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGivenName

`func (o *CoteDIvoireNidLookup2ProviderOutput) SetGivenName(v string)`

SetGivenName sets GivenName field to given value.

### HasGivenName

`func (o *CoteDIvoireNidLookup2ProviderOutput) HasGivenName() bool`

HasGivenName returns a boolean if a field has been set.

### SetGivenNameNil

`func (o *CoteDIvoireNidLookup2ProviderOutput) SetGivenNameNil(b bool)`

 SetGivenNameNil sets the value for GivenName to be an explicit nil

### UnsetGivenName
`func (o *CoteDIvoireNidLookup2ProviderOutput) UnsetGivenName()`

UnsetGivenName ensures that no value is present for GivenName, not even an explicit nil
### GetFamilyName

`func (o *CoteDIvoireNidLookup2ProviderOutput) GetFamilyName() string`

GetFamilyName returns the FamilyName field if non-nil, zero value otherwise.

### GetFamilyNameOk

`func (o *CoteDIvoireNidLookup2ProviderOutput) GetFamilyNameOk() (*string, bool)`

GetFamilyNameOk returns a tuple with the FamilyName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFamilyName

`func (o *CoteDIvoireNidLookup2ProviderOutput) SetFamilyName(v string)`

SetFamilyName sets FamilyName field to given value.

### HasFamilyName

`func (o *CoteDIvoireNidLookup2ProviderOutput) HasFamilyName() bool`

HasFamilyName returns a boolean if a field has been set.

### SetFamilyNameNil

`func (o *CoteDIvoireNidLookup2ProviderOutput) SetFamilyNameNil(b bool)`

 SetFamilyNameNil sets the value for FamilyName to be an explicit nil

### UnsetFamilyName
`func (o *CoteDIvoireNidLookup2ProviderOutput) UnsetFamilyName()`

UnsetFamilyName ensures that no value is present for FamilyName, not even an explicit nil
### GetDateOfBirth

`func (o *CoteDIvoireNidLookup2ProviderOutput) GetDateOfBirth() string`

GetDateOfBirth returns the DateOfBirth field if non-nil, zero value otherwise.

### GetDateOfBirthOk

`func (o *CoteDIvoireNidLookup2ProviderOutput) GetDateOfBirthOk() (*string, bool)`

GetDateOfBirthOk returns a tuple with the DateOfBirth field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDateOfBirth

`func (o *CoteDIvoireNidLookup2ProviderOutput) SetDateOfBirth(v string)`

SetDateOfBirth sets DateOfBirth field to given value.

### HasDateOfBirth

`func (o *CoteDIvoireNidLookup2ProviderOutput) HasDateOfBirth() bool`

HasDateOfBirth returns a boolean if a field has been set.

### SetDateOfBirthNil

`func (o *CoteDIvoireNidLookup2ProviderOutput) SetDateOfBirthNil(b bool)`

 SetDateOfBirthNil sets the value for DateOfBirth to be an explicit nil

### UnsetDateOfBirth
`func (o *CoteDIvoireNidLookup2ProviderOutput) UnsetDateOfBirth()`

UnsetDateOfBirth ensures that no value is present for DateOfBirth, not even an explicit nil
### GetSex

`func (o *CoteDIvoireNidLookup2ProviderOutput) GetSex() string`

GetSex returns the Sex field if non-nil, zero value otherwise.

### GetSexOk

`func (o *CoteDIvoireNidLookup2ProviderOutput) GetSexOk() (*string, bool)`

GetSexOk returns a tuple with the Sex field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSex

`func (o *CoteDIvoireNidLookup2ProviderOutput) SetSex(v string)`

SetSex sets Sex field to given value.

### HasSex

`func (o *CoteDIvoireNidLookup2ProviderOutput) HasSex() bool`

HasSex returns a boolean if a field has been set.

### SetSexNil

`func (o *CoteDIvoireNidLookup2ProviderOutput) SetSexNil(b bool)`

 SetSexNil sets the value for Sex to be an explicit nil

### UnsetSex
`func (o *CoteDIvoireNidLookup2ProviderOutput) UnsetSex()`

UnsetSex ensures that no value is present for Sex, not even an explicit nil
### GetNationality

`func (o *CoteDIvoireNidLookup2ProviderOutput) GetNationality() string`

GetNationality returns the Nationality field if non-nil, zero value otherwise.

### GetNationalityOk

`func (o *CoteDIvoireNidLookup2ProviderOutput) GetNationalityOk() (*string, bool)`

GetNationalityOk returns a tuple with the Nationality field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNationality

`func (o *CoteDIvoireNidLookup2ProviderOutput) SetNationality(v string)`

SetNationality sets Nationality field to given value.

### HasNationality

`func (o *CoteDIvoireNidLookup2ProviderOutput) HasNationality() bool`

HasNationality returns a boolean if a field has been set.

### SetNationalityNil

`func (o *CoteDIvoireNidLookup2ProviderOutput) SetNationalityNil(b bool)`

 SetNationalityNil sets the value for Nationality to be an explicit nil

### UnsetNationality
`func (o *CoteDIvoireNidLookup2ProviderOutput) UnsetNationality()`

UnsetNationality ensures that no value is present for Nationality, not even an explicit nil
### GetAddress

`func (o *CoteDIvoireNidLookup2ProviderOutput) GetAddress() string`

GetAddress returns the Address field if non-nil, zero value otherwise.

### GetAddressOk

`func (o *CoteDIvoireNidLookup2ProviderOutput) GetAddressOk() (*string, bool)`

GetAddressOk returns a tuple with the Address field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddress

`func (o *CoteDIvoireNidLookup2ProviderOutput) SetAddress(v string)`

SetAddress sets Address field to given value.

### HasAddress

`func (o *CoteDIvoireNidLookup2ProviderOutput) HasAddress() bool`

HasAddress returns a boolean if a field has been set.

### SetAddressNil

`func (o *CoteDIvoireNidLookup2ProviderOutput) SetAddressNil(b bool)`

 SetAddressNil sets the value for Address to be an explicit nil

### UnsetAddress
`func (o *CoteDIvoireNidLookup2ProviderOutput) UnsetAddress()`

UnsetAddress ensures that no value is present for Address, not even an explicit nil
### GetDocumentNumber

`func (o *CoteDIvoireNidLookup2ProviderOutput) GetDocumentNumber() string`

GetDocumentNumber returns the DocumentNumber field if non-nil, zero value otherwise.

### GetDocumentNumberOk

`func (o *CoteDIvoireNidLookup2ProviderOutput) GetDocumentNumberOk() (*string, bool)`

GetDocumentNumberOk returns a tuple with the DocumentNumber field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDocumentNumber

`func (o *CoteDIvoireNidLookup2ProviderOutput) SetDocumentNumber(v string)`

SetDocumentNumber sets DocumentNumber field to given value.

### HasDocumentNumber

`func (o *CoteDIvoireNidLookup2ProviderOutput) HasDocumentNumber() bool`

HasDocumentNumber returns a boolean if a field has been set.

### SetDocumentNumberNil

`func (o *CoteDIvoireNidLookup2ProviderOutput) SetDocumentNumberNil(b bool)`

 SetDocumentNumberNil sets the value for DocumentNumber to be an explicit nil

### UnsetDocumentNumber
`func (o *CoteDIvoireNidLookup2ProviderOutput) UnsetDocumentNumber()`

UnsetDocumentNumber ensures that no value is present for DocumentNumber, not even an explicit nil
### GetNationalIdNumber

`func (o *CoteDIvoireNidLookup2ProviderOutput) GetNationalIdNumber() string`

GetNationalIdNumber returns the NationalIdNumber field if non-nil, zero value otherwise.

### GetNationalIdNumberOk

`func (o *CoteDIvoireNidLookup2ProviderOutput) GetNationalIdNumberOk() (*string, bool)`

GetNationalIdNumberOk returns a tuple with the NationalIdNumber field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNationalIdNumber

`func (o *CoteDIvoireNidLookup2ProviderOutput) SetNationalIdNumber(v string)`

SetNationalIdNumber sets NationalIdNumber field to given value.

### HasNationalIdNumber

`func (o *CoteDIvoireNidLookup2ProviderOutput) HasNationalIdNumber() bool`

HasNationalIdNumber returns a boolean if a field has been set.

### SetNationalIdNumberNil

`func (o *CoteDIvoireNidLookup2ProviderOutput) SetNationalIdNumberNil(b bool)`

 SetNationalIdNumberNil sets the value for NationalIdNumber to be an explicit nil

### UnsetNationalIdNumber
`func (o *CoteDIvoireNidLookup2ProviderOutput) UnsetNationalIdNumber()`

UnsetNationalIdNumber ensures that no value is present for NationalIdNumber, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


