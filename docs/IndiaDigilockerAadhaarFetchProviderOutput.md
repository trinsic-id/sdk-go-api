# IndiaDigilockerAadhaarFetchProviderOutput

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Document** | Pointer to [**NullableAadhaarDocumentOutput**](AadhaarDocumentOutput.md) | The identity details extracted from the Aadhaar document. | [optional] 
**DocumentType** | Pointer to **NullableString** | The document type from which the identity data was retrieved. | [optional] 
**Timestamp** | Pointer to **NullableTime** | The timestamp when the signed document was generated and verified. | [optional] 
**TimeToLive** | Pointer to **NullableTime** | The validity expiration timestamp for the verification document. | [optional] 
**AadhaarNumberLastFour** | Pointer to **NullableString** | The Aadhaar number (UID) value for the individual.              This is only the last four digits of the Aadhaar number. | [optional] 
**Claims** | Pointer to [**NullableAadhaarClaims**](AadhaarClaims.md) | The claims extracted from the Aadhaar document. | [optional] 
**LocalizedClaims** | Pointer to [**NullableAadhaarLocalizedClaims**](AadhaarLocalizedClaims.md) | The localized claims extracted from the Aadhaar document. | [optional] 
**DocumentSignatureValidated** | Pointer to **NullableBool** | Whether our own validation of the Aadhaar document signature and certificate chain succeeded.              When the signed document (e.g. Digilocker XML) is available, we validate it using the standard CCA/SafeScrypt chain. When the document is not returned, the signature cannot be validated and this is false. Some providers also supply a separate DSC validation indicator in the webhook payload; that is independent of this flag, which reflects only our validation. | [optional] 
**Details** | Pointer to [**NullableAadhaarDocumentOutput**](AadhaarDocumentOutput.md) | The complete address and original gender returned with the Aadhaar details. | [optional] 
**DigilockerId** | Pointer to **NullableString** | DigiLocker&#39;s 36-character stable account identifier.              This identifier is deemed safe to use to reference the individual. *Note, the format is not guaranteed to be a UUID. | [optional] 
**IssuerId** | Pointer to **NullableString** | The identifier for the issuer of the DigiLocker document. | [optional] 
**Issuer** | Pointer to **NullableString** | Issuer name for the DigiLocker document. | [optional] 
**MobilePhone** | Pointer to **NullableString** | The individual&#39;s mobile phone number from DigiLocker&#39;s account details. | [optional] 
**Scope** | Pointer to **[]string** | DigiLocker consent scopes that the individual actually consented to for this session. Included in provider output so customers can verify what was granted: the customer does not control these—the individual chooses scopes in the DigiLocker consent UI, and there is no way to pre-select or enforce them. This is a common source of error (e.g. the individual skips a scope), so surfacing the granted scopes lets customers confirm the session had the expected consent. | [optional] 

## Methods

### Named construction

Use a keyed struct literal (`IndiaDigilockerAadhaarFetchProviderOutput{FieldName: value}`), or call
`NewIndiaDigilockerAadhaarFetchProviderOutputWithDefaults()` and set fields by name. Positional field
factories and unkeyed struct literals are not supported.

### NewIndiaDigilockerAadhaarFetchProviderOutputWithDefaults

`func NewIndiaDigilockerAadhaarFetchProviderOutputWithDefaults() *IndiaDigilockerAadhaarFetchProviderOutput`

NewIndiaDigilockerAadhaarFetchProviderOutputWithDefaults instantiates a new IndiaDigilockerAadhaarFetchProviderOutput object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDocument

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) GetDocument() AadhaarDocumentOutput`

GetDocument returns the Document field if non-nil, zero value otherwise.

### GetDocumentOk

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) GetDocumentOk() (*AadhaarDocumentOutput, bool)`

GetDocumentOk returns a tuple with the Document field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDocument

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) SetDocument(v AadhaarDocumentOutput)`

SetDocument sets Document field to given value.

### HasDocument

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) HasDocument() bool`

HasDocument returns a boolean if a field has been set.

