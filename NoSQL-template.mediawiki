{
  "_id": "<SPOT_ID>",
  "organisation": {
    "organisation_id": "<ORG_ID>",
    "name": "<ORG_NAME>",
    "sector": "<SECTOR>",
    "location": {
      "street": "<STREETNAME>",
      "number": "<NUMBER>",
      "postal_code": "<POSTAL_CODE>",
      "city": "<CITY_NAME>",
      "country": "<COUNTRY_NAME>"
    },
    "contact": {
      "email": "<EMAIL_ADDRESS>",
      "phone": "<PHONE_NUMBER>"
    }
  },
  "free_spot": {
    "spot_id": "<UNIQUE_SPOT_ID>",
    "title": "<TITLE_OF_SPOT>",
    "description": "<DESCRIPTION_TEXT>",
    "available_from": "<START_DATETIME>",
    "available_until": "<END_DATETIME>",
    "capacity": <NUMBER_OF_SEATS>,
    "price": {
      "amount": <NUMERIC_AMOUNT>,
      "currency": "<CURRENCY_CODE>",
      "unit": "<UNIT_DESCRIPTION>"
    },
    "status": "<STATUS_VALUE>" (beschikbaar, volzet, geannuleerd...)
  },
  "attributes": [
    {
      "name": "<ATTRIBUTE_KEY>",
      "display_name": "<VISIBLE_NAME>",
      "value": "<VALUE>",
      "type": "<TYPE>", (string, number, date, boolean, enum...)
      "filterable": <TRUE_OR_FALSE>
    }
  ],
  "metadata": {
    "created_at": "<CREATION_TIMESTAMP>",
    "updated_at": "<LAST_UPDATE_TIMESTAMP>",
    "last_modified_by": "<EMAIL_OR_USER_ID>"
  }
}
