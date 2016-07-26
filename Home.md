# nppes4j
Java Client for the NPPES NPI Registry API

> > **Note**: This library depends on the library [javax.json](https://jsonp.java.net/) to parse the JSON response from the NPPES API.

Refer to the [NPPES API Help Page](https://npiregistry.cms.hhs.gov/registry/help-api) for help on the API itself, as well as details on the data available.

The **NppesClient** (the class to use to perform a search) is able to search individual providers (NPI-1) as well as organizational providers (NPI-2).

In addition to the provider specific information, both the **IndividualProvider** and the **OrganizationalProvider** data objects are loaded with a:
* List of **Address** objects
* List of **Identifier** objects
* List of **Taxanomy** objects.

For easy of use, the enum set **SearchField** provides constants for the available search fields; use the method NppesClient.**addCriterion(String,SearchField)** to add the desired search criterion.  Furthermore, the enum sets **UsState** and **Country** can be used to make sure the correct state/country code values are passed.

Some convenience methods are also available on the NppesClient class to make searching easier:
* withLastName(String)
* withFirstName(String)
* inState(UsState)
* inCity(String)
* inCountry(Country)
* with(SearchField,String)

To search for an individual provider, use the **forNpi1()** factory method of the **NppesClient** class:

`List<IndividualProvider> list=NppesClient.forNpi1()`
`                    .withLastName("Smith")`
`                    .withFirstName("John")`
`                    .inState(UsState.TX)`
`                     .search();`

Alternatively, organizational providers can be searched by creating an instance of the **NppesClient** using the **forNpi2()** factory method as follows:
``List<OrganizationalProvider> list=NppesClient.forNpi2()
         .withOrganizationName("Methodist*")
         .inState(UsSTate.TX)
         .inCity("Houston")
         .search();``

Refer to the **Unit Tests** source code for additional usage samples.
