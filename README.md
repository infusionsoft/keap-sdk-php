# core-v2-client

Keap Public API Documentation

For more information, please visit [https://developer.keap.com/docs/resources/support]([https://developer.keap.com/get-support](https://developer.keap.com/docs/resources/support)).

## Installation & Usage

### Requirements

PHP 8.3 and later.

### Composer

To install the bindings via [Composer](https://getcomposer.org/), add the following to `composer.json`:

```json
{
  "repositories": [
    {
      "type": "vcs",
      "url": "https://github.com/infusionsoft/keap-sdk-php.git"
    }
  ],
  "require": {
    "keap/keap-sdk": "*@dev"
  }
}
```

Then run `composer install`

### Manual Installation

Download the files and include `autoload.php`:

```php
<?php
require_once('/path/to/core-v2-client/vendor/autoload.php');
```

## Getting Started

Please follow the [installation procedure](#installation--usage) and then run the following:

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



// Configure OAuth2 access token for authorization: oauth2
$config = Keap\Core\V2\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');

$apiInstance = new Keap\Core\V2\Api\AffiliateApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_affiliate_request = new \Keap\Core\V2\Model\CreateAffiliateRequest(); // \Keap\Core\V2\Model\CreateAffiliateRequest

try {
    $result = $apiInstance->addAffiliate($create_affiliate_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AffiliateApi->addAffiliate: ', $e->getMessage(), PHP_EOL;
}

```

## API Endpoints

All URIs are relative to *https://api.keap.com/crm*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*AffiliateApi* | [**addAffiliate**](docs/Api/AffiliateApi.md#addaffiliate) | **POST** /rest/v2/affiliates | Create an Affiliate
*AffiliateApi* | [**addAffiliateToProgram**](docs/Api/AffiliateApi.md#addaffiliatetoprogram) | **POST** /rest/v2/affiliates/{id}:assignToProgram | Assign Affiliate to Commission program
*AffiliateApi* | [**addCommissionProgram**](docs/Api/AffiliateApi.md#addcommissionprogram) | **POST** /rest/v2/affiliates/commissionPrograms | Create an Affiliate Commission Program
*AffiliateApi* | [**addCommissionProgramResource**](docs/Api/AffiliateApi.md#addcommissionprogramresource) | **POST** /rest/v2/affiliates/commissionPrograms/resources | Create Commission Program Resource
*AffiliateApi* | [**assignProductCommissionProgram**](docs/Api/AffiliateApi.md#assignproductcommissionprogram) | **POST** /rest/v2/affiliates/commissionPrograms/productCommissionPrograms/{commission_program_id} | Assign a Product Commission Program
*AffiliateApi* | [**assignSubscriptionCommissionProgram**](docs/Api/AffiliateApi.md#assignsubscriptioncommissionprogram) | **POST** /rest/v2/affiliates/commissionPrograms/subscriptionCommissionPrograms/{commission_program_id} | Assign a Subscription Commission Program
*AffiliateApi* | [**createAffiliateCustomField**](docs/Api/AffiliateApi.md#createaffiliatecustomfield) | **POST** /rest/v2/affiliates/model/customFields | Create an Affiliate Custom Field
*AffiliateApi* | [**createAffiliateCustomFieldGroup**](docs/Api/AffiliateApi.md#createaffiliatecustomfieldgroup) | **POST** /rest/v2/affiliates/model/customFields/groups | Create an Affiliate Custom Field Group
*AffiliateApi* | [**createAffiliateCustomFieldTab**](docs/Api/AffiliateApi.md#createaffiliatecustomfieldtab) | **POST** /rest/v2/affiliates/model/customFields/tabs | Create an Affiliate Custom Field Tab
*AffiliateApi* | [**createDefaultCommissionProgram**](docs/Api/AffiliateApi.md#createdefaultcommissionprogram) | **POST** /rest/v2/affiliates/commissionPrograms/defaultCommissionPrograms/{commission_program_id} | Create a Default Commission Program
*AffiliateApi* | [**createRedirectLink**](docs/Api/AffiliateApi.md#createredirectlink) | **POST** /rest/v2/affiliates/redirects | Create an Affiliate Link
*AffiliateApi* | [**deleteAffiliate**](docs/Api/AffiliateApi.md#deleteaffiliate) | **DELETE** /rest/v2/affiliates/{id} | Delete Affiliate
*AffiliateApi* | [**deleteAffiliateCommissionProgram**](docs/Api/AffiliateApi.md#deleteaffiliatecommissionprogram) | **DELETE** /rest/v2/affiliates/commissionPrograms/{commission_program_id} | Delete a Commission Program
*AffiliateApi* | [**deleteAffiliateCustomField**](docs/Api/AffiliateApi.md#deleteaffiliatecustomfield) | **DELETE** /rest/v2/affiliates/model/customFields/{custom_field_id} | Delete a Custom Field
*AffiliateApi* | [**deleteAffiliateCustomFieldGroup**](docs/Api/AffiliateApi.md#deleteaffiliatecustomfieldgroup) | **DELETE** /rest/v2/affiliates/model/customFields/groups/{group_id} | Delete an Affiliate Custom Field Group
*AffiliateApi* | [**deleteAffiliateCustomFieldTab**](docs/Api/AffiliateApi.md#deleteaffiliatecustomfieldtab) | **DELETE** /rest/v2/affiliates/model/customFields/tabs/{tab_id} | Delete an Affiliate Custom Field Tab
*AffiliateApi* | [**deleteCommissionProgramResource**](docs/Api/AffiliateApi.md#deletecommissionprogramresource) | **DELETE** /rest/v2/affiliates/commissionPrograms/resources/{resource_id} | Remove Commission Program Resource
*AffiliateApi* | [**deleteRedirectLink**](docs/Api/AffiliateApi.md#deleteredirectlink) | **DELETE** /rest/v2/affiliates/redirects/{redirect_id} | Delete an Affiliate Link
*AffiliateApi* | [**getAffiliate**](docs/Api/AffiliateApi.md#getaffiliate) | **GET** /rest/v2/affiliates/{id} | Retrieve an Affiliate
*AffiliateApi* | [**getAffiliateCommissionTotal**](docs/Api/AffiliateApi.md#getaffiliatecommissiontotal) | **GET** /rest/v2/affiliates/{affiliate_id}/commissionTotal | Retrieve Affiliate Commission Earned and View LedgerURl for portal
*AffiliateApi* | [**getAffiliateCommissions**](docs/Api/AffiliateApi.md#getaffiliatecommissions) | **GET** /rest/v2/affiliates/{affiliate_id}:commissions | Retrieve Affiliate Commissions
*AffiliateApi* | [**getAffiliateCustomFieldGroup**](docs/Api/AffiliateApi.md#getaffiliatecustomfieldgroup) | **GET** /rest/v2/affiliates/model/customFields/groups/{group_id} | Retrieve an Affiliate Custom Field Group
*AffiliateApi* | [**getAffiliateCustomFieldTab**](docs/Api/AffiliateApi.md#getaffiliatecustomfieldtab) | **GET** /rest/v2/affiliates/model/customFields/tabs/{tab_id} | Retrieve an Affiliate Custom Field Tab
*AffiliateApi* | [**getAffiliateCustomFields**](docs/Api/AffiliateApi.md#getaffiliatecustomfields) | **GET** /rest/v2/affiliates/model | Retrieve Affiliate Model
*AffiliateApi* | [**getCommissionProgram**](docs/Api/AffiliateApi.md#getcommissionprogram) | **GET** /rest/v2/affiliates/commissionPrograms/{commission_program_id} | Retrieve a Commission Program
*AffiliateApi* | [**getRedirectLink**](docs/Api/AffiliateApi.md#getredirectlink) | **GET** /rest/v2/affiliates/redirects/{redirect_id} | Retrieve an Affiliate Link
*AffiliateApi* | [**getReferralsByAffiliateId**](docs/Api/AffiliateApi.md#getreferralsbyaffiliateid) | **GET** /rest/v2/affiliates/{affiliate_id}/referrals | Retrieve Affiliate Referrals
*AffiliateApi* | [**listAffiliate**](docs/Api/AffiliateApi.md#listaffiliate) | **GET** /rest/v2/affiliates | List Affiliates
*AffiliateApi* | [**listAffiliateCommissionPrograms**](docs/Api/AffiliateApi.md#listaffiliatecommissionprograms) | **GET** /rest/v2/affiliates/commissionPrograms | List Affiliate Commission Programs
*AffiliateApi* | [**listAffiliateCustomFieldGroups**](docs/Api/AffiliateApi.md#listaffiliatecustomfieldgroups) | **GET** /rest/v2/affiliates/model/customFields/groups | List Affiliate Custom Field Groups
*AffiliateApi* | [**listAffiliateCustomFieldTabs**](docs/Api/AffiliateApi.md#listaffiliatecustomfieldtabs) | **GET** /rest/v2/affiliates/model/customFields/tabs | List Affiliate Custom Field Tabs
*AffiliateApi* | [**listAffiliateLinks**](docs/Api/AffiliateApi.md#listaffiliatelinks) | **GET** /rest/v2/affiliates/redirects | List Affiliate Links
*AffiliateApi* | [**listAffiliatePayments**](docs/Api/AffiliateApi.md#listaffiliatepayments) | **GET** /rest/v2/affiliates/{affiliate_id}/payments | List Affiliate Payments
*AffiliateApi* | [**listCommissionProgramResources**](docs/Api/AffiliateApi.md#listcommissionprogramresources) | **GET** /rest/v2/affiliates/commissionPrograms/{commission_program_id}/resources | Retrieve Commission Program Resources
*AffiliateApi* | [**listSummaries**](docs/Api/AffiliateApi.md#listsummaries) | **GET** /rest/v2/affiliates/summaries | List Affiliate Summaries
*AffiliateApi* | [**removeAffiliateFromProgram**](docs/Api/AffiliateApi.md#removeaffiliatefromprogram) | **POST** /rest/v2/affiliates/{id}:removeFromProgram | Remove an Affiliate from a Commission Program
*AffiliateApi* | [**removeProductCommissionFromCommissions**](docs/Api/AffiliateApi.md#removeproductcommissionfromcommissions) | **POST** /rest/v2/affiliates/commissionPrograms/{commission_id}:removeProductCommission | Remove a Product from a Commission Program
*AffiliateApi* | [**removeSubscriptionPlanCommissionFromCommissions**](docs/Api/AffiliateApi.md#removesubscriptionplancommissionfromcommissions) | **POST** /rest/v2/affiliates/commissionPrograms/{commission_id}:removeSubscriptionCommission | Remove a Subscription from a Commission Program
*AffiliateApi* | [**updateAffiliate**](docs/Api/AffiliateApi.md#updateaffiliate) | **PATCH** /rest/v2/affiliates/{id} | Update an Affiliate
*AffiliateApi* | [**updateAffiliateCustomField**](docs/Api/AffiliateApi.md#updateaffiliatecustomfield) | **PATCH** /rest/v2/affiliates/model/customFields/{custom_field_id} | Update a Custom Field
*AffiliateApi* | [**updateAffiliateCustomFieldGroup**](docs/Api/AffiliateApi.md#updateaffiliatecustomfieldgroup) | **PATCH** /rest/v2/affiliates/model/customFields/groups/{group_id} | Update an Affiliate Custom Field Group
*AffiliateApi* | [**updateAffiliateCustomFieldTab**](docs/Api/AffiliateApi.md#updateaffiliatecustomfieldtab) | **PATCH** /rest/v2/affiliates/model/customFields/tabs/{tab_id} | Update an Affiliate Custom Field Tab
*AffiliateApi* | [**updateCommissionProgram**](docs/Api/AffiliateApi.md#updatecommissionprogram) | **PATCH** /rest/v2/affiliates/commissionPrograms/{commission_program_id} | Update an Affiliate Commission Program
*AffiliateApi* | [**updateCommissionProgramResource**](docs/Api/AffiliateApi.md#updatecommissionprogramresource) | **PATCH** /rest/v2/affiliates/commissionPrograms/resources/{resource_id} | Update Commission Program Resource
*AffiliateApi* | [**updateDefaultCommissionProgram**](docs/Api/AffiliateApi.md#updatedefaultcommissionprogram) | **PATCH** /rest/v2/affiliates/commissionPrograms/defaultCommissionPrograms/{commission_program_id} | Update a Default Commission Program
*AffiliateApi* | [**updateProductCommissionProgram**](docs/Api/AffiliateApi.md#updateproductcommissionprogram) | **PATCH** /rest/v2/affiliates/commissionPrograms/productCommissionPrograms/{commission_program_id} | Update a Product Commission Program
*AffiliateApi* | [**updateRedirectLink**](docs/Api/AffiliateApi.md#updateredirectlink) | **PATCH** /rest/v2/affiliates/redirects/{redirect_id} | Update an Affiliate Link
*AffiliateApi* | [**updateSubscriptionCommissionProgram**](docs/Api/AffiliateApi.md#updatesubscriptioncommissionprogram) | **PATCH** /rest/v2/affiliates/commissionPrograms/subscriptionCommissionPrograms/{commission_program_id} | Update a Subscription Commission Program
*AutomationApi* | [**achieveGoal**](docs/Api/AutomationApi.md#achievegoal) | **POST** /rest/v2/automations/goals/achieve | Achieve an Automation Goal
*AutomationApi* | [**addContactsToAutomationSequence**](docs/Api/AutomationApi.md#addcontactstoautomationsequence) | **POST** /rest/v2/automations/{automation_id}/sequences/{sequence_id}:addContacts | Add Contacts to an Automation Sequence
*AutomationApi* | [**bulkAssignmentAutomationsCategories**](docs/Api/AutomationApi.md#bulkassignmentautomationscategories) | **POST** /rest/v2/automations/categories/batchAssign | Bulk update for Automations Categories
*AutomationApi* | [**bulkUnpublishAutomations**](docs/Api/AutomationApi.md#bulkunpublishautomations) | **POST** /rest/v2/automations/batch-unpublish | Bulk unpublish Automations
*AutomationApi* | [**deleteAutomation**](docs/Api/AutomationApi.md#deleteautomation) | **DELETE** /rest/v2/automations | Delete an Automation
*AutomationApi* | [**getAutomation**](docs/Api/AutomationApi.md#getautomation) | **GET** /rest/v2/automations/{automation_id} | Retrieve an Automation
*AutomationApi* | [**listAllAutomationIds**](docs/Api/AutomationApi.md#listallautomationids) | **GET** /rest/v2/automations/ids | List Automations Ids
*AutomationApi* | [**listAutomations**](docs/Api/AutomationApi.md#listautomations) | **GET** /rest/v2/automations | List Automations
*AutomationApi* | [**unpublishAutomation**](docs/Api/AutomationApi.md#unpublishautomation) | **PUT** /rest/v2/automations/{automation_id}/unpublish | Unpublish an Automation
*AutomationCategoryApi* | [**createCategory**](docs/Api/AutomationCategoryApi.md#createcategory) | **POST** /rest/v2/automationCategory | Create automation category
*AutomationCategoryApi* | [**deleteCategories**](docs/Api/AutomationCategoryApi.md#deletecategories) | **DELETE** /rest/v2/automationCategory | Delete automation category
*AutomationCategoryApi* | [**listCategories**](docs/Api/AutomationCategoryApi.md#listcategories) | **GET** /rest/v2/automationCategory | List automation categories
*AutomationCategoryApi* | [**patchCategory**](docs/Api/AutomationCategoryApi.md#patchcategory) | **PATCH** /rest/v2/automationCategory/{id} | Update automation category
*BusinessProfileApi* | [**getBusinessProfile**](docs/Api/BusinessProfileApi.md#getbusinessprofile) | **GET** /rest/v2/businessProfile | Retrieve Business Profile
*BusinessProfileApi* | [**updateBusinessProfile**](docs/Api/BusinessProfileApi.md#updatebusinessprofile) | **PATCH** /rest/v2/businessProfile | Update Business Profile
*CampaignApi* | [**addContactsToCampaignSequence**](docs/Api/CampaignApi.md#addcontactstocampaignsequence) | **POST** /rest/v2/campaigns/{campaign_id}/sequences/{sequence_id}:addContacts | Add Contacts to Campaign Sequence
*CampaignApi* | [**getCampaign**](docs/Api/CampaignApi.md#getcampaign) | **GET** /rest/v2/campaigns/{campaign_id} | Retrieve a Campaign
*CampaignApi* | [**getCampaignGoals**](docs/Api/CampaignApi.md#getcampaigngoals) | **GET** /rest/v2/campaigns/{campaign_id}/goals | Retrieve a list of Goals for a Campaign
*CampaignApi* | [**getCampaignSequences**](docs/Api/CampaignApi.md#getcampaignsequences) | **GET** /rest/v2/campaigns/{campaign_id}/sequences | Retrieve a list of Sequences for a Campaign
*CampaignApi* | [**listCampaigns**](docs/Api/CampaignApi.md#listcampaigns) | **GET** /rest/v2/campaigns | List Campaigns
*CampaignApi* | [**removeContactsFromCampaignSequence**](docs/Api/CampaignApi.md#removecontactsfromcampaignsequence) | **POST** /rest/v2/campaigns/{campaign_id}/sequences/{sequence_id}:removeContacts | Remove Contacts from Campaign Sequence
*CategoryDiscountsApi* | [**createCategoryDiscount**](docs/Api/CategoryDiscountsApi.md#createcategorydiscount) | **POST** /rest/v2/discounts/productCategories | Create a Category Discount
*CategoryDiscountsApi* | [**createCategoryDiscountCriteria**](docs/Api/CategoryDiscountsApi.md#createcategorydiscountcriteria) | **POST** /rest/v2/discounts/productCategories/{discount_id}/criteria | Create a Category Discount Criteria
*CategoryDiscountsApi* | [**deleteCategoryDiscount**](docs/Api/CategoryDiscountsApi.md#deletecategorydiscount) | **DELETE** /rest/v2/discounts/productCategories/{discount_id} | Delete a Category Discount
*CategoryDiscountsApi* | [**deleteCategoryDiscountCriteria**](docs/Api/CategoryDiscountsApi.md#deletecategorydiscountcriteria) | **DELETE** /rest/v2/discounts/productCategories/{discount_id}/criteria/{criteria_id} | Delete a Category Discount Criteria
*CategoryDiscountsApi* | [**getCategoryDiscount**](docs/Api/CategoryDiscountsApi.md#getcategorydiscount) | **GET** /rest/v2/discounts/productCategories/{discount_id} | Retrieve a Category Discount
*CategoryDiscountsApi* | [**listCategoryDiscounts**](docs/Api/CategoryDiscountsApi.md#listcategorydiscounts) | **GET** /rest/v2/discounts/productCategories | List Category Discounts
*CategoryDiscountsApi* | [**updateCategoryDiscount**](docs/Api/CategoryDiscountsApi.md#updatecategorydiscount) | **PATCH** /rest/v2/discounts/productCategories/{discount_id} | Update a Category Discount
*CompanyApi* | [**addTagToCompany**](docs/Api/CompanyApi.md#addtagtocompany) | **POST** /rest/v2/companies/{company_id}/tags/{tag_id} | Add Tag to Company
*CompanyApi* | [**createCompany**](docs/Api/CompanyApi.md#createcompany) | **POST** /rest/v2/companies | Create a Company
*CompanyApi* | [**createCompanyCustomField**](docs/Api/CompanyApi.md#createcompanycustomfield) | **POST** /rest/v2/companies/model/customFields | Create a Company Custom Field
*CompanyApi* | [**createCompanyCustomFieldGroup**](docs/Api/CompanyApi.md#createcompanycustomfieldgroup) | **POST** /rest/v2/companies/model/customFields/groups | Create a Company Custom Field Group
*CompanyApi* | [**createCompanyCustomFieldTab**](docs/Api/CompanyApi.md#createcompanycustomfieldtab) | **POST** /rest/v2/companies/model/customFields/tabs | Create a Company Custom Field Tab
*CompanyApi* | [**deleteCompany**](docs/Api/CompanyApi.md#deletecompany) | **DELETE** /rest/v2/companies/{company_id} | Delete a Company
*CompanyApi* | [**deleteCompanyCustomField**](docs/Api/CompanyApi.md#deletecompanycustomfield) | **DELETE** /rest/v2/companies/model/customFields/{custom_field_id} | Delete a Company Custom Field
*CompanyApi* | [**deleteCompanyCustomFieldGroup**](docs/Api/CompanyApi.md#deletecompanycustomfieldgroup) | **DELETE** /rest/v2/companies/model/customFields/groups/{group_id} | Delete a Company Custom Field Group
*CompanyApi* | [**deleteCompanyCustomFieldTab**](docs/Api/CompanyApi.md#deletecompanycustomfieldtab) | **DELETE** /rest/v2/companies/model/customFields/tabs/{tab_id} | Delete a Company Custom Field Tab
*CompanyApi* | [**getCompany**](docs/Api/CompanyApi.md#getcompany) | **GET** /rest/v2/companies/{company_id} | Retrieve a Company
*CompanyApi* | [**getCompanyCustomFieldGroup**](docs/Api/CompanyApi.md#getcompanycustomfieldgroup) | **GET** /rest/v2/companies/model/customFields/groups/{group_id} | Retrieve a Company Custom Field Group
*CompanyApi* | [**getCompanyCustomFieldTab**](docs/Api/CompanyApi.md#getcompanycustomfieldtab) | **GET** /rest/v2/companies/model/customFields/tabs/{tab_id} | Retrieve a Company Custom Field Tab
*CompanyApi* | [**listCompanies**](docs/Api/CompanyApi.md#listcompanies) | **GET** /rest/v2/companies | List Companies
*CompanyApi* | [**listCompanyCustomFieldGroups**](docs/Api/CompanyApi.md#listcompanycustomfieldgroups) | **GET** /rest/v2/companies/model/customFields/groups | List Company Custom Field Groups
*CompanyApi* | [**listCompanyCustomFieldTabs**](docs/Api/CompanyApi.md#listcompanycustomfieldtabs) | **GET** /rest/v2/companies/model/customFields/tabs | List Company Custom Field Tabs
*CompanyApi* | [**listTagsForCompany**](docs/Api/CompanyApi.md#listtagsforcompany) | **GET** /rest/v2/companies/{company_id}/tags | List Applied Tags
*CompanyApi* | [**removeTagFromCompany**](docs/Api/CompanyApi.md#removetagfromcompany) | **DELETE** /rest/v2/companies/{company_id}/tags/{tag_id} | Remove Tag
*CompanyApi* | [**retrieveCompanyCustomFieldModel**](docs/Api/CompanyApi.md#retrievecompanycustomfieldmodel) | **GET** /rest/v2/companies/model | Retrieve Company Custom Field Model
*CompanyApi* | [**updateCompany**](docs/Api/CompanyApi.md#updatecompany) | **PATCH** /rest/v2/companies/{company_id} | Update a Company
*CompanyApi* | [**updateCompanyCustomField**](docs/Api/CompanyApi.md#updatecompanycustomfield) | **PATCH** /rest/v2/companies/model/customFields/{custom_field_id} | Update a Company Custom Field
*CompanyApi* | [**updateCompanyCustomFieldGroup**](docs/Api/CompanyApi.md#updatecompanycustomfieldgroup) | **PATCH** /rest/v2/companies/model/customFields/groups/{group_id} | Update a Company Custom Field Group
*CompanyApi* | [**updateCompanyCustomFieldTab**](docs/Api/CompanyApi.md#updatecompanycustomfieldtab) | **PATCH** /rest/v2/companies/model/customFields/tabs/{tab_id} | Update a Company Custom Field Tab
*ContactApi* | [**createContact**](docs/Api/ContactApi.md#createcontact) | **POST** /rest/v2/contacts | Create a Contact
*ContactApi* | [**createContactCustomField**](docs/Api/ContactApi.md#createcontactcustomfield) | **POST** /rest/v2/contacts/model/customFields | Create a Contact Custom Field
*ContactApi* | [**createContactCustomFieldGroup**](docs/Api/ContactApi.md#createcontactcustomfieldgroup) | **POST** /rest/v2/contacts/model/customFields/groups | Create a Contact Custom Field Group
*ContactApi* | [**createContactCustomFieldTab**](docs/Api/ContactApi.md#createcontactcustomfieldtab) | **POST** /rest/v2/contacts/model/customFields/tabs | Create a Contact Custom Field Tab
*ContactApi* | [**createContactLinkType**](docs/Api/ContactApi.md#createcontactlinktype) | **POST** /rest/v2/contacts/links/types | Create a Contact Link type
*ContactApi* | [**deleteContact**](docs/Api/ContactApi.md#deletecontact) | **DELETE** /rest/v2/contacts/{contact_id} | Delete a Contact
*ContactApi* | [**deleteContactCustomField**](docs/Api/ContactApi.md#deletecontactcustomfield) | **DELETE** /rest/v2/contacts/model/customFields/{custom_field_id} | Delete a Contact Custom Field
*ContactApi* | [**deleteContactCustomFieldGroup**](docs/Api/ContactApi.md#deletecontactcustomfieldgroup) | **DELETE** /rest/v2/contacts/model/customFields/groups/{group_id} | Delete a Contact Custom Field Group
*ContactApi* | [**deleteContactCustomFieldTab**](docs/Api/ContactApi.md#deletecontactcustomfieldtab) | **DELETE** /rest/v2/contacts/model/customFields/tabs/{tab_id} | Delete a Contact Custom Field Tab
*ContactApi* | [**deleteContactLinkType**](docs/Api/ContactApi.md#deletecontactlinktype) | **DELETE** /rest/v2/contacts/links/types/{link_type_id} | Delete a Contact Link type
*ContactApi* | [**getContact**](docs/Api/ContactApi.md#getcontact) | **GET** /rest/v2/contacts/{contact_id} | Retrieve a Contact
*ContactApi* | [**getContactCustomFieldGroup**](docs/Api/ContactApi.md#getcontactcustomfieldgroup) | **GET** /rest/v2/contacts/model/customFields/groups/{group_id} | Retrieve a Contact Custom Field Group
*ContactApi* | [**getContactCustomFieldTab**](docs/Api/ContactApi.md#getcontactcustomfieldtab) | **GET** /rest/v2/contacts/model/customFields/tabs/{tab_id} | Retrieve a Contact Custom Field Tab
*ContactApi* | [**linkContacts**](docs/Api/ContactApi.md#linkcontacts) | **POST** /rest/v2/contacts:link | Link Contacts
*ContactApi* | [**listContactCustomFieldGroups**](docs/Api/ContactApi.md#listcontactcustomfieldgroups) | **GET** /rest/v2/contacts/model/customFields/groups | List Contact Custom Field Groups
*ContactApi* | [**listContactCustomFieldTabs**](docs/Api/ContactApi.md#listcontactcustomfieldtabs) | **GET** /rest/v2/contacts/model/customFields/tabs | List Contact Custom Field Tabs
*ContactApi* | [**listContactLinkTypes**](docs/Api/ContactApi.md#listcontactlinktypes) | **GET** /rest/v2/contacts/links/types | List Contact Link types
*ContactApi* | [**listContactLinks**](docs/Api/ContactApi.md#listcontactlinks) | **GET** /rest/v2/contacts/{contact_id}/links | List Linked Contacts
*ContactApi* | [**listContacts**](docs/Api/ContactApi.md#listcontacts) | **GET** /rest/v2/contacts | List Contacts
*ContactApi* | [**listTagsAcrossContacts**](docs/Api/ContactApi.md#listtagsacrosscontacts) | **GET** /rest/v2/contacts/-/tags | List Contact&#39;s Tags
*ContactApi* | [**listTagsForContact**](docs/Api/ContactApi.md#listtagsforcontact) | **GET** /rest/v2/contacts/{contact_id}/tags | List Applied Tags
*ContactApi* | [**mergeContacts**](docs/Api/ContactApi.md#mergecontacts) | **POST** /rest/v2/contacts:merge | Merge two Contacts
*ContactApi* | [**retrieveContactModel**](docs/Api/ContactApi.md#retrievecontactmodel) | **GET** /rest/v2/contacts/model | Retrieve Contact Model
*ContactApi* | [**unlinkContacts**](docs/Api/ContactApi.md#unlinkcontacts) | **POST** /rest/v2/contacts:unlink | Delete Link between two Contacts
*ContactApi* | [**updateContact**](docs/Api/ContactApi.md#updatecontact) | **PATCH** /rest/v2/contacts/{contact_id} | Update a Contact
*ContactApi* | [**updateContactCustomFieldGroup**](docs/Api/ContactApi.md#updatecontactcustomfieldgroup) | **PATCH** /rest/v2/contacts/model/customFields/groups/{group_id} | Update a Contact Custom Field Group
*ContactApi* | [**updateContactCustomFieldTab**](docs/Api/ContactApi.md#updatecontactcustomfieldtab) | **PATCH** /rest/v2/contacts/model/customFields/tabs/{tab_id} | Update a Contact Custom Field Tab
*ContactApi* | [**updateContactLinkType**](docs/Api/ContactApi.md#updatecontactlinktype) | **PATCH** /rest/v2/contacts/links/types/{link_type_id} | Update a Contact Link type
*EmailApi* | [**createEmail**](docs/Api/EmailApi.md#createemail) | **POST** /rest/v2/emails | Create an Email Record
*EmailApi* | [**createEmails**](docs/Api/EmailApi.md#createemails) | **POST** /rest/v2/emails:batchAdd | Create a set of Email Records
*EmailApi* | [**deleteEmail**](docs/Api/EmailApi.md#deleteemail) | **DELETE** /rest/v2/emails/{id} | Delete an Email Record
*EmailApi* | [**deleteEmails**](docs/Api/EmailApi.md#deleteemails) | **POST** /rest/v2/emails:batchRemove | Remove a set of Email Records
*EmailApi* | [**getEmail**](docs/Api/EmailApi.md#getemail) | **GET** /rest/v2/emails/{id} | Retrieve an Email
*EmailApi* | [**getEmailTemplate**](docs/Api/EmailApi.md#getemailtemplate) | **GET** /rest/v2/emails/templates/{email_template_id} | Retrieve an email template
*EmailApi* | [**listEmailTemplates**](docs/Api/EmailApi.md#listemailtemplates) | **GET** /rest/v2/emails/templates | List email templates
*EmailApi* | [**listEmails**](docs/Api/EmailApi.md#listemails) | **GET** /rest/v2/emails | List Emails
*EmailApi* | [**sendEmail**](docs/Api/EmailApi.md#sendemail) | **POST** /rest/v2/emails:send | Send an Email
*EmailApi* | [**sendEmailTemplate**](docs/Api/EmailApi.md#sendemailtemplate) | **POST** /rest/v2/emails/templates:send | Send an email based on a template
*EmailAddressApi* | [**getEmailAddressStatus**](docs/Api/EmailAddressApi.md#getemailaddressstatus) | **GET** /rest/v2/emailAddresses/{email}/status | Retrieve an Email Address status
*EmailAddressApi* | [**listEmailAddressStatuses**](docs/Api/EmailAddressApi.md#listemailaddressstatuses) | **GET** /rest/v2/emailAddresses | List Email Address Statuses
*EmailAddressApi* | [**updateEmailAddressOptStatus**](docs/Api/EmailAddressApi.md#updateemailaddressoptstatus) | **PATCH** /rest/v2/emailAddresses/{email}/status | Update an Email Address opt-in status
*FilesApi* | [**createFile**](docs/Api/FilesApi.md#createfile) | **POST** /rest/v2/files | Create a file
*FilesApi* | [**deleteFile**](docs/Api/FilesApi.md#deletefile) | **DELETE** /rest/v2/files/{file_id} | Delete a file
*FilesApi* | [**getFile**](docs/Api/FilesApi.md#getfile) | **GET** /rest/v2/files/{file_id} | Retrieve a file
*FilesApi* | [**getFileData1**](docs/Api/FilesApi.md#getfiledata1) | **GET** /rest/v2/files/{file_id}:data | Retrieve a file&#39;s data
*FilesApi* | [**listFiles**](docs/Api/FilesApi.md#listfiles) | **GET** /rest/v2/files | List all files
*FilesApi* | [**updateFile**](docs/Api/FilesApi.md#updatefile) | **POST** /rest/v2/files/{file_id} | Update a file
*FreeTrialDiscountsApi* | [**createFreeTrialDiscount**](docs/Api/FreeTrialDiscountsApi.md#createfreetrialdiscount) | **POST** /rest/v2/discounts/freeTrials | Create a Subscription Free Trial Discount
*FreeTrialDiscountsApi* | [**createFreeTrialDiscountCriteria**](docs/Api/FreeTrialDiscountsApi.md#createfreetrialdiscountcriteria) | **POST** /rest/v2/discounts/freeTrials/{discount_id}/criteria | Create a Subscription Free Trial Discount Criteria
*FreeTrialDiscountsApi* | [**deleteFreeTrialDiscount**](docs/Api/FreeTrialDiscountsApi.md#deletefreetrialdiscount) | **DELETE** /rest/v2/discounts/freeTrials/{discount_id} | Delete a Subscription Free Trial Discount
*FreeTrialDiscountsApi* | [**deleteFreeTrialDiscountCriteria**](docs/Api/FreeTrialDiscountsApi.md#deletefreetrialdiscountcriteria) | **DELETE** /rest/v2/discounts/freeTrials/{discount_id}/criteria/{criteria_id} | Delete a Subscription Free Trial Discount Criteria
*FreeTrialDiscountsApi* | [**getFreeTrialDiscount**](docs/Api/FreeTrialDiscountsApi.md#getfreetrialdiscount) | **GET** /rest/v2/discounts/freeTrials/{discount_id} | Retrieve a Subscription Free Trial Discount
*FreeTrialDiscountsApi* | [**listFreeTrialDiscounts**](docs/Api/FreeTrialDiscountsApi.md#listfreetrialdiscounts) | **GET** /rest/v2/discounts/freeTrials | List all Subscription Free Trial Discounts
*FreeTrialDiscountsApi* | [**updateFreeTrialDiscount**](docs/Api/FreeTrialDiscountsApi.md#updatefreetrialdiscount) | **PATCH** /rest/v2/discounts/freeTrials/{discount_id} | Update a Subscription Free Trial Discount
*IntegrationsApi* | [**achieveIntegrationsWordPressOptInGoal**](docs/Api/IntegrationsApi.md#achieveintegrationswordpressoptingoal) | **POST** /rest/v2/integrations/wordpress/options/{option_key}:achieve | Achieve a WordPress Opt-In Goal
*IntegrationsApi* | [**addIntegrationsWordPressOptIn**](docs/Api/IntegrationsApi.md#addintegrationswordpressoptin) | **POST** /rest/v2/integrations/wordpress/options | Add a WordPress Opt-In Option
*IntegrationsApi* | [**deleteIntegrationsWordPressOptIn**](docs/Api/IntegrationsApi.md#deleteintegrationswordpressoptin) | **DELETE** /rest/v2/integrations/wordpress/options/{option_key} | Delete a WordPress Opt-In Option
*IntegrationsApi* | [**listIntegrationsWordPressOptInOptions**](docs/Api/IntegrationsApi.md#listintegrationswordpressoptinoptions) | **GET** /rest/v2/integrations/wordpress/options | List WordPress Opt-In Options
*LeadScoreApi* | [**getLeadScoreDetails**](docs/Api/LeadScoreApi.md#getleadscoredetails) | **GET** /rest/v2/contacts/{contact_id}/leadScore | Retrieve Lead Score of a Contact
*LeadSourceCategoriesApi* | [**createLeadSourceCategory**](docs/Api/LeadSourceCategoriesApi.md#createleadsourcecategory) | **POST** /rest/v2/leadSourceCategories | Create a Lead Source Category
*LeadSourceCategoriesApi* | [**deleteLeadSourceCategory**](docs/Api/LeadSourceCategoriesApi.md#deleteleadsourcecategory) | **DELETE** /rest/v2/leadSourceCategories/{lead_source_category_id} | Delete a Lead Source Category
*LeadSourceCategoriesApi* | [**getLeadSourceCategory**](docs/Api/LeadSourceCategoriesApi.md#getleadsourcecategory) | **GET** /rest/v2/leadSourceCategories/{lead_source_category_id} | Retrieve a Lead Source Category
*LeadSourceCategoriesApi* | [**listLeadSourceCategories**](docs/Api/LeadSourceCategoriesApi.md#listleadsourcecategories) | **GET** /rest/v2/leadSourceCategories | List Lead Source Categories
*LeadSourceCategoriesApi* | [**updateLeadSourceCategory**](docs/Api/LeadSourceCategoriesApi.md#updateleadsourcecategory) | **PATCH** /rest/v2/leadSourceCategories/{lead_source_category_id} | Update a Lead Source Category
*LeadSourceExpensesApi* | [**createLeadSourceExpense**](docs/Api/LeadSourceExpensesApi.md#createleadsourceexpense) | **POST** /rest/v2/leadSources/{lead_source_id}/expenses | Create a Lead Source Expense
*LeadSourceExpensesApi* | [**deleteLeadSourceExpense**](docs/Api/LeadSourceExpensesApi.md#deleteleadsourceexpense) | **DELETE** /rest/v2/leadSources/{lead_source_id}/expenses/{lead_source_expense_id} | Delete a lead source expense
*LeadSourceExpensesApi* | [**getLeadSourceExpense**](docs/Api/LeadSourceExpensesApi.md#getleadsourceexpense) | **GET** /rest/v2/leadSources/{lead_source_id}/expenses/{lead_source_expense_id} | Retrieve a Lead Source Expense
*LeadSourceExpensesApi* | [**listLeadSourceExpenses**](docs/Api/LeadSourceExpensesApi.md#listleadsourceexpenses) | **GET** /rest/v2/leadSources/{lead_source_id}/expenses | List Lead Source Expenses
*LeadSourceExpensesApi* | [**updateLeadSourceExpense**](docs/Api/LeadSourceExpensesApi.md#updateleadsourceexpense) | **PATCH** /rest/v2/leadSources/{lead_source_id}/expenses/{lead_source_expense_id} | Update a Lead Source Expense
*LeadSourceRecurringExpensesApi* | [**createLeadSourceRecurringExpense**](docs/Api/LeadSourceRecurringExpensesApi.md#createleadsourcerecurringexpense) | **POST** /rest/v2/leadSources/{lead_source_id}/recurringExpenses | Create a Lead Source Recurring Expense
*LeadSourceRecurringExpensesApi* | [**deleteLeadSourceRecurringExpense**](docs/Api/LeadSourceRecurringExpensesApi.md#deleteleadsourcerecurringexpense) | **DELETE** /rest/v2/leadSources/{lead_source_id}/recurringExpenses/{lead_source_recurring_expense_id} | Delete a Lead Source Recurring Expense
*LeadSourceRecurringExpensesApi* | [**getLeadSourceRecurringExpense**](docs/Api/LeadSourceRecurringExpensesApi.md#getleadsourcerecurringexpense) | **GET** /rest/v2/leadSources/{lead_source_id}/recurringExpenses/{lead_source_recurring_expense_id} | Retrieve a Lead Source Recurring Expense
*LeadSourceRecurringExpensesApi* | [**listExpensesIncurredFromLeadSourceRecurringExpense**](docs/Api/LeadSourceRecurringExpensesApi.md#listexpensesincurredfromleadsourcerecurringexpense) | **GET** /rest/v2/leadSources/{lead_source_id}/recurringExpenses/{lead_source_recurring_expense_id}/expenses | Retrieves a list of expenses incurred from a recurring expense
*LeadSourceRecurringExpensesApi* | [**listLeadSourceRecurringExpenses**](docs/Api/LeadSourceRecurringExpensesApi.md#listleadsourcerecurringexpenses) | **GET** /rest/v2/leadSources/{lead_source_id}/recurringExpenses | Retrieves a list of lead source recurring expenses
*LeadSourceRecurringExpensesApi* | [**updateLeadSourceRecurringExpense**](docs/Api/LeadSourceRecurringExpensesApi.md#updateleadsourcerecurringexpense) | **PATCH** /rest/v2/leadSources/{lead_source_id}/recurringExpenses/{lead_source_recurring_expense_id} | Update a Lead Source Recurring Expense
*LeadSourcesApi* | [**createLeadSource**](docs/Api/LeadSourcesApi.md#createleadsource) | **POST** /rest/v2/leadSources | Create a Lead Source
*LeadSourcesApi* | [**deleteLeadSource**](docs/Api/LeadSourcesApi.md#deleteleadsource) | **DELETE** /rest/v2/leadSources/{lead_source_id} | Delete a Lead Source
*LeadSourcesApi* | [**getLeadSource**](docs/Api/LeadSourcesApi.md#getleadsource) | **GET** /rest/v2/leadSources/{lead_source_id} | Retrieve a Lead Source
*LeadSourcesApi* | [**listLeadSources**](docs/Api/LeadSourcesApi.md#listleadsources) | **GET** /rest/v2/leadSources | List Lead Sources
*LeadSourcesApi* | [**updateLeadSource**](docs/Api/LeadSourcesApi.md#updateleadsource) | **PATCH** /rest/v2/leadSources/{lead_source_id} | Update a Lead Source
*LocaleApi* | [**getCountryByCode**](docs/Api/LocaleApi.md#getcountrybycode) | **GET** /rest/v2/locales/countries/{country_code} | Get Country
*LocaleApi* | [**getProvinceByCode**](docs/Api/LocaleApi.md#getprovincebycode) | **GET** /rest/v2/locales/countries/{country_code}/provinces/{province_code} | Get Province
*LocaleApi* | [**listCountries**](docs/Api/LocaleApi.md#listcountries) | **GET** /rest/v2/locales/countries | List Countries
*LocaleApi* | [**listProvincesForCountry**](docs/Api/LocaleApi.md#listprovincesforcountry) | **GET** /rest/v2/locales/countries/{country_code}/provinces | List a Country&#39;s Provinces
*MerchantsApi* | [**listMerchants**](docs/Api/MerchantsApi.md#listmerchants) | **GET** /rest/v2/merchants | List Merchant accounts
*NoteApi* | [**createNote**](docs/Api/NoteApi.md#createnote) | **POST** /rest/v2/contacts/{contact_id}/notes | Create a Note
*NoteApi* | [**createNoteCustomField**](docs/Api/NoteApi.md#createnotecustomfield) | **POST** /rest/v2/notes/model/customFields | Create a Custom Field
*NoteApi* | [**createNoteCustomFieldGroup**](docs/Api/NoteApi.md#createnotecustomfieldgroup) | **POST** /rest/v2/notes/model/customFields/groups | Create a Note Custom Field Group
*NoteApi* | [**createNoteCustomFieldTab**](docs/Api/NoteApi.md#createnotecustomfieldtab) | **POST** /rest/v2/notes/model/customFields/tabs | Create a Note Custom Field Tab
*NoteApi* | [**deleteNote**](docs/Api/NoteApi.md#deletenote) | **DELETE** /rest/v2/contacts/{contact_id}/notes/{note_id} | Delete a Note
*NoteApi* | [**deleteNoteCustomFieldGroup**](docs/Api/NoteApi.md#deletenotecustomfieldgroup) | **DELETE** /rest/v2/notes/model/customFields/groups/{group_id} | Delete a Note Custom Field Group
*NoteApi* | [**deleteNoteCustomFieldTab**](docs/Api/NoteApi.md#deletenotecustomfieldtab) | **DELETE** /rest/v2/notes/model/customFields/tabs/{tab_id} | Delete a Note Custom Field Tab
*NoteApi* | [**deleteNotesCustomField**](docs/Api/NoteApi.md#deletenotescustomfield) | **DELETE** /rest/v2/notes/model/customFields/{custom_field_id} | Delete a Note Custom Field
*NoteApi* | [**getNote**](docs/Api/NoteApi.md#getnote) | **GET** /rest/v2/contacts/{contact_id}/notes/{note_id} | Retrieve a Note
*NoteApi* | [**getNoteCustomFieldGroup**](docs/Api/NoteApi.md#getnotecustomfieldgroup) | **GET** /rest/v2/notes/model/customFields/groups/{group_id} | Retrieve a Note Custom Field Group
*NoteApi* | [**getNoteCustomFieldTab**](docs/Api/NoteApi.md#getnotecustomfieldtab) | **GET** /rest/v2/notes/model/customFields/tabs/{tab_id} | Retrieve a Note Custom Field Tab
*NoteApi* | [**listAllNotes**](docs/Api/NoteApi.md#listallnotes) | **GET** /rest/v2/notes | List All Notes
*NoteApi* | [**listNoteCustomFieldGroups**](docs/Api/NoteApi.md#listnotecustomfieldgroups) | **GET** /rest/v2/notes/model/customFields/groups | List Note Custom Field Groups
*NoteApi* | [**listNoteCustomFieldTabs**](docs/Api/NoteApi.md#listnotecustomfieldtabs) | **GET** /rest/v2/notes/model/customFields/tabs | List Note Custom Field Tabs
*NoteApi* | [**listNoteTemplates**](docs/Api/NoteApi.md#listnotetemplates) | **GET** /rest/v2/notes/templates | Retrieve Note Templates
*NoteApi* | [**listNotes**](docs/Api/NoteApi.md#listnotes) | **GET** /rest/v2/contacts/{contact_id}/notes | List Notes
*NoteApi* | [**retrieveNoteModel**](docs/Api/NoteApi.md#retrievenotemodel) | **GET** /rest/v2/notes/model | Retrieve Note Model
*NoteApi* | [**updateNote**](docs/Api/NoteApi.md#updatenote) | **PATCH** /rest/v2/contacts/{contact_id}/notes/{note_id} | Update a Note
*NoteApi* | [**updateNoteCustomFieldGroup**](docs/Api/NoteApi.md#updatenotecustomfieldgroup) | **PATCH** /rest/v2/notes/model/customFields/groups/{group_id} | Update a Note Custom Field Group
*NoteApi* | [**updateNoteCustomFieldTab**](docs/Api/NoteApi.md#updatenotecustomfieldtab) | **PATCH** /rest/v2/notes/model/customFields/tabs/{tab_id} | Update a Note Custom Field Tab
*NoteApi* | [**updateNotesCustomField**](docs/Api/NoteApi.md#updatenotescustomfield) | **PATCH** /rest/v2/notes/model/customFields/{custom_field_id} | Update a Custom Field
*OpportunityApi* | [**createOpportunity**](docs/Api/OpportunityApi.md#createopportunity) | **POST** /rest/v2/opportunities | Create an Opportunity
*OpportunityApi* | [**createOpportunityCustomFieldGroup**](docs/Api/OpportunityApi.md#createopportunitycustomfieldgroup) | **POST** /rest/v2/opportunities/model/customFields/groups | Create an Opportunity Custom Field Group
*OpportunityApi* | [**createOpportunityCustomFieldTab**](docs/Api/OpportunityApi.md#createopportunitycustomfieldtab) | **POST** /rest/v2/opportunities/model/customFields/tabs | Create an Opportunity Custom Field Tab
*OpportunityApi* | [**createOpportunityCustomFields**](docs/Api/OpportunityApi.md#createopportunitycustomfields) | **POST** /rest/v2/opportunities/model/customFields | Create an Opportunity Custom Field
*OpportunityApi* | [**createOpportunityStage**](docs/Api/OpportunityApi.md#createopportunitystage) | **POST** /rest/v2/opportunities/stages | Create an Opportunity Stage
*OpportunityApi* | [**deleteOpportunitiesCustomField**](docs/Api/OpportunityApi.md#deleteopportunitiescustomfield) | **DELETE** /rest/v2/opportunities/model/customFields/{custom_field_id} | Delete an Opportunity Custom Field
*OpportunityApi* | [**deleteOpportunity**](docs/Api/OpportunityApi.md#deleteopportunity) | **DELETE** /rest/v2/opportunities/{opportunity_id} | Delete an Opportunity
*OpportunityApi* | [**deleteOpportunityCustomFieldGroup**](docs/Api/OpportunityApi.md#deleteopportunitycustomfieldgroup) | **DELETE** /rest/v2/opportunities/model/customFields/groups/{group_id} | Delete an Opportunity Custom Field Group
*OpportunityApi* | [**deleteOpportunityCustomFieldTab**](docs/Api/OpportunityApi.md#deleteopportunitycustomfieldtab) | **DELETE** /rest/v2/opportunities/model/customFields/tabs/{tab_id} | Delete an Opportunity Custom Field Tab
*OpportunityApi* | [**deleteOpportunityStage**](docs/Api/OpportunityApi.md#deleteopportunitystage) | **DELETE** /rest/v2/opportunities/stages/{stage_id} | Delete an Opportunity Stage
*OpportunityApi* | [**getOpportunity**](docs/Api/OpportunityApi.md#getopportunity) | **GET** /rest/v2/opportunities/{opportunity_id} | Retrieve a Opportunity
*OpportunityApi* | [**getOpportunityCustomFieldGroup**](docs/Api/OpportunityApi.md#getopportunitycustomfieldgroup) | **GET** /rest/v2/opportunities/model/customFields/groups/{group_id} | Retrieve an Opportunity Custom Field Group
*OpportunityApi* | [**getOpportunityCustomFieldTab**](docs/Api/OpportunityApi.md#getopportunitycustomfieldtab) | **GET** /rest/v2/opportunities/model/customFields/tabs/{tab_id} | Retrieve an Opportunity Custom Field Tab
*OpportunityApi* | [**getOpportunityStage**](docs/Api/OpportunityApi.md#getopportunitystage) | **GET** /rest/v2/opportunities/stages/{stage_id} | Retrieve an Opportunity Stage
*OpportunityApi* | [**getOpportunityStageMove**](docs/Api/OpportunityApi.md#getopportunitystagemove) | **GET** /rest/v2/opportunities/stageMoves/{stage_move_id} | Retrieve an Opportunity Stage Move
*OpportunityApi* | [**listOpportunities**](docs/Api/OpportunityApi.md#listopportunities) | **GET** /rest/v2/opportunities | List Opportunities
*OpportunityApi* | [**listOpportunityCustomFieldGroups**](docs/Api/OpportunityApi.md#listopportunitycustomfieldgroups) | **GET** /rest/v2/opportunities/model/customFields/groups | List Opportunity Custom Field Groups
*OpportunityApi* | [**listOpportunityCustomFieldTabs**](docs/Api/OpportunityApi.md#listopportunitycustomfieldtabs) | **GET** /rest/v2/opportunities/model/customFields/tabs | List Opportunity Custom Field Tabs
*OpportunityApi* | [**listOpportunityStageMoves**](docs/Api/OpportunityApi.md#listopportunitystagemoves) | **GET** /rest/v2/opportunities/stageMoves | List Opportunity Stage Moves
*OpportunityApi* | [**listOpportunityStages**](docs/Api/OpportunityApi.md#listopportunitystages) | **GET** /rest/v2/opportunities/stages | List of Opportunity Stages
*OpportunityApi* | [**retrieveOpportunityCustomFieldModel**](docs/Api/OpportunityApi.md#retrieveopportunitycustomfieldmodel) | **GET** /rest/v2/opportunities/model | Retrieve Opportunity Custom Field Model
*OpportunityApi* | [**updateOpportunity**](docs/Api/OpportunityApi.md#updateopportunity) | **PATCH** /rest/v2/opportunities/{opportunity_id} | Update an opportunity
*OpportunityApi* | [**updateOpportunityCustomField**](docs/Api/OpportunityApi.md#updateopportunitycustomfield) | **PATCH** /rest/v2/opportunities/model/customFields/{custom_field_id} | Update a Opportunity&#39;s Custom Field
*OpportunityApi* | [**updateOpportunityCustomFieldGroup**](docs/Api/OpportunityApi.md#updateopportunitycustomfieldgroup) | **PATCH** /rest/v2/opportunities/model/customFields/groups/{group_id} | Update an Opportunity Custom Field Group
*OpportunityApi* | [**updateOpportunityCustomFieldTab**](docs/Api/OpportunityApi.md#updateopportunitycustomfieldtab) | **PATCH** /rest/v2/opportunities/model/customFields/tabs/{tab_id} | Update an Opportunity Custom Field Tab
*OpportunityApi* | [**updateOpportunityStage**](docs/Api/OpportunityApi.md#updateopportunitystage) | **PATCH** /rest/v2/opportunities/stages/{stage_id} | Update an Opportunity Stage
*OrderTotalDiscountsApi* | [**createOrderTotalDiscount**](docs/Api/OrderTotalDiscountsApi.md#createordertotaldiscount) | **POST** /rest/v2/discounts/orderTotals | Create an Order Total Discount
*OrderTotalDiscountsApi* | [**createOrderTotalDiscountCriteria**](docs/Api/OrderTotalDiscountsApi.md#createordertotaldiscountcriteria) | **POST** /rest/v2/discounts/orderTotals/{discount_id}/criteria | Create an Order Total Discount Criteria
*OrderTotalDiscountsApi* | [**deleteOrderTotalDiscount**](docs/Api/OrderTotalDiscountsApi.md#deleteordertotaldiscount) | **DELETE** /rest/v2/discounts/orderTotals/{discount_id} | Delete an Order Total Discount
*OrderTotalDiscountsApi* | [**deleteOrderTotalDiscountCriteria**](docs/Api/OrderTotalDiscountsApi.md#deleteordertotaldiscountcriteria) | **DELETE** /rest/v2/discounts/orderTotals/{discount_id}/criteria/{criteria_id} | Delete an Order Total Discount Criteria
*OrderTotalDiscountsApi* | [**getOrderTotalDiscount**](docs/Api/OrderTotalDiscountsApi.md#getordertotaldiscount) | **GET** /rest/v2/discounts/orderTotals/{discount_id} | Retrieve an Order Total Discount
*OrderTotalDiscountsApi* | [**listOrderTotalDiscounts**](docs/Api/OrderTotalDiscountsApi.md#listordertotaldiscounts) | **GET** /rest/v2/discounts/orderTotals | List all Order Total Discounts
*OrderTotalDiscountsApi* | [**updateOrderTotalDiscount**](docs/Api/OrderTotalDiscountsApi.md#updateordertotaldiscount) | **PATCH** /rest/v2/discounts/orderTotals/{discount_id} | Update an Order Total Discount
*OrdersApi* | [**applyCommissionOnOrderItems**](docs/Api/OrdersApi.md#applycommissiononorderitems) | **POST** /rest/v2/orders/{order_id}/items/{order_item_id}:applyCommission | Apply Commission to an Order Item
*OrdersApi* | [**applyTax**](docs/Api/OrdersApi.md#applytax) | **POST** /rest/v2/orders/{order_id}:applyTax | Apply Taxes on an Order
*OrdersApi* | [**attachFileToOrder**](docs/Api/OrdersApi.md#attachfiletoorder) | **POST** /rest/v2/orders/{order_id}:attachFile | Attach a File to an Order Invoice
*OrdersApi* | [**createOrder**](docs/Api/OrdersApi.md#createorder) | **POST** /rest/v2/orders | Create an Order
*OrdersApi* | [**createOrderCustomField**](docs/Api/OrdersApi.md#createordercustomfield) | **POST** /rest/v2/orders/model/customFields | Create an Order Custom Field
*OrdersApi* | [**createOrderCustomFieldGroup**](docs/Api/OrdersApi.md#createordercustomfieldgroup) | **POST** /rest/v2/orders/model/customFields/groups | Create an Order Custom Field Group
*OrdersApi* | [**createOrderCustomFieldTab**](docs/Api/OrdersApi.md#createordercustomfieldtab) | **POST** /rest/v2/orders/model/customFields/tabs | Create an Order Custom Field Tab
*OrdersApi* | [**createOrderItem**](docs/Api/OrdersApi.md#createorderitem) | **POST** /rest/v2/orders/{order_id}/items | Create an Order Item
*OrdersApi* | [**createPaymentForAnOrder**](docs/Api/OrdersApi.md#createpaymentforanorder) | **POST** /rest/v2/orders/{order_id}/payments | Create a Payment
*OrdersApi* | [**deleteOrder**](docs/Api/OrdersApi.md#deleteorder) | **DELETE** /rest/v2/orders/{order_id} | Delete an Order
*OrdersApi* | [**deleteOrderCustomField**](docs/Api/OrdersApi.md#deleteordercustomfield) | **DELETE** /rest/v2/orders/model/customFields/{custom_field_id} | Delete an Order Custom Field
*OrdersApi* | [**deleteOrderCustomFieldGroup**](docs/Api/OrdersApi.md#deleteordercustomfieldgroup) | **DELETE** /rest/v2/orders/model/customFields/groups/{group_id} | Delete an Order Custom Field Group
*OrdersApi* | [**deleteOrderCustomFieldTab**](docs/Api/OrdersApi.md#deleteordercustomfieldtab) | **DELETE** /rest/v2/orders/model/customFields/tabs/{tab_id} | Delete an Order Custom Field Tab
*OrdersApi* | [**deleteOrderItem**](docs/Api/OrdersApi.md#deleteorderitem) | **DELETE** /rest/v2/orders/{order_id}/items/{order_item_id} | Delete an Order Item
*OrdersApi* | [**detachFileFromOrder**](docs/Api/OrdersApi.md#detachfilefromorder) | **POST** /rest/v2/orders/{order_id}:detachFile | Detach a File from an Order Invoice
*OrdersApi* | [**getOrder**](docs/Api/OrdersApi.md#getorder) | **GET** /rest/v2/orders/{order_id} | Retrieve an Order
*OrdersApi* | [**getOrderCustomFieldGroup**](docs/Api/OrdersApi.md#getordercustomfieldgroup) | **GET** /rest/v2/orders/model/customFields/groups/{group_id} | Retrieve an Order Custom Field Group
*OrdersApi* | [**getOrderCustomFieldTab**](docs/Api/OrdersApi.md#getordercustomfieldtab) | **GET** /rest/v2/orders/model/customFields/tabs/{tab_id} | Retrieve an Order Custom Field Tab
*OrdersApi* | [**getOrderItem**](docs/Api/OrdersApi.md#getorderitem) | **GET** /rest/v2/orders/{order_id}/items/{order_item_id} | Retrieve an Order Item
*OrdersApi* | [**listOrderCustomFieldGroups**](docs/Api/OrdersApi.md#listordercustomfieldgroups) | **GET** /rest/v2/orders/model/customFields/groups | List Order Custom Field Groups
*OrdersApi* | [**listOrderCustomFieldTabs**](docs/Api/OrdersApi.md#listordercustomfieldtabs) | **GET** /rest/v2/orders/model/customFields/tabs | List Order Custom Field Tabs
*OrdersApi* | [**listOrderPayments**](docs/Api/OrdersApi.md#listorderpayments) | **GET** /rest/v2/orders/{order_id}/payments | Retrieve Order Payments
*OrdersApi* | [**listOrders**](docs/Api/OrdersApi.md#listorders) | **GET** /rest/v2/orders | List orders
*OrdersApi* | [**retrieveOrderCustomFieldModel**](docs/Api/OrdersApi.md#retrieveordercustomfieldmodel) | **GET** /rest/v2/orders/model | Retrieve Order Custom Field Model
*OrdersApi* | [**updateOrder**](docs/Api/OrdersApi.md#updateorder) | **PATCH** /rest/v2/orders/{order_id} | Update an Order
*OrdersApi* | [**updateOrderCustomField**](docs/Api/OrdersApi.md#updateordercustomfield) | **PATCH** /rest/v2/orders/model/customFields/{custom_field_id} | Update an Order Custom Field
*OrdersApi* | [**updateOrderCustomFieldGroup**](docs/Api/OrdersApi.md#updateordercustomfieldgroup) | **PATCH** /rest/v2/orders/model/customFields/groups/{group_id} | Update an Order Custom Field Group
*OrdersApi* | [**updateOrderCustomFieldTab**](docs/Api/OrdersApi.md#updateordercustomfieldtab) | **PATCH** /rest/v2/orders/model/customFields/tabs/{tab_id} | Update an Order Custom Field Tab
*OrdersApi* | [**updateOrderItem**](docs/Api/OrdersApi.md#updateorderitem) | **PATCH** /rest/v2/orders/{order_id}/items/{order_item_id} | Update an Order Item
*OrdersApi* | [**updatePayment**](docs/Api/OrdersApi.md#updatepayment) | **PATCH** /rest/v2/orders/{order_id}/payments/{payment_id} | Update a Payment
*PaymentMethodConfigsApi* | [**createPaymentMethodConfig**](docs/Api/PaymentMethodConfigsApi.md#createpaymentmethodconfig) | **POST** /rest/v2/paymentMethodConfigs | Create Payment Method Configuration
*PaymentMethodsApi* | [**deactivatePaymentMethod**](docs/Api/PaymentMethodsApi.md#deactivatepaymentmethod) | **POST** /rest/v2/contacts/{contact_id}/paymentMethods/{payment_method_id}:deactivate | Deactivate a Contact Payment Method
*PaymentMethodsApi* | [**deletePaymentMethod**](docs/Api/PaymentMethodsApi.md#deletepaymentmethod) | **DELETE** /rest/v2/contacts/{contact_id}/paymentMethods/{payment_method_id} | Delete a Contact Payment Method
*PaymentMethodsApi* | [**listPaymentMethods**](docs/Api/PaymentMethodsApi.md#listpaymentmethods) | **GET** /rest/v2/paymentMethods | List of Payment Methods
*PaymentMethodsApi* | [**listPaymentMethods1**](docs/Api/PaymentMethodsApi.md#listpaymentmethods1) | **GET** /rest/v2/contacts/{contact_id}/paymentMethods | List of Contact Payment Methods
*ProductCategoriesApi* | [**assignProductsToCategory**](docs/Api/ProductCategoriesApi.md#assignproductstocategory) | **POST** /rest/v2/productCategories/{category_id}:assignProducts | Assign Products to a Product Category
*ProductCategoriesApi* | [**createImageFile**](docs/Api/ProductCategoriesApi.md#createimagefile) | **POST** /rest/v2/productCategories/{category_id}/images | Create the product category image file
*ProductCategoriesApi* | [**createProductCategory**](docs/Api/ProductCategoriesApi.md#createproductcategory) | **POST** /rest/v2/productCategories | Create a Product Category
*ProductCategoriesApi* | [**deleteImageFile**](docs/Api/ProductCategoriesApi.md#deleteimagefile) | **DELETE** /rest/v2/productCategories/{category_id}/images | Delete the image from a product category
*ProductCategoriesApi* | [**deleteProductCategory**](docs/Api/ProductCategoriesApi.md#deleteproductcategory) | **DELETE** /rest/v2/productCategories/{category_id} | Delete a Product Category
*ProductCategoriesApi* | [**getProductCategory**](docs/Api/ProductCategoriesApi.md#getproductcategory) | **GET** /rest/v2/productCategories/{category_id} | Get a Product Category
*ProductCategoriesApi* | [**listAssignedProducts**](docs/Api/ProductCategoriesApi.md#listassignedproducts) | **GET** /rest/v2/productCategories/assignedProducts | List Assigned Products to Categories
*ProductCategoriesApi* | [**listProductCategories**](docs/Api/ProductCategoriesApi.md#listproductcategories) | **GET** /rest/v2/productCategories | List all Product Categories
*ProductCategoriesApi* | [**updateProductCategory**](docs/Api/ProductCategoriesApi.md#updateproductcategory) | **PATCH** /rest/v2/productCategories/{category_id} | Update a Product Category
*ProductDiscountsApi* | [**createProductDiscount**](docs/Api/ProductDiscountsApi.md#createproductdiscount) | **POST** /rest/v2/discounts/products | Create a Product Discount
*ProductDiscountsApi* | [**createProductDiscountCriteria**](docs/Api/ProductDiscountsApi.md#createproductdiscountcriteria) | **POST** /rest/v2/discounts/products/{discount_id}/criteria | Create a Product Discount Criteria
*ProductDiscountsApi* | [**deleteProductDiscount**](docs/Api/ProductDiscountsApi.md#deleteproductdiscount) | **DELETE** /rest/v2/discounts/products/{discount_id} | Delete a Product Discount
*ProductDiscountsApi* | [**deleteProductDiscountCriteria**](docs/Api/ProductDiscountsApi.md#deleteproductdiscountcriteria) | **DELETE** /rest/v2/discounts/products/{discount_id}/criteria/{criteria_id} | Delete a Product Discount Criteria
*ProductDiscountsApi* | [**getProductDiscount**](docs/Api/ProductDiscountsApi.md#getproductdiscount) | **GET** /rest/v2/discounts/products/{discount_id} | Retrieve a Product Discount
*ProductDiscountsApi* | [**listProductDiscounts**](docs/Api/ProductDiscountsApi.md#listproductdiscounts) | **GET** /rest/v2/discounts/products | List all Product Discounts
*ProductDiscountsApi* | [**updateProductDiscount**](docs/Api/ProductDiscountsApi.md#updateproductdiscount) | **PATCH** /rest/v2/discounts/products/{discount_id} | Update a Product Discount
*ProductInterestBundlesApi* | [**addProductInterest**](docs/Api/ProductInterestBundlesApi.md#addproductinterest) | **POST** /rest/v2/productInterestBundles/{id}/interests | Create a Product Interest in an existing Bundle
*ProductInterestBundlesApi* | [**createProductInterestBundle**](docs/Api/ProductInterestBundlesApi.md#createproductinterestbundle) | **POST** /rest/v2/productInterestBundles | Create a Product Interest Bundle
*ProductInterestBundlesApi* | [**deleteProductInterestBundle**](docs/Api/ProductInterestBundlesApi.md#deleteproductinterestbundle) | **DELETE** /rest/v2/productInterestBundles/{id} | Delete a Product Interest Bundle
*ProductInterestBundlesApi* | [**getProductInterestBundle**](docs/Api/ProductInterestBundlesApi.md#getproductinterestbundle) | **GET** /rest/v2/productInterestBundles/{id} | Get a Product Interest Bundle
*ProductInterestBundlesApi* | [**listProductInterestBundles**](docs/Api/ProductInterestBundlesApi.md#listproductinterestbundles) | **GET** /rest/v2/productInterestBundles | List Product Interest Bundles
*ProductInterestBundlesApi* | [**removeProductInterest**](docs/Api/ProductInterestBundlesApi.md#removeproductinterest) | **DELETE** /rest/v2/productInterestBundles/{id}/interests/{interest_id} | Delete a Product Interest from an existing Bundle
*ProductInterestBundlesApi* | [**updateProductInterest**](docs/Api/ProductInterestBundlesApi.md#updateproductinterest) | **PATCH** /rest/v2/productInterestBundles/{id}/interests/{interest_id} | Update a Product Interest in an existing Bundle
*ProductInterestBundlesApi* | [**updateProductInterestBundle**](docs/Api/ProductInterestBundlesApi.md#updateproductinterestbundle) | **PATCH** /rest/v2/productInterestBundles/{id} | Update a Product Interest Bundle
*ProductsApi* | [**addProductOptionListOptionValue**](docs/Api/ProductsApi.md#addproductoptionlistoptionvalue) | **POST** /rest/v2/products/{product_id}/options/{product_option_id}/listItems | Add a Product Option List Option Value
*ProductsApi* | [**adjustInventory**](docs/Api/ProductsApi.md#adjustinventory) | **POST** /rest/v2/products/{product_id}:adjustInventory | Adjust Inventory of a Product
*ProductsApi* | [**createProduct**](docs/Api/ProductsApi.md#createproduct) | **POST** /rest/v2/products | Create a Product
*ProductsApi* | [**createProductImage**](docs/Api/ProductsApi.md#createproductimage) | **POST** /rest/v2/products/{product_id}/images | Create the Product Image
*ProductsApi* | [**createProductOption**](docs/Api/ProductsApi.md#createproductoption) | **POST** /rest/v2/products/{product_id}/options | Create a Product Option
*ProductsApi* | [**deleteProduct**](docs/Api/ProductsApi.md#deleteproduct) | **DELETE** /rest/v2/products/{product_id} | Delete a Product
*ProductsApi* | [**deleteProductImage**](docs/Api/ProductsApi.md#deleteproductimage) | **DELETE** /rest/v2/products/{product_id}/images | Delete the Product Image
*ProductsApi* | [**deleteProductOption**](docs/Api/ProductsApi.md#deleteproductoption) | **DELETE** /rest/v2/products/{product_id}/options/{product_option_id} | Delete a Product Option
*ProductsApi* | [**deleteProductOptionListOptionValue**](docs/Api/ProductsApi.md#deleteproductoptionlistoptionvalue) | **DELETE** /rest/v2/products/{product_id}/options/{product_option_id}/listItems/{item_id} | Delete a Product Option List Item
*ProductsApi* | [**getFileData**](docs/Api/ProductsApi.md#getfiledata) | **GET** /rest/v2/products/{product_id}/images/legacyImageData | Retrieve Product Legacy Image Data
*ProductsApi* | [**getProduct**](docs/Api/ProductsApi.md#getproduct) | **GET** /rest/v2/products/{product_id} | Get a Product
*ProductsApi* | [**getProductOption**](docs/Api/ProductsApi.md#getproductoption) | **GET** /rest/v2/products/{product_id}/options/{product_option_id} | Get Product Option
*ProductsApi* | [**listProductOptions**](docs/Api/ProductsApi.md#listproductoptions) | **GET** /rest/v2/products/{product_id}/options | List Product Options
*ProductsApi* | [**listProducts**](docs/Api/ProductsApi.md#listproducts) | **GET** /rest/v2/products | List Products
*ProductsApi* | [**updateProduct**](docs/Api/ProductsApi.md#updateproduct) | **PATCH** /rest/v2/products/{product_id} | Update a Product
*ProductsApi* | [**updateProductOption**](docs/Api/ProductsApi.md#updateproductoption) | **PATCH** /rest/v2/products/{product_id}/options/{product_option_id} | Updates a Product Option
*ProductsApi* | [**updateProductOptionListOptionValue**](docs/Api/ProductsApi.md#updateproductoptionlistoptionvalue) | **PATCH** /rest/v2/products/{product_id}/options/{product_option_id}/listItems/{item_id} | Updates a Product Option List Option Value
*ReferralApi* | [**createReferral**](docs/Api/ReferralApi.md#createreferral) | **POST** /rest/v2/referrals | Create a Referral
*ReferralApi* | [**listReferrals**](docs/Api/ReferralApi.md#listreferrals) | **GET** /rest/v2/referrals | List Referrals
*ReportingApi* | [**listReports**](docs/Api/ReportingApi.md#listreports) | **GET** /rest/v2/reporting/reports | List Reports
*ReportingApi* | [**retrieveReport**](docs/Api/ReportingApi.md#retrievereport) | **GET** /rest/v2/reporting/reports/{report_id} | Retrieve Report
*ReportingApi* | [**retrieveReportModel**](docs/Api/ReportingApi.md#retrievereportmodel) | **GET** /rest/v2/reporting/reports/{report_id}/model | Retrieve Report Model
*ReportingApi* | [**runReport**](docs/Api/ReportingApi.md#runreport) | **POST** /rest/v2/reporting/reports/{report_id}:run | Run a Report
*SalesApi* | [**listPayments**](docs/Api/SalesApi.md#listpayments) | **GET** /rest/v2/sales/payments | List Payments
*SalesApi* | [**listTransactions**](docs/Api/SalesApi.md#listtransactions) | **GET** /rest/v2/sales/transactions | List Transactions
*SalesApi* | [**setMerchantGatewayAsDefault**](docs/Api/SalesApi.md#setmerchantgatewayasdefault) | **POST** /rest/v2/sales/merchants/{id}:setDefault | Set default Merchant Account
*SettingsApi* | [**getApplicationConfigurations**](docs/Api/SettingsApi.md#getapplicationconfigurations) | **GET** /rest/v2/settings/applications:getConfiguration | Get Application Configuration
*SettingsApi* | [**getContactOptionTypes**](docs/Api/SettingsApi.md#getcontactoptiontypes) | **GET** /rest/v2/settings/contactOptionTypes | Get Contact Option types
*SettingsApi* | [**isApplicationEnabled**](docs/Api/SettingsApi.md#isapplicationenabled) | **GET** /rest/v2/settings/applications:isEnabled | Get Application Status
*ShippingApi* | [**listShippingMethods**](docs/Api/ShippingApi.md#listshippingmethods) | **GET** /rest/v2/shipping | List Shipping methods
*ShippingDiscountsApi* | [**createShippingDiscount**](docs/Api/ShippingDiscountsApi.md#createshippingdiscount) | **POST** /rest/v2/discounts/shipping | Create a Shipping Discount
*ShippingDiscountsApi* | [**createShippingDiscountCriteria**](docs/Api/ShippingDiscountsApi.md#createshippingdiscountcriteria) | **POST** /rest/v2/discounts/shipping/{discount_id}/criteria | Create a Shipping Discount Criteria
*ShippingDiscountsApi* | [**deleteShippingDiscount**](docs/Api/ShippingDiscountsApi.md#deleteshippingdiscount) | **DELETE** /rest/v2/discounts/shipping/{discount_id} | Delete a Shipping Discount
*ShippingDiscountsApi* | [**deleteShippingDiscountCriteria**](docs/Api/ShippingDiscountsApi.md#deleteshippingdiscountcriteria) | **DELETE** /rest/v2/discounts/shipping/{discount_id}/criteria/{criteria_id} | Delete a Shipping Discount Criteria
*ShippingDiscountsApi* | [**getShippingDiscount**](docs/Api/ShippingDiscountsApi.md#getshippingdiscount) | **GET** /rest/v2/discounts/shipping/{discount_id} | Retrieve a Shipping Discount
*ShippingDiscountsApi* | [**listShippingDiscounts**](docs/Api/ShippingDiscountsApi.md#listshippingdiscounts) | **GET** /rest/v2/discounts/shipping | List all Shipping Discounts
*ShippingDiscountsApi* | [**updateShippingDiscount**](docs/Api/ShippingDiscountsApi.md#updateshippingdiscount) | **PATCH** /rest/v2/discounts/shipping/{discount_id} | Update a Shipping Discount
*SubscriptionPlansApi* | [**createSubscriptionPlans**](docs/Api/SubscriptionPlansApi.md#createsubscriptionplans) | **POST** /rest/v2/products/{product_id}/subscriptions | Create Subscription Plan
*SubscriptionPlansApi* | [**deleteSubscriptionPlan**](docs/Api/SubscriptionPlansApi.md#deletesubscriptionplan) | **DELETE** /rest/v2/products/{product_id}/subscriptions/{subscription_plan_id} | Delete Subscription Plan
*SubscriptionPlansApi* | [**fetchSubscriptionPlan**](docs/Api/SubscriptionPlansApi.md#fetchsubscriptionplan) | **GET** /rest/v2/products/{product_id}/subscriptions/{subscription_plan_id} | Get Subscription Plan
*SubscriptionPlansApi* | [**listSubscriptionPlans**](docs/Api/SubscriptionPlansApi.md#listsubscriptionplans) | **GET** /rest/v2/products/{product_id}/subscriptions | List Subscription Plans
*SubscriptionPlansApi* | [**updateSubscriptionPlan**](docs/Api/SubscriptionPlansApi.md#updatesubscriptionplan) | **PATCH** /rest/v2/products/{product_id}/subscriptions/{subscription_plan_id} | Update Subscription Plan
*SubscriptionsApi* | [**cancelSubscription**](docs/Api/SubscriptionsApi.md#cancelsubscription) | **POST** /rest/v2/subscriptions/{subscription_id}:deactivate | Cancel Subscription
*SubscriptionsApi* | [**createSubscription**](docs/Api/SubscriptionsApi.md#createsubscription) | **POST** /rest/v2/subscriptions | Create Subscription
*SubscriptionsApi* | [**createSubscriptionCustomField**](docs/Api/SubscriptionsApi.md#createsubscriptioncustomfield) | **POST** /rest/v2/subscriptions/model/customFields | Create a Subscription Custom Field
*SubscriptionsApi* | [**createSubscriptionCustomFieldGroup**](docs/Api/SubscriptionsApi.md#createsubscriptioncustomfieldgroup) | **POST** /rest/v2/subscriptions/model/customFields/groups | Create a Subscription Custom Field Group
*SubscriptionsApi* | [**createSubscriptionCustomFieldTab**](docs/Api/SubscriptionsApi.md#createsubscriptioncustomfieldtab) | **POST** /rest/v2/subscriptions/model/customFields/tabs | Create a Subscription Custom Field Tab
*SubscriptionsApi* | [**deleteSubscriptionCustomField**](docs/Api/SubscriptionsApi.md#deletesubscriptioncustomfield) | **DELETE** /rest/v2/subscriptions/model/customFields/{custom_field_id} | Delete a Subscription Custom Field
*SubscriptionsApi* | [**deleteSubscriptionCustomFieldGroup**](docs/Api/SubscriptionsApi.md#deletesubscriptioncustomfieldgroup) | **DELETE** /rest/v2/subscriptions/model/customFields/groups/{group_id} | Delete a Subscription Custom Field Group
*SubscriptionsApi* | [**deleteSubscriptionCustomFieldTab**](docs/Api/SubscriptionsApi.md#deletesubscriptioncustomfieldtab) | **DELETE** /rest/v2/subscriptions/model/customFields/tabs/{tab_id} | Delete a Subscription Custom Field Tab
*SubscriptionsApi* | [**getSubscription**](docs/Api/SubscriptionsApi.md#getsubscription) | **GET** /rest/v2/subscriptions/{subscription_id} | Retrieve a Subscription
*SubscriptionsApi* | [**getSubscriptionCustomFieldGroup**](docs/Api/SubscriptionsApi.md#getsubscriptioncustomfieldgroup) | **GET** /rest/v2/subscriptions/model/customFields/groups/{group_id} | Retrieve a Subscription Custom Field Group
*SubscriptionsApi* | [**getSubscriptionCustomFieldTab**](docs/Api/SubscriptionsApi.md#getsubscriptioncustomfieldtab) | **GET** /rest/v2/subscriptions/model/customFields/tabs/{tab_id} | Retrieve a Subscription Custom Field Tab
*SubscriptionsApi* | [**invoiceSubscription**](docs/Api/SubscriptionsApi.md#invoicesubscription) | **POST** /rest/v2/subscriptions/{subscription_id}:invoice | Invoice a Subscription
*SubscriptionsApi* | [**listSubscriptionCustomFieldGroups**](docs/Api/SubscriptionsApi.md#listsubscriptioncustomfieldgroups) | **GET** /rest/v2/subscriptions/model/customFields/groups | List Subscription Custom Field Groups
*SubscriptionsApi* | [**listSubscriptionCustomFieldTabs**](docs/Api/SubscriptionsApi.md#listsubscriptioncustomfieldtabs) | **GET** /rest/v2/subscriptions/model/customFields/tabs | List Subscription Custom Field Tabs
*SubscriptionsApi* | [**listSubscriptions**](docs/Api/SubscriptionsApi.md#listsubscriptions) | **GET** /rest/v2/subscriptions | List Subscriptions
*SubscriptionsApi* | [**retrieveSubscriptionCustomFieldModel**](docs/Api/SubscriptionsApi.md#retrievesubscriptioncustomfieldmodel) | **GET** /rest/v2/subscriptions/model | Retrieve Subscription Custom Field Model
*SubscriptionsApi* | [**updateSubscription**](docs/Api/SubscriptionsApi.md#updatesubscription) | **PATCH** /rest/v2/subscriptions/{subscription_id} | Update a Subscription
*SubscriptionsApi* | [**updateSubscriptionCustomField**](docs/Api/SubscriptionsApi.md#updatesubscriptioncustomfield) | **PATCH** /rest/v2/subscriptions/model/customFields/{custom_field_id} | Update a Subscription Custom Field
*SubscriptionsApi* | [**updateSubscriptionCustomFieldGroup**](docs/Api/SubscriptionsApi.md#updatesubscriptioncustomfieldgroup) | **PATCH** /rest/v2/subscriptions/model/customFields/groups/{group_id} | Update a Subscription Custom Field Group
*SubscriptionsApi* | [**updateSubscriptionCustomFieldTab**](docs/Api/SubscriptionsApi.md#updatesubscriptioncustomfieldtab) | **PATCH** /rest/v2/subscriptions/model/customFields/tabs/{tab_id} | Update a Subscription Custom Field Tab
*TagsApi* | [**applyTags**](docs/Api/TagsApi.md#applytags) | **POST** /rest/v2/tags/{tag_id}/contacts:applyTags | Apply Tag
*TagsApi* | [**countContactsForTag**](docs/Api/TagsApi.md#countcontactsfortag) | **GET** /rest/v2/tags/{tag_id}/contacts/count | Tag Contact Count
*TagsApi* | [**createTag**](docs/Api/TagsApi.md#createtag) | **POST** /rest/v2/tags | Create Tag
*TagsApi* | [**createTagCategory**](docs/Api/TagsApi.md#createtagcategory) | **POST** /rest/v2/tags/categories | Create Tag Category
*TagsApi* | [**deleteTag**](docs/Api/TagsApi.md#deletetag) | **DELETE** /rest/v2/tags/{tag_id} | Delete Tag
*TagsApi* | [**deleteTagCategory**](docs/Api/TagsApi.md#deletetagcategory) | **DELETE** /rest/v2/tags/categories/{tag_category_id} | Delete Tag Category
*TagsApi* | [**getCategory**](docs/Api/TagsApi.md#getcategory) | **GET** /rest/v2/tags/categories/{tag_category_id} | Retrieve a Tag Category
*TagsApi* | [**getTag**](docs/Api/TagsApi.md#gettag) | **GET** /rest/v2/tags/{tag_id} | Retrieve a Tag
*TagsApi* | [**listCompaniesForTagId**](docs/Api/TagsApi.md#listcompaniesfortagid) | **GET** /rest/v2/tags/{tag_id}/companies | List Tagged Companies
*TagsApi* | [**listContactsAcrossTags**](docs/Api/TagsApi.md#listcontactsacrosstags) | **GET** /rest/v2/tags/-/contacts | List Tag&#39;s Contacts
*TagsApi* | [**listContactsWithTagId**](docs/Api/TagsApi.md#listcontactswithtagid) | **GET** /rest/v2/tags/{tag_id}/contacts | List Tagged Contacts
*TagsApi* | [**listTagCategories**](docs/Api/TagsApi.md#listtagcategories) | **GET** /rest/v2/tags/categories | List Tag Categories
*TagsApi* | [**listTags**](docs/Api/TagsApi.md#listtags) | **GET** /rest/v2/tags | List Tags
*TagsApi* | [**removeTags**](docs/Api/TagsApi.md#removetags) | **POST** /rest/v2/tags/{tag_id}/contacts:removeTags | Remove Tags
*TagsApi* | [**updateTag**](docs/Api/TagsApi.md#updatetag) | **PATCH** /rest/v2/tags/{tag_id} | Update a Tag
*TagsApi* | [**updateTagCategory**](docs/Api/TagsApi.md#updatetagcategory) | **PATCH** /rest/v2/tags/categories/{tag_category_id} | Update a Tag Category
*TaskApi* | [**createTask**](docs/Api/TaskApi.md#createtask) | **POST** /rest/v2/tasks | Create a Task
*TaskApi* | [**createTaskCustomField**](docs/Api/TaskApi.md#createtaskcustomfield) | **POST** /rest/v2/tasks/model/customFields | Create a Custom Field
*TaskApi* | [**createTaskCustomFieldGroup**](docs/Api/TaskApi.md#createtaskcustomfieldgroup) | **POST** /rest/v2/tasks/model/customFields/groups | Create a Task Custom Field Group
*TaskApi* | [**createTaskCustomFieldTab**](docs/Api/TaskApi.md#createtaskcustomfieldtab) | **POST** /rest/v2/tasks/model/customFields/tabs | Create a Task Custom Field Tab
*TaskApi* | [**deleteTask**](docs/Api/TaskApi.md#deletetask) | **DELETE** /rest/v2/tasks/{task_id} | Delete a Task
*TaskApi* | [**deleteTaskCustomField**](docs/Api/TaskApi.md#deletetaskcustomfield) | **DELETE** /rest/v2/tasks/model/customFields/{custom_field_id} | Delete a Custom Field
*TaskApi* | [**deleteTaskCustomFieldGroup**](docs/Api/TaskApi.md#deletetaskcustomfieldgroup) | **DELETE** /rest/v2/tasks/model/customFields/groups/{group_id} | Delete a Task Custom Field Group
*TaskApi* | [**deleteTaskCustomFieldTab**](docs/Api/TaskApi.md#deletetaskcustomfieldtab) | **DELETE** /rest/v2/tasks/model/customFields/tabs/{tab_id} | Delete a Task Custom Field Tab
*TaskApi* | [**getTask**](docs/Api/TaskApi.md#gettask) | **GET** /rest/v2/tasks/{task_id} | Retrieve a Task
*TaskApi* | [**getTaskCustomFieldGroup**](docs/Api/TaskApi.md#gettaskcustomfieldgroup) | **GET** /rest/v2/tasks/model/customFields/groups/{group_id} | Retrieve a Task Custom Field Group
*TaskApi* | [**getTaskCustomFieldTab**](docs/Api/TaskApi.md#gettaskcustomfieldtab) | **GET** /rest/v2/tasks/model/customFields/tabs/{tab_id} | Retrieve a Task Custom Field Tab
*TaskApi* | [**listTaskCustomFieldGroups**](docs/Api/TaskApi.md#listtaskcustomfieldgroups) | **GET** /rest/v2/tasks/model/customFields/groups | List Task Custom Field Groups
*TaskApi* | [**listTaskCustomFieldTabs**](docs/Api/TaskApi.md#listtaskcustomfieldtabs) | **GET** /rest/v2/tasks/model/customFields/tabs | List Task Custom Field Tabs
*TaskApi* | [**listTasks**](docs/Api/TaskApi.md#listtasks) | **GET** /rest/v2/tasks | List Tasks
*TaskApi* | [**retrieveTaskModel**](docs/Api/TaskApi.md#retrievetaskmodel) | **GET** /rest/v2/tasks/model | Retrieve Task Model
*TaskApi* | [**updateTask**](docs/Api/TaskApi.md#updatetask) | **PATCH** /rest/v2/tasks/{task_id} | Update a Task
*TaskApi* | [**updateTaskCustomField**](docs/Api/TaskApi.md#updatetaskcustomfield) | **PATCH** /rest/v2/tasks/model/customFields/{custom_field_id} | Update a Task&#39;s Custom Field
*TaskApi* | [**updateTaskCustomFieldGroup**](docs/Api/TaskApi.md#updatetaskcustomfieldgroup) | **PATCH** /rest/v2/tasks/model/customFields/groups/{group_id} | Update a Task Custom Field Group
*TaskApi* | [**updateTaskCustomFieldTab**](docs/Api/TaskApi.md#updatetaskcustomfieldtab) | **PATCH** /rest/v2/tasks/model/customFields/tabs/{tab_id} | Update a Task Custom Field Tab
*TaskAppointmentsApi* | [**listAppointments**](docs/Api/TaskAppointmentsApi.md#listappointments) | **GET** /rest/v2/taskAppointments | List Task Appointments
*UserGroupsApi* | [**getUserGroup**](docs/Api/UserGroupsApi.md#getusergroup) | **GET** /rest/v2/userGroups/{user_group_id} | Retrieve a User Group
*UserGroupsApi* | [**listUserGroups**](docs/Api/UserGroupsApi.md#listusergroups) | **GET** /rest/v2/userGroups | List User Groups
*UsersApi* | [**getUserById**](docs/Api/UsersApi.md#getuserbyid) | **GET** /rest/v2/users/{user_id} | Get User
*UsersApi* | [**getUserInfo**](docs/Api/UsersApi.md#getuserinfo) | **GET** /rest/v2/oauth/connect/userinfo | Retrieve User Info
*UsersApi* | [**getUserSignature**](docs/Api/UsersApi.md#getusersignature) | **GET** /rest/v2/users/{user_id}/signature | Get User email signature
*UsersApi* | [**listPaginatedUsers**](docs/Api/UsersApi.md#listpaginatedusers) | **GET** /rest/v2/users | List Users
*UsersApi* | [**updateUser**](docs/Api/UsersApi.md#updateuser) | **PATCH** /rest/v2/users/{user_id} | Update User
*WebformsApi* | [**getHtml**](docs/Api/WebformsApi.md#gethtml) | **GET** /rest/v2/webforms/{webform_id}:data | Get Webform HTML
*WebformsApi* | [**listWebforms**](docs/Api/WebformsApi.md#listwebforms) | **GET** /rest/v2/webforms | List Webforms with filter

## Models

- [AchieveGoalRequest](docs/Model/AchieveGoalRequest.md)
- [AchieveGoalResponse](docs/Model/AchieveGoalResponse.md)
- [AchieveIntegrationsWordPressOptInOptionGoalRequest](docs/Model/AchieveIntegrationsWordPressOptInOptionGoalRequest.md)
- [AchieveWordPressOptInGoalResult](docs/Model/AchieveWordPressOptInGoalResult.md)
- [AddContactsToSequenceRequest](docs/Model/AddContactsToSequenceRequest.md)
- [AddContactsToSequenceResponse](docs/Model/AddContactsToSequenceResponse.md)
- [AddProductInterestRequest](docs/Model/AddProductInterestRequest.md)
- [AddToAutomationSequenceRequest](docs/Model/AddToAutomationSequenceRequest.md)
- [AddToAutomationSequenceResponse](docs/Model/AddToAutomationSequenceResponse.md)
- [Address](docs/Model/Address.md)
- [AddressInformation](docs/Model/AddressInformation.md)
- [AddressRequest](docs/Model/AddressRequest.md)
- [AffiliateAddToProgramRequest](docs/Model/AffiliateAddToProgramRequest.md)
- [AffiliateCommission](docs/Model/AffiliateCommission.md)
- [AffiliateCommissionEarned](docs/Model/AffiliateCommissionEarned.md)
- [AffiliateCommissionProgramResponse](docs/Model/AffiliateCommissionProgramResponse.md)
- [AffiliateLink](docs/Model/AffiliateLink.md)
- [AffiliateProgramResource](docs/Model/AffiliateProgramResource.md)
- [AffiliateProgramV2](docs/Model/AffiliateProgramV2.md)
- [AffiliateRemoveFromProgramRequest](docs/Model/AffiliateRemoveFromProgramRequest.md)
- [AffiliateSummaryRecord](docs/Model/AffiliateSummaryRecord.md)
- [ApplicationCompany](docs/Model/ApplicationCompany.md)
- [ApplicationConfigurationModuleAffiliate](docs/Model/ApplicationConfigurationModuleAffiliate.md)
- [ApplicationConfigurationModuleAffiliateCommission](docs/Model/ApplicationConfigurationModuleAffiliateCommission.md)
- [ApplicationConfigurationModuleApplication](docs/Model/ApplicationConfigurationModuleApplication.md)
- [ApplicationConfigurationModuleAppointment](docs/Model/ApplicationConfigurationModuleAppointment.md)
- [ApplicationConfigurationModuleContact](docs/Model/ApplicationConfigurationModuleContact.md)
- [ApplicationConfigurationModuleContactAddressLabels](docs/Model/ApplicationConfigurationModuleContactAddressLabels.md)
- [ApplicationConfigurationModuleEcommerce](docs/Model/ApplicationConfigurationModuleEcommerce.md)
- [ApplicationConfigurationModuleEmail](docs/Model/ApplicationConfigurationModuleEmail.md)
- [ApplicationConfigurationModuleForms](docs/Model/ApplicationConfigurationModuleForms.md)
- [ApplicationConfigurationModuleFulfillment](docs/Model/ApplicationConfigurationModuleFulfillment.md)
- [ApplicationConfigurationModuleInvoice](docs/Model/ApplicationConfigurationModuleInvoice.md)
- [ApplicationConfigurationModuleNote](docs/Model/ApplicationConfigurationModuleNote.md)
- [ApplicationConfigurationModuleOpportunity](docs/Model/ApplicationConfigurationModuleOpportunity.md)
- [ApplicationConfigurationModuleOpportunityStates](docs/Model/ApplicationConfigurationModuleOpportunityStates.md)
- [ApplicationConfigurationModuleOpportunityStatesActive](docs/Model/ApplicationConfigurationModuleOpportunityStatesActive.md)
- [ApplicationConfigurationModuleOpportunityStatesLoss](docs/Model/ApplicationConfigurationModuleOpportunityStatesLoss.md)
- [ApplicationConfigurationModuleOpportunityStatesWin](docs/Model/ApplicationConfigurationModuleOpportunityStatesWin.md)
- [ApplicationConfigurationModuleTask](docs/Model/ApplicationConfigurationModuleTask.md)
- [ApplicationConfigurationModuleTemplate](docs/Model/ApplicationConfigurationModuleTemplate.md)
- [ApplicationFeaturesEnabled](docs/Model/ApplicationFeaturesEnabled.md)
- [AppliedTag](docs/Model/AppliedTag.md)
- [ApplyCommissionRequest](docs/Model/ApplyCommissionRequest.md)
- [ApplyRemoveTagRequest](docs/Model/ApplyRemoveTagRequest.md)
- [ApplyTagsResponse](docs/Model/ApplyTagsResponse.md)
- [AssignAutomationCategoryRequest](docs/Model/AssignAutomationCategoryRequest.md)
- [AssignProductsRequest](docs/Model/AssignProductsRequest.md)
- [AssignedProducts](docs/Model/AssignedProducts.md)
- [Automation](docs/Model/Automation.md)
- [AutomationCategory](docs/Model/AutomationCategory.md)
- [AutomationLockStatus](docs/Model/AutomationLockStatus.md)
- [BasicCompany](docs/Model/BasicCompany.md)
- [BasicContact](docs/Model/BasicContact.md)
- [BasicUser](docs/Model/BasicUser.md)
- [BatchUnpublishAutomationRequest](docs/Model/BatchUnpublishAutomationRequest.md)
- [BusinessProfileAddressRequest](docs/Model/BusinessProfileAddressRequest.md)
- [BusinessProfileAddressResponse](docs/Model/BusinessProfileAddressResponse.md)
- [Campaign](docs/Model/Campaign.md)
- [CancelSubscriptionRequest](docs/Model/CancelSubscriptionRequest.md)
- [CardInfo](docs/Model/CardInfo.md)
- [CategoryDiscount](docs/Model/CategoryDiscount.md)
- [CategoryDiscountCriteriaRequest](docs/Model/CategoryDiscountCriteriaRequest.md)
- [CategoryDiscountCriteriaResponse](docs/Model/CategoryDiscountCriteriaResponse.md)
- [CategoryReference](docs/Model/CategoryReference.md)
- [CheckListItemDetails](docs/Model/CheckListItemDetails.md)
- [ChecklistItem](docs/Model/ChecklistItem.md)
- [CommissionItem](docs/Model/CommissionItem.md)
- [CommissionItemRequest](docs/Model/CommissionItemRequest.md)
- [Company](docs/Model/Company.md)
- [Contact](docs/Model/Contact.md)
- [ContactLink](docs/Model/ContactLink.md)
- [ContactLinkType](docs/Model/ContactLinkType.md)
- [ContactUtmResponse](docs/Model/ContactUtmResponse.md)
- [Country](docs/Model/Country.md)
- [CountryCodes](docs/Model/CountryCodes.md)
- [CreateAffiliateRequest](docs/Model/CreateAffiliateRequest.md)
- [CreateAutomationCategoryRequest](docs/Model/CreateAutomationCategoryRequest.md)
- [CreateCategoryDiscountCriteria](docs/Model/CreateCategoryDiscountCriteria.md)
- [CreateCategoryDiscountRequest](docs/Model/CreateCategoryDiscountRequest.md)
- [CreateCommissionProgramRequest](docs/Model/CreateCommissionProgramRequest.md)
- [CreateCompanyRequest](docs/Model/CreateCompanyRequest.md)
- [CreateContactLinkTypeRequest](docs/Model/CreateContactLinkTypeRequest.md)
- [CreateContactUtmPropertiesRequest](docs/Model/CreateContactUtmPropertiesRequest.md)
- [CreateCustomFieldGroupRequest](docs/Model/CreateCustomFieldGroupRequest.md)
- [CreateCustomFieldOptionRequest](docs/Model/CreateCustomFieldOptionRequest.md)
- [CreateCustomFieldRequest](docs/Model/CreateCustomFieldRequest.md)
- [CreateCustomFieldResponse](docs/Model/CreateCustomFieldResponse.md)
- [CreateCustomFieldTabRequest](docs/Model/CreateCustomFieldTabRequest.md)
- [CreateDefaultCommissionProgramRequest](docs/Model/CreateDefaultCommissionProgramRequest.md)
- [CreateEmailSentRequest](docs/Model/CreateEmailSentRequest.md)
- [CreateEmailsSentRequest](docs/Model/CreateEmailsSentRequest.md)
- [CreateFreeTrialDiscountCriteria](docs/Model/CreateFreeTrialDiscountCriteria.md)
- [CreateFreeTrialDiscountRequest](docs/Model/CreateFreeTrialDiscountRequest.md)
- [CreateIntegrationsWordPressOptInOption](docs/Model/CreateIntegrationsWordPressOptInOption.md)
- [CreateLeadSourceExpenseRequest](docs/Model/CreateLeadSourceExpenseRequest.md)
- [CreateLeadSourceRecurringExpenseRequest](docs/Model/CreateLeadSourceRecurringExpenseRequest.md)
- [CreateLeadSourceRequest](docs/Model/CreateLeadSourceRequest.md)
- [CreateNoteRequest](docs/Model/CreateNoteRequest.md)
- [CreateOpportunityRequest](docs/Model/CreateOpportunityRequest.md)
- [CreateOpportunityStageChecklistItem](docs/Model/CreateOpportunityStageChecklistItem.md)
- [CreateOpportunityStageRequest](docs/Model/CreateOpportunityStageRequest.md)
- [CreateOrUpdateAffiliateLinkRequest](docs/Model/CreateOrUpdateAffiliateLinkRequest.md)
- [CreateOrderItemRequest](docs/Model/CreateOrderItemRequest.md)
- [CreateOrderTotalDiscountCriteria](docs/Model/CreateOrderTotalDiscountCriteria.md)
- [CreateOrderTotalDiscountRequest](docs/Model/CreateOrderTotalDiscountRequest.md)
- [CreatePaymentMethodConfigRequest](docs/Model/CreatePaymentMethodConfigRequest.md)
- [CreateProductCategoryRequest](docs/Model/CreateProductCategoryRequest.md)
- [CreateProductCommissionProgramRequest](docs/Model/CreateProductCommissionProgramRequest.md)
- [CreateProductDiscountCriteria](docs/Model/CreateProductDiscountCriteria.md)
- [CreateProductDiscountRequest](docs/Model/CreateProductDiscountRequest.md)
- [CreateProductInterestBundleRequest](docs/Model/CreateProductInterestBundleRequest.md)
- [CreateProductOptionListOption](docs/Model/CreateProductOptionListOption.md)
- [CreateProductOptionRequest](docs/Model/CreateProductOptionRequest.md)
- [CreateProductOptionTextOption](docs/Model/CreateProductOptionTextOption.md)
- [CreateProductRequestDetail](docs/Model/CreateProductRequestDetail.md)
- [CreateProgramResourceRequest](docs/Model/CreateProgramResourceRequest.md)
- [CreateReferralRequest](docs/Model/CreateReferralRequest.md)
- [CreateShippingDiscountCriteria](docs/Model/CreateShippingDiscountCriteria.md)
- [CreateShippingDiscountRequest](docs/Model/CreateShippingDiscountRequest.md)
- [CreateSubscriptionCommissionProgramRequest](docs/Model/CreateSubscriptionCommissionProgramRequest.md)
- [CreateSubscriptionPlanRequest](docs/Model/CreateSubscriptionPlanRequest.md)
- [CreateSubscriptionRequest](docs/Model/CreateSubscriptionRequest.md)
- [CreateTaskRequest](docs/Model/CreateTaskRequest.md)
- [CreateUpdateContactRequest](docs/Model/CreateUpdateContactRequest.md)
- [CreateUpdateLeadSourceCategoryRequest](docs/Model/CreateUpdateLeadSourceCategoryRequest.md)
- [CreateUpdateTagCategoryRequest](docs/Model/CreateUpdateTagCategoryRequest.md)
- [CreateUpdateTagRequest](docs/Model/CreateUpdateTagRequest.md)
- [CreateUpdateTaskRequest](docs/Model/CreateUpdateTaskRequest.md)
- [CurrencyValue](docs/Model/CurrencyValue.md)
- [CurrencyValueDetail](docs/Model/CurrencyValueDetail.md)
- [CurrencyValueList](docs/Model/CurrencyValueList.md)
- [CustomField](docs/Model/CustomField.md)
- [CustomFieldGroup](docs/Model/CustomFieldGroup.md)
- [CustomFieldMetaData](docs/Model/CustomFieldMetaData.md)
- [CustomFieldOption](docs/Model/CustomFieldOption.md)
- [CustomFieldTab](docs/Model/CustomFieldTab.md)
- [CustomFieldValue](docs/Model/CustomFieldValue.md)
- [CustomFieldValueObject](docs/Model/CustomFieldValueObject.md)
- [DefaultCommission](docs/Model/DefaultCommission.md)
- [DeleteEmailsRequest](docs/Model/DeleteEmailsRequest.md)
- [DeleteEmailsResponse](docs/Model/DeleteEmailsResponse.md)
- [DeleteProgramCommissionRequest](docs/Model/DeleteProgramCommissionRequest.md)
- [DeleteSubscriptionPlanCommissionRequest](docs/Model/DeleteSubscriptionPlanCommissionRequest.md)
- [Discount](docs/Model/Discount.md)
- [DiscountCriteria](docs/Model/DiscountCriteria.md)
- [EmailAddress](docs/Model/EmailAddress.md)
- [EmailAddressRequest](docs/Model/EmailAddressRequest.md)
- [EmailSendRequest](docs/Model/EmailSendRequest.md)
- [EmailSendRequestAttachment](docs/Model/EmailSendRequestAttachment.md)
- [EmailSendTemplateRequest](docs/Model/EmailSendTemplateRequest.md)
- [EmailSent](docs/Model/EmailSent.md)
- [EmailSentCreateError](docs/Model/EmailSentCreateError.md)
- [EmailSentWithContent](docs/Model/EmailSentWithContent.md)
- [EmailTemplate](docs/Model/EmailTemplate.md)
- [EmailTemplateSummary](docs/Model/EmailTemplateSummary.md)
- [EmailsSentList](docs/Model/EmailsSentList.md)
- [Error](docs/Model/Error.md)
- [ErrorDetails](docs/Model/ErrorDetails.md)
- [FaxNumber](docs/Model/FaxNumber.md)
- [FileMetadata](docs/Model/FileMetadata.md)
- [FileOperationRequest](docs/Model/FileOperationRequest.md)
- [FlowEventResultDTO](docs/Model/FlowEventResultDTO.md)
- [FreeTrialDiscount](docs/Model/FreeTrialDiscount.md)
- [FreeTrialDiscountCriteriaResponse](docs/Model/FreeTrialDiscountCriteriaResponse.md)
- [GetApplicationEnabledStatusResponse](docs/Model/GetApplicationEnabledStatusResponse.md)
- [GetBusinessProfileResponse](docs/Model/GetBusinessProfileResponse.md)
- [GetContactOptionTypesResponse](docs/Model/GetContactOptionTypesResponse.md)
- [GetNoteResponse](docs/Model/GetNoteResponse.md)
- [GetRestCommissionProgram](docs/Model/GetRestCommissionProgram.md)
- [GetSettingsResponse](docs/Model/GetSettingsResponse.md)
- [GetTagCategoryResponse](docs/Model/GetTagCategoryResponse.md)
- [GetUserInfoResponse](docs/Model/GetUserInfoResponse.md)
- [Goal](docs/Model/Goal.md)
- [GoalEventResultDTO](docs/Model/GoalEventResultDTO.md)
- [HistoricalCounts](docs/Model/HistoricalCounts.md)
- [InvoiceFile](docs/Model/InvoiceFile.md)
- [InvoiceOrderPayment](docs/Model/InvoiceOrderPayment.md)
- [Item](docs/Model/Item.md)
- [LeadScore](docs/Model/LeadScore.md)
- [LeadSource](docs/Model/LeadSource.md)
- [LeadSourceCategory](docs/Model/LeadSourceCategory.md)
- [LeadSourceExpense](docs/Model/LeadSourceExpense.md)
- [LeadSourceRecurringExpense](docs/Model/LeadSourceRecurringExpense.md)
- [LeadSourceRecurringExpenseUpdateRequest](docs/Model/LeadSourceRecurringExpenseUpdateRequest.md)
- [Link](docs/Model/Link.md)
- [LinkContactsRequest](docs/Model/LinkContactsRequest.md)
- [ListAffiliateCommissionProgramsResponse](docs/Model/ListAffiliateCommissionProgramsResponse.md)
- [ListAffiliateCommissionsResponse](docs/Model/ListAffiliateCommissionsResponse.md)
- [ListAffiliateLinksResponse](docs/Model/ListAffiliateLinksResponse.md)
- [ListAffiliatePaymentsResponse](docs/Model/ListAffiliatePaymentsResponse.md)
- [ListAffiliateReferralsResponse](docs/Model/ListAffiliateReferralsResponse.md)
- [ListAffiliateSummariesResponse](docs/Model/ListAffiliateSummariesResponse.md)
- [ListAffiliatesResponse](docs/Model/ListAffiliatesResponse.md)
- [ListAssignedProductsResponse](docs/Model/ListAssignedProductsResponse.md)
- [ListAutomationCategoryResponse](docs/Model/ListAutomationCategoryResponse.md)
- [ListAutomationIdsResponse](docs/Model/ListAutomationIdsResponse.md)
- [ListAutomationResponse](docs/Model/ListAutomationResponse.md)
- [ListCampaignGoalsResponse](docs/Model/ListCampaignGoalsResponse.md)
- [ListCampaignSequenceResponse](docs/Model/ListCampaignSequenceResponse.md)
- [ListCampaignsResponse](docs/Model/ListCampaignsResponse.md)
- [ListCategoryDiscountsResponse](docs/Model/ListCategoryDiscountsResponse.md)
- [ListCompaniesResponse](docs/Model/ListCompaniesResponse.md)
- [ListCompanyTagsResponse](docs/Model/ListCompanyTagsResponse.md)
- [ListContactLinkTypesResponse](docs/Model/ListContactLinkTypesResponse.md)
- [ListContactLinksResponse](docs/Model/ListContactLinksResponse.md)
- [ListContactPaymentMethodsResponse](docs/Model/ListContactPaymentMethodsResponse.md)
- [ListContactTagAssociationsResponse](docs/Model/ListContactTagAssociationsResponse.md)
- [ListContactTagsResponse](docs/Model/ListContactTagsResponse.md)
- [ListContactsResponse](docs/Model/ListContactsResponse.md)
- [ListCountriesResponse](docs/Model/ListCountriesResponse.md)
- [ListCustomFieldGroupsResponse](docs/Model/ListCustomFieldGroupsResponse.md)
- [ListCustomFieldTabsResponse](docs/Model/ListCustomFieldTabsResponse.md)
- [ListEmailAddressStatusResponse](docs/Model/ListEmailAddressStatusResponse.md)
- [ListEmailTemplatesResponse](docs/Model/ListEmailTemplatesResponse.md)
- [ListEmailsSentResponse](docs/Model/ListEmailsSentResponse.md)
- [ListFilesResponse](docs/Model/ListFilesResponse.md)
- [ListFreeTrialDiscountsResponse](docs/Model/ListFreeTrialDiscountsResponse.md)
- [ListLeadSourceCategoriesResponse](docs/Model/ListLeadSourceCategoriesResponse.md)
- [ListLeadSourceExpensesResponse](docs/Model/ListLeadSourceExpensesResponse.md)
- [ListLeadSourceRecurringExpensesResponse](docs/Model/ListLeadSourceRecurringExpensesResponse.md)
- [ListLeadSourcesResponse](docs/Model/ListLeadSourcesResponse.md)
- [ListMerchantAccountResponse](docs/Model/ListMerchantAccountResponse.md)
- [ListMerchantsResponse](docs/Model/ListMerchantsResponse.md)
- [ListNoteTemplateResponse](docs/Model/ListNoteTemplateResponse.md)
- [ListNotesResponse](docs/Model/ListNotesResponse.md)
- [ListOpportunitiesResponse](docs/Model/ListOpportunitiesResponse.md)
- [ListOpportunityStageMoveResponse](docs/Model/ListOpportunityStageMoveResponse.md)
- [ListOpportunityStagesResponse](docs/Model/ListOpportunityStagesResponse.md)
- [ListOption](docs/Model/ListOption.md)
- [ListOrderPaymentsResponse](docs/Model/ListOrderPaymentsResponse.md)
- [ListOrderTotalDiscountsResponse](docs/Model/ListOrderTotalDiscountsResponse.md)
- [ListOrders](docs/Model/ListOrders.md)
- [ListPaymentMethodsResponse](docs/Model/ListPaymentMethodsResponse.md)
- [ListPayments](docs/Model/ListPayments.md)
- [ListProductCategoriesResponse](docs/Model/ListProductCategoriesResponse.md)
- [ListProductDiscountsResponse](docs/Model/ListProductDiscountsResponse.md)
- [ListProductInterestBundleResponse](docs/Model/ListProductInterestBundleResponse.md)
- [ListProductOptionsResponse](docs/Model/ListProductOptionsResponse.md)
- [ListProductsResponseList](docs/Model/ListProductsResponseList.md)
- [ListProgramResourcesResponse](docs/Model/ListProgramResourcesResponse.md)
- [ListProvincesResponse](docs/Model/ListProvincesResponse.md)
- [ListReferralsResponse](docs/Model/ListReferralsResponse.md)
- [ListReportsResponse](docs/Model/ListReportsResponse.md)
- [ListRestShippingMethodsResponse](docs/Model/ListRestShippingMethodsResponse.md)
- [ListShippingDiscountsResponse](docs/Model/ListShippingDiscountsResponse.md)
- [ListSubscriptionPlansResponse](docs/Model/ListSubscriptionPlansResponse.md)
- [ListSubscriptionsResponse](docs/Model/ListSubscriptionsResponse.md)
- [ListTagCategoriesResponse](docs/Model/ListTagCategoriesResponse.md)
- [ListTagContactAssociationsResponse](docs/Model/ListTagContactAssociationsResponse.md)
- [ListTaggedCompaniesResponse](docs/Model/ListTaggedCompaniesResponse.md)
- [ListTaggedContactsResponse](docs/Model/ListTaggedContactsResponse.md)
- [ListTagsResponse](docs/Model/ListTagsResponse.md)
- [ListTaskAppointmentsResponse](docs/Model/ListTaskAppointmentsResponse.md)
- [ListTasksResponse](docs/Model/ListTasksResponse.md)
- [ListTransactions](docs/Model/ListTransactions.md)
- [ListUserGroupsResponse](docs/Model/ListUserGroupsResponse.md)
- [ListUsersPaginatedResponse](docs/Model/ListUsersPaginatedResponse.md)
- [ListWebformsResponse](docs/Model/ListWebformsResponse.md)
- [ListWordPressOptInOptionsResponse](docs/Model/ListWordPressOptInOptionsResponse.md)
- [MergeContactRequest](docs/Model/MergeContactRequest.md)
- [Note](docs/Model/Note.md)
- [NoteTemplate](docs/Model/NoteTemplate.md)
- [ObjectModel](docs/Model/ObjectModel.md)
- [OpportunityContact](docs/Model/OpportunityContact.md)
- [OpportunityStage](docs/Model/OpportunityStage.md)
- [OpportunityStageMove](docs/Model/OpportunityStageMove.md)
- [OrderItem](docs/Model/OrderItem.md)
- [OrderItemProduct](docs/Model/OrderItemProduct.md)
- [OrderTotalDiscount](docs/Model/OrderTotalDiscount.md)
- [OrderV2](docs/Model/OrderV2.md)
- [Origin](docs/Model/Origin.md)
- [OriginRequest](docs/Model/OriginRequest.md)
- [PatchAutomationCategoryRequest](docs/Model/PatchAutomationCategoryRequest.md)
- [Payment](docs/Model/Payment.md)
- [PaymentMethod](docs/Model/PaymentMethod.md)
- [PaymentMethodConfig](docs/Model/PaymentMethodConfig.md)
- [PaymentPlan](docs/Model/PaymentPlan.md)
- [PaymentPlanItem](docs/Model/PaymentPlanItem.md)
- [PaymentResult](docs/Model/PaymentResult.md)
- [PhoneNumber](docs/Model/PhoneNumber.md)
- [ProductCategory](docs/Model/ProductCategory.md)
- [ProductCommission](docs/Model/ProductCommission.md)
- [ProductDiscount](docs/Model/ProductDiscount.md)
- [ProductFixedOptionDetail](docs/Model/ProductFixedOptionDetail.md)
- [ProductFixedOptionList](docs/Model/ProductFixedOptionList.md)
- [ProductInterest](docs/Model/ProductInterest.md)
- [ProductInterestBundle](docs/Model/ProductInterestBundle.md)
- [ProductInventoryDetail](docs/Model/ProductInventoryDetail.md)
- [ProductInventoryList](docs/Model/ProductInventoryList.md)
- [ProductOption](docs/Model/ProductOption.md)
- [ProductOptionsDetail](docs/Model/ProductOptionsDetail.md)
- [ProductOptionsList](docs/Model/ProductOptionsList.md)
- [ProductVariableSettingDetail](docs/Model/ProductVariableSettingDetail.md)
- [ProductVariableSettingList](docs/Model/ProductVariableSettingList.md)
- [Province](docs/Model/Province.md)
- [Referral](docs/Model/Referral.md)
- [RemoveContactsFromSequenceRequest](docs/Model/RemoveContactsFromSequenceRequest.md)
- [RemoveContactsFromSequenceResponse](docs/Model/RemoveContactsFromSequenceResponse.md)
- [Report](docs/Model/Report.md)
- [ReportEntryRecord](docs/Model/ReportEntryRecord.md)
- [ReportEntryValue](docs/Model/ReportEntryValue.md)
- [ReportExecutionResult](docs/Model/ReportExecutionResult.md)
- [ReportField](docs/Model/ReportField.md)
- [ReportModel](docs/Model/ReportModel.md)
- [ResourceCommissionProgram](docs/Model/ResourceCommissionProgram.md)
- [RestAffiliate](docs/Model/RestAffiliate.md)
- [RestAffiliatePayment](docs/Model/RestAffiliatePayment.md)
- [RestCreateOrderRequest](docs/Model/RestCreateOrderRequest.md)
- [RestCreatePaymentRequest](docs/Model/RestCreatePaymentRequest.md)
- [RestEmailAddressStatus](docs/Model/RestEmailAddressStatus.md)
- [RestOpportunityStage](docs/Model/RestOpportunityStage.md)
- [RestTaskAppointment](docs/Model/RestTaskAppointment.md)
- [RestUpdatePaymentRequest](docs/Model/RestUpdatePaymentRequest.md)
- [RestV2Opportunity](docs/Model/RestV2Opportunity.md)
- [RestV2ProductDetail](docs/Model/RestV2ProductDetail.md)
- [RestV2ProductList](docs/Model/RestV2ProductList.md)
- [RestV2User](docs/Model/RestV2User.md)
- [RunReportRequest](docs/Model/RunReportRequest.md)
- [Sequence](docs/Model/Sequence.md)
- [SequencePath](docs/Model/SequencePath.md)
- [ShippingDiscount](docs/Model/ShippingDiscount.md)
- [ShippingInformation](docs/Model/ShippingInformation.md)
- [ShippingMethod](docs/Model/ShippingMethod.md)
- [SocialAccount](docs/Model/SocialAccount.md)
- [StageDetails](docs/Model/StageDetails.md)
- [Subscription](docs/Model/Subscription.md)
- [SubscriptionCommission](docs/Model/SubscriptionCommission.md)
- [SubscriptionPlan](docs/Model/SubscriptionPlan.md)
- [SubscriptionPlanDetail](docs/Model/SubscriptionPlanDetail.md)
- [SubscriptionPlanList](docs/Model/SubscriptionPlanList.md)
- [Tag](docs/Model/Tag.md)
- [TagCategory](docs/Model/TagCategory.md)
- [TagContactAssociation](docs/Model/TagContactAssociation.md)
- [TagContactCount](docs/Model/TagContactCount.md)
- [TaggedCompany](docs/Model/TaggedCompany.md)
- [TaggedContact](docs/Model/TaggedContact.md)
- [Task](docs/Model/Task.md)
- [Tax](docs/Model/Tax.md)
- [TextOption](docs/Model/TextOption.md)
- [TransactionV2](docs/Model/TransactionV2.md)
- [UnpublishAutomationRequest](docs/Model/UnpublishAutomationRequest.md)
- [UpdateAffiliateRequest](docs/Model/UpdateAffiliateRequest.md)
- [UpdateBusinessProfileRequest](docs/Model/UpdateBusinessProfileRequest.md)
- [UpdateCategoryDiscountRequest](docs/Model/UpdateCategoryDiscountRequest.md)
- [UpdateCommissionProgramRequest](docs/Model/UpdateCommissionProgramRequest.md)
- [UpdateCompanyRequest](docs/Model/UpdateCompanyRequest.md)
- [UpdateContactLinkTypeRequest](docs/Model/UpdateContactLinkTypeRequest.md)
- [UpdateCustomFieldGroupRequest](docs/Model/UpdateCustomFieldGroupRequest.md)
- [UpdateCustomFieldMetaDataRequest](docs/Model/UpdateCustomFieldMetaDataRequest.md)
- [UpdateCustomFieldTabRequest](docs/Model/UpdateCustomFieldTabRequest.md)
- [UpdateDefaultCommissionProgramRequest](docs/Model/UpdateDefaultCommissionProgramRequest.md)
- [UpdateEmailAddress](docs/Model/UpdateEmailAddress.md)
- [UpdateFreeTrialDiscountCriteria](docs/Model/UpdateFreeTrialDiscountCriteria.md)
- [UpdateFreeTrialDiscountRequest](docs/Model/UpdateFreeTrialDiscountRequest.md)
- [UpdateLeadSourceExpenseRequest](docs/Model/UpdateLeadSourceExpenseRequest.md)
- [UpdateNoteRequest](docs/Model/UpdateNoteRequest.md)
- [UpdateNoteResponse](docs/Model/UpdateNoteResponse.md)
- [UpdateOpportunityRequestV2](docs/Model/UpdateOpportunityRequestV2.md)
- [UpdateOpportunityStageChecklistItem](docs/Model/UpdateOpportunityStageChecklistItem.md)
- [UpdateOpportunityStageRequest](docs/Model/UpdateOpportunityStageRequest.md)
- [UpdateOrderItemRequest](docs/Model/UpdateOrderItemRequest.md)
- [UpdateOrderRequest](docs/Model/UpdateOrderRequest.md)
- [UpdateOrderTotalDiscountCriteria](docs/Model/UpdateOrderTotalDiscountCriteria.md)
- [UpdateOrderTotalDiscountRequest](docs/Model/UpdateOrderTotalDiscountRequest.md)
- [UpdateProductCategoryRequest](docs/Model/UpdateProductCategoryRequest.md)
- [UpdateProductCommissionProgramRequest](docs/Model/UpdateProductCommissionProgramRequest.md)
- [UpdateProductDiscountCriteria](docs/Model/UpdateProductDiscountCriteria.md)
- [UpdateProductDiscountRequest](docs/Model/UpdateProductDiscountRequest.md)
- [UpdateProductInterestBundleRequest](docs/Model/UpdateProductInterestBundleRequest.md)
- [UpdateProductInterestRequest](docs/Model/UpdateProductInterestRequest.md)
- [UpdateProductInventoryRequestDetail](docs/Model/UpdateProductInventoryRequestDetail.md)
- [UpdateProductOptionListOption](docs/Model/UpdateProductOptionListOption.md)
- [UpdateProductOptionRequest](docs/Model/UpdateProductOptionRequest.md)
- [UpdateProductRequestDetail](docs/Model/UpdateProductRequestDetail.md)
- [UpdateProgramResourceRequest](docs/Model/UpdateProgramResourceRequest.md)
- [UpdateShippingDiscountCriteria](docs/Model/UpdateShippingDiscountCriteria.md)
- [UpdateShippingDiscountRequest](docs/Model/UpdateShippingDiscountRequest.md)
- [UpdateSubscriptionCommissionProgramRequest](docs/Model/UpdateSubscriptionCommissionProgramRequest.md)
- [UpdateSubscriptionPlanRequest](docs/Model/UpdateSubscriptionPlanRequest.md)
- [UpdateSubscriptionRequest](docs/Model/UpdateSubscriptionRequest.md)
- [UpdateTagCategoryResponse](docs/Model/UpdateTagCategoryResponse.md)
- [UpdateTagResponse](docs/Model/UpdateTagResponse.md)
- [UpdateTaskResponse](docs/Model/UpdateTaskResponse.md)
- [UpdateUserRequest](docs/Model/UpdateUserRequest.md)
- [UpdatedPaymentPlan](docs/Model/UpdatedPaymentPlan.md)
- [User](docs/Model/User.md)
- [UserGroup](docs/Model/UserGroup.md)
- [Webform](docs/Model/Webform.md)
- [WordPressOptInOption](docs/Model/WordPressOptInOption.md)

## Authorization

Authentication schemes defined for the API:
### oauth2

- **Type**: `OAuth`
- **Flow**: `accessCode`
- **Authorization URL**: `https://accounts.infusionsoft.com/app/oauth/authorize`
- **Scopes**: N/A

## Tests

To run the tests, use:

```bash
composer install
vendor/bin/phpunit
```

## Author

api.keap@thryv.com

## About this package

This PHP package is automatically generated by the [OpenAPI Generator](https://openapi-generator.tech) project:

- API version: `v2`
    - Package version: `2.0.29`
    - Generator version: `7.13.0`
- Build package: `org.openapitools.codegen.languages.PhpClientCodegen`