### SetDocumentNil

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) SetDocumentNil(b bool)`

 SetDocumentNil sets the value for Document to be an explicit nil

### UnsetDocument
`func (o *IndiaDigilockerAadhaarFetchProviderOutput) UnsetDocument()`

UnsetDocument ensures that no value is present for Document, not even an explicit nil
### GetDocumentType

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) GetDocumentType() string`

GetDocumentType returns the DocumentType field if non-nil, zero value otherwise.

### GetDocumentTypeOk

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) GetDocumentTypeOk() (*string, bool)`

GetDocumentTypeOk returns a tuple with the DocumentType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDocumentType

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) SetDocumentType(v string)`

SetDocumentType sets DocumentType field to given value.

### HasDocumentType

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) HasDocumentType() bool`

HasDocumentType returns a boolean if a field has been set.

### SetDocumentTypeNil

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) SetDocumentTypeNil(b bool)`

 SetDocumentTypeNil sets the value for DocumentType to be an explicit nil

### UnsetDocumentType
`func (o *IndiaDigilockerAadhaarFetchProviderOutput) UnsetDocumentType()`

UnsetDocumentType ensures that no value is present for DocumentType, not even an explicit nil
### GetTimestamp

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) GetTimestamp() time.Time`

GetTimestamp returns the Timestamp field if non-nil, zero value otherwise.

### GetTimestampOk

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) GetTimestampOk() (*time.Time, bool)`

GetTimestampOk returns a tuple with the Timestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimestamp

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) SetTimestamp(v time.Time)`

SetTimestamp sets Timestamp field to given value.

### HasTimestamp

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) HasTimestamp() bool`

HasTimestamp returns a boolean if a field has been set.

### SetTimestampNil

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) SetTimestampNil(b bool)`

 SetTimestampNil sets the value for Timestamp to be an explicit nil

### UnsetTimestamp
`func (o *IndiaDigilockerAadhaarFetchProviderOutput) UnsetTimestamp()`

UnsetTimestamp ensures that no value is present for Timestamp, not even an explicit nil
### GetTimeToLive

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) GetTimeToLive() time.Time`

GetTimeToLive returns the TimeToLive field if non-nil, zero value otherwise.

### GetTimeToLiveOk

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) GetTimeToLiveOk() (*time.Time, bool)`

GetTimeToLiveOk returns a tuple with the TimeToLive field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimeToLive

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) SetTimeToLive(v time.Time)`

SetTimeToLive sets TimeToLive field to given value.

### HasTimeToLive

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) HasTimeToLive() bool`

HasTimeToLive returns a boolean if a field has been set.

### SetTimeToLiveNil

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) SetTimeToLiveNil(b bool)`

 SetTimeToLiveNil sets the value for TimeToLive to be an explicit nil

### UnsetTimeToLive
`func (o *IndiaDigilockerAadhaarFetchProviderOutput) UnsetTimeToLive()`

UnsetTimeToLive ensures that no value is present for TimeToLive, not even an explicit nil
### GetAadhaarNumberLastFour

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) GetAadhaarNumberLastFour() string`

GetAadhaarNumberLastFour returns the AadhaarNumberLastFour field if non-nil, zero value otherwise.

### GetAadhaarNumberLastFourOk

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) GetAadhaarNumberLastFourOk() (*string, bool)`

GetAadhaarNumberLastFourOk returns a tuple with the AadhaarNumberLastFour field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAadhaarNumberLastFour

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) SetAadhaarNumberLastFour(v string)`

SetAadhaarNumberLastFour sets AadhaarNumberLastFour field to given value.

### HasAadhaarNumberLastFour

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) HasAadhaarNumberLastFour() bool`

HasAadhaarNumberLastFour returns a boolean if a field has been set.

### SetAadhaarNumberLastFourNil

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) SetAadhaarNumberLastFourNil(b bool)`

 SetAadhaarNumberLastFourNil sets the value for AadhaarNumberLastFour to be an explicit nil

### UnsetAadhaarNumberLastFour
`func (o *IndiaDigilockerAadhaarFetchProviderOutput) UnsetAadhaarNumberLastFour()`

UnsetAadhaarNumberLastFour ensures that no value is present for AadhaarNumberLastFour, not even an explicit nil
### GetClaims

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) GetClaims() AadhaarClaims`

