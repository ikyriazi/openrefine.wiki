The following steps are the ones presented and worked with during the workshop on May 23th, 2023. This list is **<u>only indicative (part)</u>** of all necessary steps for uploading data to Wikidata via OpenRefine.

**Part A**
- [Import data in OpenRefine](#import-data-in-openrefine)
- [Prepare data for reconciliation and uploading](#prepare-data-for-reconciliation-and-uploading)
  - [Splitting a column into several columns](#splitting-a-column-into-several-columns)
  - [Trim leading whitespaces](#trim-leading-whitespaces)
- [Reconcile data](#reconcile-data)
  - [Adding Wikidata reconciliation services](#adding-wikidata-reconciliation-services)
  - [Matching cell values to reconciliation results](#matching-cell-values-to-reconciliation-results)
  - [Mapping table for the `Objekttypen 1` and `Objekttypen 2` columns](#mapping-table-for-the-objekttypen-1-and-objekttypen-2-columns)
  - [Mapping table for the `Lizenz der Metadaten` column](#mapping-table-for-the-lizenz-der-metadaten-column)

**Part B**
- [Create Wikidata schema in OpenRefine](#create-wikidata-schema-in-openrefine)
  - [Create a new schema](#create-a-new-schema)
  - [Understanding the Wikidata schema architecture](#understanding-the-wikidata-schema-architecture)
  - [Fill the schema](#fill-the-schema)
- [Upload data](#upload-data)
---
## Part A
### Import data in OpenRefine
The first step in our workflow is the import of the project file, with contains the data to be uploaded to Wikidata: [archives_notReconciled.openrefine.tar.gz](https://github.com/ikyriazi/openrefine/raw/main/workshop20230523/archives_notReconciled.openrefine.tar.gz)


<img width="505" alt="importData" src="https://user-images.githubusercontent.com/2911489/202906655-4e894fb1-f09f-4fd9-a509-5a26ea648aaa.png">

After importing your data your screen should look like this (open eventually the image in a separate tab, so that it looks larger):

![importData2](https://github.com/ikyriazi/openrefine/assets/2911489/bb4f977b-2e2b-4417-bcde-f29bca0ba7c1)

<!-- In order to have a better overview of your data, it is also suggested that you switch your view to seeing all datasets in a single screen. In order to do this, just click on "show `50` rows" on the top of your window:

<img width="469" alt="rows" src="https://user-images.githubusercontent.com/2911489/202911699-4043ed9e-4b59-46ce-bef0-fed46961b249.png">

As you examine now your data, you will notice that some columns include linked values (in blue), whereas other columns have only plain text. The linked values are actually <u>reconciled</u> values and they are the ones that have been matched to Wikidata items, a prerequisite for uploading our datasets to Wikidata.

A short hint on **reconciliation**: Reconciliation is the process of matching a dataset with that of an external source. We will work on it in one of the following steps.<br/><br/><br/> -->
<br/><br/>

### Prepare data for reconciliation and uploading
Before we reconcile our data (= match them with Wikidata items) and upload them to Wikidata, we need first to clean or edit them. This includes - among other things - the editing of columns, as we will see in the following exercise.
#### Splitting a column into several columns
For this part we will first work with the column `Γλώσσα τεκμηρίων`. This column includes the language(s) in which the archival items are written. As this is information with corresponding items in Wikidata, we will first need to reconcile it. However, some data (rows) includes more than one languages, e.g. the Ioannis Psycharis Archive (row 3), which includes material in `Γαλλικά`, `Ελληνικά` and `Ιταλικά`. In order to reconcile these values, we will first need to get them in separate columns.

This is where the function of splitting a column into several columns comes in handy. You can find this operation at `Edit column` → `Split into several columns....` under each column, in this case under `Γλώσσα τεκμηρίων`:

<img width="416" alt="splittingColumns" src="https://github.com/ikyriazi/openrefine/assets/2911489/d6b86ff7-ec28-44cb-9c8b-074536771bf2">


In the opened-up dialog box you get the possibility to define the separator (in this case: `,`) and to remove (or not) the original column after splitting. Make sure that you uncheck the box at `Remove this column`, so that you can have a better overview of the splitting process, as well as the box at `Guess cell type`:

<img width="505" alt="splitColumns_dialogBox" src="https://github.com/ikyriazi/openrefine/assets/2911489/a98fff2a-cca6-4368-bb5a-f8f742c2c903">
<br/><br/>

→ The same principle (splitting a column) should be applied also to the column `Χρονολογία(ες) συλλογής`, so that we will get separate columns for the start and the end of the covered archival periods. 

→ After splitting the column `Χρονολογία(ες) συλλογής`, the two newly created columns **should be renamed** to `Αρχή συλλογής` and `Τέλος συλλογής` (see `Edit column` → `Rename this column...`). 

<u>Note</u>: the value `1930D` in the Ioannis Psycharis Archive indicates that this is a decade. For valid date formats to be uploaded to Wikidata, have a look [here](https://www.wikidata.org/wiki/Wikidata:Tools/OpenRefine/Editing/Schema_alignment#Dates). 


#### Trim leading whitespaces
If you check the newly created columns `Γλώσσα τεκμηρίων 2` and `Γλώσσα τεκμηρίων 3`, you will notice that the filled cells (rows 1 and 3) have a whitespace before their values. In order to reconcile these values, though, you will need first to trim the whitespaces. For this we will need the operation `Trim leading and trailing whitespace` that is provided under the `Edit cells` menu: 

<img width="441" alt="trimWhitespace" src="https://github.com/ikyriazi/openrefine/assets/2911489/d7fa136e-220f-4397-a6e1-ac1413d3f3ad">

After having executed this operation, there should be no whitespace before any values in this column.<br/><br/><br/>

### Reconcile data

After having cleaned out data it is now time to match them to existing Wikidata entities before uploading them. This is what is known as **reconciliation** and in this workshop it will be applied to three columns: `Objekttypen 1`, `Objekttypen 2` and `Lizenz der Metadaten`. The rest of the columns have been already reconciled (blue values) or they will be used as literals/strings or be ignored (plain text).

For each of the three columns we will have to select the `Reconcile` option:
 
<img width="309" alt="startReconciling" src="https://user-images.githubusercontent.com/2911489/202917903-08a86042-dc5c-4949-bd6b-7c85aaf0a517.png">

#### Adding Wikidata reconciliation services
<u>The first time you will be using Openrefine</u>, it is very possible that you will have only the English **Wikidata reconciliation service** activated (by default). Although this could be enough for our purposes, we will also install the German **Wikidata reconciliation service**. The difference between them lies only in the language in which we receive the reconciliation results.

After having clicked on `Start reconciling...` we get the following dialog box:

<img width="901" alt="reconcileDialogBox" src="https://user-images.githubusercontent.com/2911489/202918407-79645ff3-8d4e-4fb1-adf7-c5b1f7bb95ca.png">

In order to import the German Wikidata reconciliation service, we will have to click on `Add standard service...` and provide `https://wikidata.reconci.link/de/api` as the service's URL value. The service should be now added in our list of reconciliation services:

<img width="210" alt="reconciliationServices" src="https://user-images.githubusercontent.com/2911489/202918796-37085876-32f3-4ee7-bab1-56a35452d9db.png">

Now we are ready to proceed with the main reconciliation function, which is identical for all columns.
As a rule of thumb it is suggested that you always select the option `Reconcile against no particular type` and uncheck the box at `Auto-match candidates with high confidence` in the reconciliation window. <u>You can also ignore the content in the grey area</u>, as it may be different, depending on the column you are reconciling:

<img width="900" alt="reconciliationWindow" src="https://user-images.githubusercontent.com/2911489/202919287-5ba7d656-f826-4d77-9289-8933f4018ec9.png">

By clicking on `Start reconciling...` you will trigger the reconciliation process.

#### Matching cell values to reconciliation results

After the Wikiata reconciliation has been completed, each cell should get a list of possible matches, as indicated by the following example:

<img width="207" alt="reconciliation example" src="https://user-images.githubusercontent.com/2911489/202920912-5c67a04e-9fd8-456e-9211-7a7442cdb3ce.png">

According to the [data model](https://www.wikidata.org/wiki/Wikidata:WikiProject_Coding_da_Vinci/Datasets#Statements) of the project, there are specific Wikidata items to match the cell values with. These items can be found in the **mapping tables** below and determine which value among the reconciliation results should be chosen. <u>It must be noted</u> that possibly a desired Wikidata item is not listed in the results list. If this is the case, we can select the `Search for match` option, in order to search for the desired Wikidata item ourselves. If Wikidata doesn't have a matching item at all (which is not the case in this project), one can create a new item by clicking on `Create new item`. If the item has been indeed listed in the results (e.g. `Abbild` in the example above), we can click on its `double tick symbol`, in order to match the item to this cell and all identical ones.

#### Mapping table for the `Objekttypen 1` and `Objekttypen 2` columns
| Cell value | Wikidata item ID | Wikidata label [de] | Wikidata label [en] |
| --- | --- | --- | --- |
| Text | [Q234460](https://www.wikidata.org/wiki/Q234460) | Text | text |
| Bild | [Q478798](https://www.wikidata.org/wiki/Q478798) | Abbild | image |
| Ton | [Q3302947](https://www.wikidata.org/wiki/Q3302947) | Tonaufnahme | audio recording |
| Video | [Q34508](https://www.wikidata.org/wiki/Q34508) | Videotechnik | video recording |
| Software | [Q7397](https://www.wikidata.org/wiki/Q7397) | Software | software |
| Modell | [Q1979154](https://www.wikidata.org/wiki/Q1979154) | Modell | model |

#### Mapping table for the `Lizenz der Metadaten` column
| Cell value | Wikidata item ID | Wikidata label [de] | Wikidata label [en] |
| --- | --- | --- | --- |
| public domain | [Q7257361](https://www.wikidata.org/wiki/Q7257361) | [no label] | Creative Commons Public Domain Mark |
| CC0 1.0 | [Q6938433](https://www.wikidata.org/wiki/Q6938433) | CC0 | CC0 |
| CC BY | [Q6905323](https://www.wikidata.org/wiki/Q6905323) | Creative Commons Namensnennung | Creative Commons Attribution |
| CC BY 3.0 | [Q14947546](https://www.wikidata.org/wiki/Q14947546) | Creative Commons Namensnennung 3.0 Unported | Creative Commons Attribution 3.0 Unported |
| CC BY 3.0 DE | [Q62619894](https://www.wikidata.org/wiki/Q62619894) | Creative-Commons-Lizenz „Namensnennung 3.0 Deutschland“ | Creative Commons Attribution 3.0 Germany |
| CC BY 4.0 | [Q20007257](https://www.wikidata.org/wiki/Q20007257) | Creative Commons Namensnennung 4.0 International | Creative Commons Attribution 4.0 International |
| CC BY-SA | [Q6905942](https://www.wikidata.org/wiki/Q6905942) | Creative Commons Namensnennung – Weitergabe unter gleichen Bedingungen | Creative Commons Attribution-ShareAlike |
| CC BY-SA 3.0 | [Q14946043](https://www.wikidata.org/wiki/Q14946043) | Creative Commons Namensnennung – Weitergabe unter gleichen Bedingungen 3.0 Generisch | Creative Commons Attribution-ShareAlike 3.0 Unported |
| CC BY-SA 3.0 DE | [Q42716613](https://www.wikidata.org/wiki/Q42716613) | Creative Commons Namensnennung – Weitergabe unter gleichen Bedingungen 3.0 Deutschland | Creative Commons Attribution-ShareAlike 3.0 Germany |
| CC BY-SA 4.0 | [Q18199165](https://www.wikidata.org/wiki/Q18199165) | Creative Commons Namensnennung – Weitergabe unter gleichen Bedingungen 4.0 international | Creative Commons Attribution-ShareAlike 4.0 International |

<br/><br/>

## Part B
### Create Wikidata schema in OpenRefine
After the reconciliation process has been completed, you should now see a green bar on top of all reconciled columns. If you haven't reached this stage yet, or you would like to keep working from this stage on, you can import the project at its current status here: [datasets_Reconciled_noSchema.tar.gz](https://github.com/codingdavinci/data/raw/main/workshops/workshop_20221125/datasets_Reconciled_noSchema.tar.gz)

<u>Note:</u> In the following image, the columns we worked with (`Objekttypen 1`, `Objekttypen 2` and `Lizenz der Metadaten`) have been reconciled against the English Wikidata reconciliation service, this is why you are seeing the results in English (rather than in German).

<img width="1242" alt="reconciledData" src="https://user-images.githubusercontent.com/2911489/203301508-6292f147-cdb4-4392-b1d2-28253efa2d5e.png">

Our data is now ready to be uploaded, however **we need first to create a schema** for mapping our data to the Wikidata ontology/model (as already [defined](https://www.wikidata.org/wiki/Wikidata:WikiProject_Coding_da_Vinci/Datasets#Data_model_for_CdV_datasets) by the project team).

#### Create a new schema
In order to create the Wikidata schema, we will need first to select the option `Edit Wikibase schema` in the Extensions drop-down menu:

<img width="260" alt="schemaMenu" src="https://user-images.githubusercontent.com/2911489/203305293-d880d414-3463-48c4-8c0f-dc2560ca9645.png">

You should now be able see something similar to the image below. What you see is the columns names (the reconciled ones having a green bar underneath them):

<img width="1130" alt="emptySchema" src="https://user-images.githubusercontent.com/2911489/203307224-bdef26b7-e137-4167-b97d-0e94b26066b2.png">

We are now ready to start creating the schema, and for this we need first to select the option `+ add item`.

#### Understanding the Wikidata schema architecture

After clicking on `+ add item`, we see the main skeleton of the schema, which includes the three main components of a Wikidata item:
- Wikidata instance (title)
- Terms
- Statements

<img width="1117" alt="emptySchema2" src="https://user-images.githubusercontent.com/2911489/203320156-3e97ff4c-c11c-4dd1-95c5-a665fead40c7.png">

These areas correspond to the main areas of a Wikidata item, as we can see in the [example](https://www.wikidata.org/wiki/Q115283337) below:

<img width="1063" alt="itemExample" src="https://user-images.githubusercontent.com/2911489/203321174-03201bbb-e3b4-44d1-86fd-e4a7b526adbf.png">

##### <u>Terms</u>

By expanding the `Terms` section of the schema, we can see that we have the possibility to add values for `Label`, `Description` and `Alias`. 

<img width="1133" alt="emptySchema3" src="https://user-images.githubusercontent.com/2911489/203330015-0ba81006-0b32-4eb9-805c-124cb6232d7b.png">

These terms together with `lang` correspond to the retrospective terms section of a Wikidata item:

<img width="1063" alt="itemExample_2" src="https://user-images.githubusercontent.com/2911489/203330073-5f2c8619-dc5c-4bba-8a47-405d0eea0f65.png">

##### <u>Statements</u>

The `Statements` section corresponds to the statements that constitute the core of a Wikidata item's description and follow the triple principle of `Subject (Item)` → `Predicate (Property)` → `Object (Item/Value)`. Many such statements can be refined with `qualifiers`, that can add information and refine the stated concepts. The following example on the English writer [Douglas Adams](https://www.wikidata.org/wiki/Q42) is indicative of this structure:

<img width="817" alt="statements" src="https://user-images.githubusercontent.com/2911489/203339444-eda89450-ed79-4399-877e-7798e89b5d9b.png">

#### Fill the schema
The schema is used to describe how the data in each row is mapped to Wikidata property values.
<!--- [add possibly a list/table of the statements and qualifiers to be filled out by the participants. use [https://www.wikidata.org/wiki/Wikidata:WikiProject_Coding_da_Vinci/Datasets#Statements](https://www.wikidata.org/wiki/Wikidata:WikiProject_Coding_da_Vinci/Datasets#Statements) and [schema.json](https://github.com/codingdavinci/data/raw/main/workshops/workshop_20221125/schema.json) as basis] --->

##### <u>Reconciled items</u>
First `add item` in the schema and drag & drop the reconciled column `Datenset (reconciled)` there (since we are creating Wikidata instances/items for each dataset). 

![create-wikidata-schema-part-1](https://user-images.githubusercontent.com/1244398/203793844-637a68a1-db1e-4803-9b69-1c9c333f9907.gif)

##### <u>Terms</u>
Now `add terms` to the schema to specify the Wikidata item label and description for different languages.

| Schema terms | Language | Term values |
| --- | --- | --- |
| Label | en | column: `Datenset [en]` |
| Label | de | column: `Datenset [de]` |
| Description | en | column: `Beschreibung [en]` |
| Description | de | column: `Beschreibung [de]` |

![create-wikidata-schema-part-2](https://user-images.githubusercontent.com/1244398/203787919-ad7b1619-440b-4bb2-b4b3-0037b1814e1c.gif)

##### <u>Statements</u>
Now `add statements` to the schema to specify which Wikidata properties or qualifiers the values in the columns should be assigned to for each row. 
You can also specify fix values for Wikidata properties and qualifiers that all items should have in common.

| Property | Property values | Qualifier | Qualifier values |
| --- | --- | --- | --- |
| instance of ([P31](https://www.wikidata.org/wiki/Property:P31)) | fix value: open data ([Q309901](https://www.wikidata.org/wiki/Q309901)) | - | - |
| ~ | fix value: data set ([Q1172284](https://www.wikidata.org/wiki/Q1172284)) | - | - |
| creator ([P170](https://www.wikidata.org/wiki/Property:P170)) | column: `Institution (reconciled)` | - | - |
| described at URL ([P973](https://www.wikidata.org/wiki/Property:P973)) | column: `URL (CdV)` | language of work or name ([P407](https://www.wikidata.org/wiki/Property:P407)) | German ([Q188](https://www.wikidata.org/wiki/Q188)) |

![create-wikidata-schema-part-3](https://user-images.githubusercontent.com/1244398/203798412-fef75263-46c2-4484-b850-02d9e68a94bf.gif)

After the schema has been completed your screen should look like this (open eventually the image in a separate tab, so that it looks larger):

![image](https://user-images.githubusercontent.com/1244398/203610699-a95a3ce8-aeb9-4047-98da-96074a8c7d88.png)

<u>Note</u>: The above schema is only **<u>part</u>** of the whole schema to be used when uploading the CdV datasets to Wikidata. If you want to work on the rest of the schema, you are advised to use the data model described in the [WikiProject](https://www.wikidata.org/wiki/Wikidata:WikiProject_Coding_da_Vinci/Datasets#Data_model_for_CdV_datasets) as your basis for creating `statements` and adding `qualifiers`, where necessary. You can also check with the final version of the project file([datasets_Reconciled_withSchema.tar.gz](https://github.com/codingdavinci/data/raw/main/workshops/workshop_20221125/datasets_Reconciled_withSchema.tar.gz)), to see how the end schema* should look like in OpenRefine. 

_*The workshop data has been actually already uploaded to Wikidata. In case you want to re-upload the data (see section [below](#upload-data)) with the **<u>complete</u>** schema, you are welcome to do so. However, <u>you are kindly asked to remove the `Titelbild(Filename)` column from the project as well as the `image (P18)` statement from the schema</u> because of a buggy operation when re-uploading images to Wikidata. Thank you!_
<br/><br/><br/>

### Upload data

In order to upload edits to Wikidata, we will need first to select the option `Upload edits to Wikibase...` in the Extensions drop-down menu:

![image](https://user-images.githubusercontent.com/1244398/203613733-a1413675-aec0-45be-bfe5-c8105d75c65e.png)

If you are not logged in to Wikidata yet, a login popup will open.

![image](https://user-images.githubusercontent.com/1244398/203614727-608ff791-c696-4499-aa3c-38c4355a7abb.png)

Enter your Wikidata account login data at `Username` and `Password` and then click `Log in`. 

An info popup will be displayed, which you should skip for now, click `Ok`. 

![image](https://user-images.githubusercontent.com/1244398/203616393-87fb3851-3569-4c22-92b9-6224848bda20.png)

Before uploading edits to Wikidata, the number of edits and the warnings ignored so far are displayed as a precaution. 

![image](https://user-images.githubusercontent.com/1244398/203619301-953ab3ea-c46b-4bc9-bec6-e3279291d94c.png)

If you are really sure that the edits can be uploaded, include a meaningful description of the edit at `summary`, e.g. "Upload Coding da Vinci datasets", and then click `Upload edits`. That's all.

<!--- ### Quality assurance / Check schema errors & warnings --->
