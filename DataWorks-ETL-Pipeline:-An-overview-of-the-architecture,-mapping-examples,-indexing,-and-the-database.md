# Overview
We have an infrastructure that allows for scheduling the extraction of metadata from multiple medata providers.  The resulting metadata is mapped to the DataWorks schema, which is an extension of the DataCite schema, and then mapped to Solr documents in our DataWorks index.  An experimental prototype UI allows for reviewing the contents of the index. 

The DataWorks ETL pipeline currently supports:
* The automated weekly extraction of metadata from these metadata providers using APIs: SDR, SearchWorks (ICPSR records), Zenodo, Dryad, Redivis, and DataCite.  We are also able to retrieve metadata from OpenAlex by explicitly requesting this metadata via the command line. This provider list is based on the project team’s suggestions.  We added OpenAlex to this list as this source had multiple Stanford affiliated datasets. 
* The use of pre-specified queries or lists of identifiers to retrieve metadata from these providers.  Queries and lists vary by provider, with SDR extraction currently relying primarily on a pre-specified list with identifiers for popular or often used datasets via Globus.  In this manner, we support the inclusion of datasets based on three different scenarios: 
  * When the datasets we wish to add are identified via queries
  * When we don’t have a query to retrieve datasets of interest but do know which datasets we want to include and an API exists for retrieving their metadata
  * When the metadata provider has both query and individual access API mechanisms, but we want to add datasets that are not returned in our queries 
* The addition of dataset metadata modeled in files.  This ability supports the addition of datasets of interest that may exist outside any registry or repository, not have an affiliated API, and may be websites or collections of datasets. 
* Deduplication of metadata records representing the same dataset (i.e same DOI or URL) by selecting the metadata record from a primary provider based on an order of preference.  In this manner, our index only has one metadata record per DOI/URL.  We do capture which other providers also have records for that same dataset.  We should then be able to pass this information along to the UI where users can access the different provider landing pages for the same dataset.
* Merging specific information between providers.  Specifically, we are able to capture information about Redivis variables even if we are using the preferred DataCite metadata record. We should be able to expand the properties that can be merged if we need to later.
* Associating specific datasets with (fake) course ids, to demonstrate the ability of capturing information about which datasets are used for teaching.  

The diagram below provides an overview of the main tasks and capabilities for the ETL pipeline.   This image shows the full set of processes used to retrieve information from a single provider, transform, and then load that metadata into our Solr index. The rest of this document provides more explanation about the ETL processes supported by this infrastructure. (View[ full diagram](https://miro.com/app/board/uXjVItZ4g84=/) in Miro).

<img src="https://github.com/user-attachments/assets/7151b5c2-565a-4914-ac6e-20aa4589f6ec" />
![ETL pipeline overview](https://github.com/user-attachments/assets/7151b5c2-565a-4914-ac6e-20aa4589f6ec)

![DataWorks Architecture(2)](https://github.com/user-attachments/assets/7151b5c2-565a-4914-ac6e-20aa4589f6ec)