GetClaims returns the Claims field if non-nil, zero value otherwise.

### GetClaimsOk

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) GetClaimsOk() (*AadhaarClaims, bool)`

GetClaimsOk returns a tuple with the Claims field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClaims

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) SetClaims(v AadhaarClaims)`

SetClaims sets Claims field to given value.

### HasClaims

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) HasClaims() bool`

HasClaims returns a boolean if a field has been set.

### SetClaimsNil

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) SetClaimsNil(b bool)`

 SetClaimsNil sets the value for Claims to be an explicit nil

### UnsetClaims
`func (o *IndiaDigilockerAadhaarFetchProviderOutput) UnsetClaims()`

UnsetClaims ensures that no value is present for Claims, not even an explicit nil
### GetLocalizedClaims

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) GetLocalizedClaims() AadhaarLocalizedClaims`

GetLocalizedClaims returns the LocalizedClaims field if non-nil, zero value otherwise.

### GetLocalizedClaimsOk

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) GetLocalizedClaimsOk() (*AadhaarLocalizedClaims, bool)`

GetLocalizedClaimsOk returns a tuple with the LocalizedClaims field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocalizedClaims

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) SetLocalizedClaims(v AadhaarLocalizedClaims)`

SetLocalizedClaims sets LocalizedClaims field to given value.

### HasLocalizedClaims

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) HasLocalizedClaims() bool`

HasLocalizedClaims returns a boolean if a field has been set.

### SetLocalizedClaimsNil

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) SetLocalizedClaimsNil(b bool)`

 SetLocalizedClaimsNil sets the value for LocalizedClaims to be an explicit nil

### UnsetLocalizedClaims
`func (o *IndiaDigilockerAadhaarFetchProviderOutput) UnsetLocalizedClaims()`

UnsetLocalizedClaims ensures that no value is present for LocalizedClaims, not even an explicit nil
### GetDocumentSignatureValidated

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) GetDocumentSignatureValidated() bool`

GetDocumentSignatureValidated returns the DocumentSignatureValidated field if non-nil, zero value otherwise.

### GetDocumentSignatureValidatedOk

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) GetDocumentSignatureValidatedOk() (*bool, bool)`

GetDocumentSignatureValidatedOk returns a tuple with the DocumentSignatureValidated field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDocumentSignatureValidated

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) SetDocumentSignatureValidated(v bool)`

SetDocumentSignatureValidated sets DocumentSignatureValidated field to given value.

### HasDocumentSignatureValidated

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) HasDocumentSignatureValidated() bool`

HasDocumentSignatureValidated returns a boolean if a field has been set.

### SetDocumentSignatureValidatedNil

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) SetDocumentSignatureValidatedNil(b bool)`

 SetDocumentSignatureValidatedNil sets the value for DocumentSignatureValidated to be an explicit nil

### UnsetDocumentSignatureValidated
`func (o *IndiaDigilockerAadhaarFetchProviderOutput) UnsetDocumentSignatureValidated()`

UnsetDocumentSignatureValidated ensures that no value is present for DocumentSignatureValidated, not even an explicit nil
### GetDetails

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) GetDetails() AadhaarDocumentOutput`

GetDetails returns the Details field if non-nil, zero value otherwise.

### GetDetailsOk

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) GetDetailsOk() (*AadhaarDocumentOutput, bool)`

GetDetailsOk returns a tuple with the Details field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDetails

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) SetDetails(v AadhaarDocumentOutput)`

SetDetails sets Details field to given value.

### HasDetails

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) HasDetails() bool`

HasDetails returns a boolean if a field has been set.

### SetDetailsNil

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) SetDetailsNil(b bool)`

 SetDetailsNil sets the value for Details to be an explicit nil

### UnsetDetails
`func (o *IndiaDigilockerAadhaarFetchProviderOutput) UnsetDetails()`

UnsetDetails ensures that no value is present for Details, not even an explicit nil
### GetDigilockerId

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) GetDigilockerId() string`

GetDigilockerId returns the DigilockerId field if non-nil, zero value otherwise.

