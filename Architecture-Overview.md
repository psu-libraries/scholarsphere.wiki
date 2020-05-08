# Works and Work Versions

The __Work__ is the primary unit of content in ScholarSphere. A Work consist of metadata and a series of __Versions__, each of which includes additional descriptive metadata (title, publication date, creators, etc.) and uploaded files. 

A Version exists in one of three states:

- __Draft__: Creating a Work automatically creates a Version in the Draft state, and new Versions of the Work are created in the Draft state. Files and metadata may be modified by the Work's creator or repository administrators only. A Work can have only one Version in the Draft state at a time.
- __Published__: files and metadata may be accessed according to the access settings of the Work the Version belongs to. Metadata and files of Published versions may only be modified by repository administrators; updates to the metadata or files should be made by creating a new Version.
- __Withdrawn__: metadata (but not files) may be accessed according to the access settings of the Work the Version belongs to. Metadata and files may only be modified by repository administrators. Only repository administrators can set a Version to the Withdrawn state.

In addition, the current Version of a Work (the Version presented to users who access the Work) is the most recently Published or Withdrawn Version. 

The following table describes how metadata fields are stored (at the Work or Version-level) and indicates fields that may or may not change between Versions.

| Metadata Description   | Associated with Work/Version | Comment                         |
|------------------------|------------------------------|---------------------------------|
| Visibility/ACL         | Work                         | Applies to all Versions         |
| Depositor              | Work                         | ...                             |
| Work Type              | Work                         | ...                             |
| Embargo Release Date   | Work                         | ...                             |
| Collection Memberships | Work                         | ...                             |
| DOI                    | Both                         | Work-level & Version-level DOIs |
| Version State          | Version                      | Only one Draft Version per Work |
| Title                  | Version                      | Can Change between Versions     |
| Creators               | Version                      | ...                             |
| Keywords               | Version                      | ...                             |
| Publication Date       | Version                      | ...                             |
| Rights                 | Version                      | ...                             |
| *other descriptive metadata*  | Version                      | ...                             |


# Work Visibility

Works have one of three visibility levels that affect whether files and metadata of the works published versions are accessible to the public or only to users logged-in with a PSU account. 

| Visibility     | Files                 | Metadata              |
|----------------|-----------------------|-----------------------|
| __Public__     | Public                | Public                |
| __Penn State__ | PSU account required  | Public                |
| __Restricted__ | Depositor/admins      | Depositor/admins      |

- __Public__: Files and metadata of the work's published versions can be accessed/downloaded by anyone. 
- __Penn State__: Metadata of the work's published versions can be accessed/downloaded by anyone, however files are only accessible to users logged-in with their Penn State account.
- __Restricted__: Files and metadata are only accessible to the depositor and repository administrators. This visibility setting can only be applied by repository administrators.

# Embargoes

Depositors may request to publish their work under an embargo. During the duration of the embargo, the metadata records of the work's published versions are publicly accessible however the associated files are restricted. (The web page for the work is public, but the files will not be downloadable). When the embargo expires, the files are accessible according to the sork's visibility settings (see above).



