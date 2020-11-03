In the migration from version 3 to version 4, there will be some changes to metadata and access policies.

## Metadata                                                                                                                
                                                                                                                           
All of the metadata from works will be migrated, as well as most of the metadata from collections; however, no             
additional metadata from file sets will be migrated beyond what is outlined below.                                         
                                                                                                                           
| Property      | Works     | Collections |                                                                                        
| ------------- | --------- | ----------- |
| Title         | ✅        | ✅         |
| Subtitle      | ✅        | ✅         |
| Description   | ✅        | ✅         |
| Identifier    | ✅        | ✅         |
| Rights        | see below | see below   |
| Visibility    | ✅        | ❌         |
| Embargoes     | see below | see below   |
| Creators      | see below | see below   |
| NOID          | ✅        | ✅         |
| Keyword       | ✅        | ✅         |
| Resource Type | see below | ❌         |
| Contributor   | ✅        | ✅         |
| Publisher     | ✅        | ✅         |
| Subject       | ✅        | ✅         |
| Language      | ✅        | ✅         |
| Based_near    | ✅        | ✅         |
| Related_url   | ✅        | ✅         |
| Source        | ✅        | ✅         |
| Date Published| ✅        | ✅         |
| Date Created  | see below | see below   |
| DOI           | ✅        | ✅         |                                                                                                           
| Permissions   | ✅        | ✅         |                                                                                    
| Depositor     | ✅        | ✅         |                                                                                    
                                                                                                                           
### File Sets

* titles will _not_ be migrated, only the name of the original file
* versions will _not_ be migrated, only the most recent one
* NOIDs will be migrated so that any existing links to file sets will redirect to their works
* permissions will _not_ be migrated
* depositors will _not_ be migrated

### Work Type and Resource Type                                                                                                            

The work type is a new field and will be mapped from the existing resource type. Only the _first_ resource type will be used for the mapping. Additional resource types will be migrated to the new work, however, they will not be available for editing or viewing.

### Creators and Depositors                                                                                                             

Both creators and depositors are mapped to Actor records in version 4.0. Records of creators that have current credentials in Penn State's identity management system will have their migrated records update with this information. All matches are done via the access account.

For depositors that have missing access account information, a depositors report is generated and any missing information is supplied when possible.
                                                                                                                          
### NOIDs                                                                                                                  
                                                                                                                           
NOIDs for works, collections, and file sets are all migrated, but only for the purpose of supporting redirects from legacy URLs. The NOIDs themselves are not displayed or managed.

### Embargoes

Embargoes are migrated, but only for works. If a work has file sets with embargoes, only the _furthest_ embargo is used. For example, a work has two files. The work has an embargo for January 1, 2025, whereas one of the files has an embargo for March 2, 2025. The migrated embargo is March 2, 2025, and it is applied to the entire work and all its contained files.