### GetDigilockerIdOk

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) GetDigilockerIdOk() (*string, bool)`

GetDigilockerIdOk returns a tuple with the DigilockerId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDigilockerId

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) SetDigilockerId(v string)`

SetDigilockerId sets DigilockerId field to given value.

### HasDigilockerId

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) HasDigilockerId() bool`

HasDigilockerId returns a boolean if a field has been set.

### SetDigilockerIdNil

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) SetDigilockerIdNil(b bool)`

 SetDigilockerIdNil sets the value for DigilockerId to be an explicit nil

### UnsetDigilockerId
`func (o *IndiaDigilockerAadhaarFetchProviderOutput) UnsetDigilockerId()`

UnsetDigilockerId ensures that no value is present for DigilockerId, not even an explicit nil
### GetIssuerId

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) GetIssuerId() string`

GetIssuerId returns the IssuerId field if non-nil, zero value otherwise.

### GetIssuerIdOk

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) GetIssuerIdOk() (*string, bool)`

GetIssuerIdOk returns a tuple with the IssuerId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIssuerId

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) SetIssuerId(v string)`

SetIssuerId sets IssuerId field to given value.

### HasIssuerId

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) HasIssuerId() bool`

HasIssuerId returns a boolean if a field has been set.

### SetIssuerIdNil

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) SetIssuerIdNil(b bool)`

 SetIssuerIdNil sets the value for IssuerId to be an explicit nil

### UnsetIssuerId
`func (o *IndiaDigilockerAadhaarFetchProviderOutput) UnsetIssuerId()`

UnsetIssuerId ensures that no value is present for IssuerId, not even an explicit nil
### GetIssuer

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) GetIssuer() string`

GetIssuer returns the Issuer field if non-nil, zero value otherwise.

### GetIssuerOk

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) GetIssuerOk() (*string, bool)`

GetIssuerOk returns a tuple with the Issuer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIssuer

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) SetIssuer(v string)`

SetIssuer sets Issuer field to given value.

### HasIssuer

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) HasIssuer() bool`

HasIssuer returns a boolean if a field has been set.

### SetIssuerNil

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) SetIssuerNil(b bool)`

 SetIssuerNil sets the value for Issuer to be an explicit nil

### UnsetIssuer
`func (o *IndiaDigilockerAadhaarFetchProviderOutput) UnsetIssuer()`

UnsetIssuer ensures that no value is present for Issuer, not even an explicit nil
### GetMobilePhone

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) GetMobilePhone() string`

GetMobilePhone returns the MobilePhone field if non-nil, zero value otherwise.

### GetMobilePhoneOk

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) GetMobilePhoneOk() (*string, bool)`

GetMobilePhoneOk returns a tuple with the MobilePhone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMobilePhone

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) SetMobilePhone(v string)`

SetMobilePhone sets MobilePhone field to given value.

### HasMobilePhone

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) HasMobilePhone() bool`

HasMobilePhone returns a boolean if a field has been set.

### SetMobilePhoneNil

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) SetMobilePhoneNil(b bool)`

 SetMobilePhoneNil sets the value for MobilePhone to be an explicit nil

### UnsetMobilePhone
`func (o *IndiaDigilockerAadhaarFetchProviderOutput) UnsetMobilePhone()`

UnsetMobilePhone ensures that no value is present for MobilePhone, not even an explicit nil
### GetScope

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) GetScope() []string`

GetScope returns the Scope field if non-nil, zero value otherwise.

### GetScopeOk

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) GetScopeOk() (*[]string, bool)`

GetScopeOk returns a tuple with the Scope field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScope

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) SetScope(v []string)`

SetScope sets Scope field to given value.

### HasScope

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) HasScope() bool`

HasScope returns a boolean if a field has been set.

### SetScopeNil

`func (o *IndiaDigilockerAadhaarFetchProviderOutput) SetScopeNil(b bool)`

 SetScopeNil sets the value for Scope to be an explicit nil

### UnsetScope
`func (o *IndiaDigilockerAadhaarFetchProviderOutput) UnsetScope()`

UnsetScope ensures that no value is present for Scope, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


