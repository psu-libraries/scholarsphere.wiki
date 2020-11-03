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


### Work Type                                                                                                              
                                                                                                                           
                                                                                                                           
                                                                                                                           
### Creators                                                                                                               
                                                                                                                           
creator_aliases_attributes: creators,                                                                                      
                                                                                                                           
                                                                                                                           
### Visibility                                                                                                             
                                                                                                                           
visibility: embargo.visibility,                                                                                            
                                                                                                                           
### NOIDs                                                                                                                  
                                                                                                                           
noid: work.id,                                                                                                             
                                                                                                                           
                                                                                                                           
### Embargoes                                                                                                              
                                                                                                                              
            :language,                                                                                                     
            :based_near,                                                                                                   
            :related_url,                                                                                                  
            :source 